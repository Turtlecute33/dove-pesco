# Dove Pescare, Emilia-Romagna

**[dovepescare.com](https://dovepescare.com/)**

Sito statico che risponde a una domanda sola: **stamattina, dove vado a pescare?**

225 spot su fiumi, torrenti, laghi, canali e mare. Ogni mattina ognuno riceve un
*indice del giorno*, calcolato incrociando la portata reale del corso d'acqua, la
temperatura stimata dell'acqua, la pioggia delle 72 ore precedenti, la pressione, la
luce, la luna e la finestra stagionale di ogni specie, con i divieti dell'Allegato 2
già applicati.

## Uso

Apri `index.html` con un doppio clic. Nessun build, nessuna dipendenza, nessun server:
anche i caratteri sono incorporati come data URI perché il browser non li blocchi
sotto `file://`.

Aperto così, il sito chiama Open-Meteo dal browser: il file delle previsioni si legge
solo quando la pagina è servita da un server (`python3 -m http.server` basta).

Per pubblicarlo, carica la cartella su qualsiasi hosting statico. Su GitHub Pages c'è in
più il workflow che tiene fresche le previsioni: vedi «Le previsioni: un file, non una
chiamata a testa».

## Come è organizzata

**Una domanda, una risposta.** In cima, una riga sola dice cosa fa il sito (un voto da 0
a 100 su 225 spot, ogni mattina, e cosa lo decide), perché il titolo da solo non bastava:
chi arriva la prima volta vedeva un nome di fiume e un numero, senza sapere di che numero
si trattasse. È scritta nell'HTML, non generata: si legge prima che parta uno script.

Poi la pagina apre con un solo spot: nome, luogo, indice, il
pesce del giorno, acqua, portata, prima luce e una frase sul perché. Sotto, la mappa con
tutti gli spot. Sotto ancora, sei righe con le alternative e un «vedi tutti i 225».
Nient'altro: filtri, rilevamenti completi, specie secondarie e regole stanno dietro un
tocco.

## Le pagine: un indirizzo per ogni spot

L'applicazione vive a un solo indirizzo e calcola tutto nel browser. Comodo da usare,
invisibile a un motore di ricerca: 225 spot e 40 specie senza un indirizzo proprio non si
possono indicizzare, e chi cerca «dove pescare sul Panaro» non arriva.

Per questo `tools/genera-pagine.py` scrive **367 pagine statiche** a ogni pubblicazione:

```
/spot/<nome>/          225 schede: come arrivare, accessi, fondale, specie, esche, note
/specie/<nome>/         42 schede: misura minima, divieto, mese per mese, dove si trova
/acqua/<nome>/          37 corsi d'acqua con più di uno spot: tutti i tratti insieme
/comune/<nome>/         47 comuni con più di uno spot
/provincia/<nome>/       9 elenchi per corso d'acqua, con le specie più diffuse
/spot/ /acqua/ /comune/ /provincia/ /specie/   i cinque indici completi
/regole/ /metodo/ /privacy/
sitemap.xml  robots.txt  404.html
```

`/acqua/` e `/comune/` sono nate leggendo Search Console. Le ricerche che il sito
intercettava di più erano nomi di corsi d'acqua («torrente leo», «cavo napoleonico»,
«fiume ceno»): 307 impressioni in 28 giorni, in posizione media 12,6, e per nessuna
c'era una pagina. Rispondevano due o tre schede di tratti diversi dello stesso fiume, che
si toglievano posizione a vicenda. Simmetricamente, «dove pescare a \<comune\>» è la
domanda per cui il sito esiste e raccoglieva **30** impressioni in tutto: c'erano le nove
province, troppo larghe, e le singole schede, troppo strette.

La soglia è **due spot**. Con uno solo la pagina d'insieme sarebbe il doppione della
scheda: stesso titolo, stesso elenco, un link dentro.

Dove il comune ha la sua pagina, «dove pescare a \<comune\>» nel titolo spetta a lei.
Le schede che portavano il comune nel nome lo ripetevano anche in coda («Santerno a
Imola: dove pescare a Imola»), con le stesse parole della pagina del comune: 38 schede,
**3,3%** dei clic in posizione 6,9, contro il 5,4-5,9% di tutte le altre. Adesso in coda
c'è il pesce che la scheda dichiara per primo («dove pescare il cavedano e il barbo»),
mai una specie protetta o rara in quel punto. Dove il comune ha una scheda sola la frase
resta: lì la scheda è l'unica risposta a quella ricerca.

L'elenco di tutti gli indirizzi sta anche in fondo all'applicazione, in un `<details>`
chiuso. Prima stava dentro un `<noscript>`, ed era come non esserci: Googlebot esegue
JavaScript, e quando lo esegue butta via il contenuto di `<noscript>`. Risultato, la home
(la pagina con più autorità del sito) passava **dieci** collegamenti, tutti verso
l'esterno, e nessuno verso le pagine che deve far trovare.

### L'indice del giorno sta anche nelle pagine

Prima no, e per un motivo ragionevole: l'indice cambia, le pagine statiche stanno ferme.
Il risultato però era che le schede pubblicavano **solo** i fatti fermi (accessi, fondale,
specie, esche, regole), cioè quello che sta in qualunque guida cartacea, mentre l'unica
cosa che qui si sappia e nessun altro dica viveva solo dentro il browser, dove nessun
motore di ricerca la vede.

Adesso `genera-pagine.py` carica `assets/js/engine.js` e `assets/js/api.js` in node, legge
lo stesso `assets/dati/previsioni.json` che legge la pagina e chiama `ENGINE.valuta()` spot
per spot. Non c'è una seconda formula in Python: sarebbe divergere al primo ritocco del
motore. Nella scheda entra il punteggio, l'acqua stimata, lo scarto di portata, la finestra
migliore, le specie del giorno e il perché, con **la data e l'ora del rilevamento accanto**
e `dateModified` nei dati strutturati. Un indice senza la sua data non vuole dire niente.

Il file si rigenera ogni quattro ore insieme alle previsioni, quindi le pagine dicono
sempre la stessa cosa che dice l'applicazione. Se `previsioni.json` manca o ha più di nove
ore (lo stesso tetto di `api.js`, oltre il quale anche il browser lo scarta) il blocco si
omette e le pagine escono come prima. `--senza-indice` lo salta a mano.

Le pagine riusano `assets/css/style.css`: stessa impaginazione, stesse schede, stessi
colori. `assets/css/pagina.css` aggiunge solo le briciole di pane, gli elenchi di
collegamenti e il richiamo all'applicazione.

Il titolo di primo livello della pagina è fisso («Dove pescare oggi in Emilia-Romagna»):
il nome dello spot, che cambia ogni mattina, è il titolo di secondo livello dentro la
scheda. Prima erano quattro `h1` sulla stessa pagina, e quello visibile cambiava ogni
giorno.

```bash
python3 tools/genera-pagine.py                          # scrive _sito/, pronto da servire
python3 tools/genera-pagine.py --base https://tuo.it    # per un altro dominio
cd _sito && python3 -m http.server                      # per guardarlo
```

Il generatore legge gli elenchi in `assets/js` con node, quindi i dati stanno in un posto
solo: si aggiunge uno spot a `data-spots-*.js` e la sua pagina compare al deploy
successivo. Se il sito non sta alla radice del dominio (per esempio
`<utente>.github.io/<repo>/`), i link interni prendono da soli il prefisso giusto.

### Una cosa detta una volta

Ogni pagina diceva gli stessi fatti due o tre volte: un capoverso d'apertura che ripeteva
titolo, comune e specie, le «domande frequenti» che riscrivevano le sezioni sopra, e tre
note di chiusura diverse per dire «controlla le regole». A dicembre 2026 sono stati tolti.
In 90 giorni le ricerche in forma di domanda («che pesci ci sono», «serve la licenza»,
«misura minima») avevano portato **1** clic su 151, e ogni risposta stava già nella
pagina. Sul telefono la scheda di uno spot è passata da 5.836 a 4.458 px di altezza senza
perdere un fatto. Titoli, descrizioni, `h1`, collegamenti interni e dati strutturati sono
gli stessi; resta `FAQPage` solo su `/regole/`, dove le domande di «In breve» sono la
risposta alle ricerche sulla licenza.

Le regole per chi aggiunge una sezione:

- un fatto sta in un posto solo della pagina; se serve altrove, ci va un collegamento
- niente frasi che descrivono la pagina («per ognuno: come arrivare, i punti di accesso…»)
- l'indice del giorno nella scheda usa le stesse piastrelle della risposta del giorno
- una pagina più alta di una decina di schermi porta in cima i salti alle sezioni
  (`salti()` nel generatore, `saltiHTML()` nell'applicazione)
- le voci dal valore corto usano `.voci.corte`: sul telefono restano su una riga
- nell'applicazione le schede delle specie affiancate sono tutte alte uguali, con «Quando e
  con cosa» sul bordo basso: l'altezza la misura `pareggiaSpecie()` in `ui.js`, e il divieto
  si ferma a tre righe finché la scheda è chiusa. Sul telefono, in colonna, restano alte
  quanto serve

### Movimento

Poco, e solo dove dice qualcosa. Sta tutto in fondo a `style.css`, sotto «MOVIMENTO»:

- da una pagina all'altra il contenuto sfuma e la testata resta ferma (`@view-transition`,
  solo CSS)
- nell'applicazione Specie, Regole e Metodo entrano invece di comparire
- i pieghevoli si aprono scorrendo (`interpolate-size` e `::details-content`)
- nelle schede delle specie i mesi crescono mentre la striscia entra nello schermo: il
  movimento segue lo scorrimento, non un orologio

Niente si muove da solo mentre si legge. Si animano solo `opacity`, `transform` e l'altezza
dei pieghevoli, quindi l'impaginato non salta. Tutto sta dentro
`prefers-reduced-motion: no-preference`, e dove il browser non conosce una di queste regole
la pagina si comporta come prima.

## Le due mappe

Nessuna libreria di mappe e nessun server di tile. La geometria è stata scaricata una
volta sola da OpenStreetMap, semplificata e incorporata nel sito come percorsi SVG.

**Regionale**: confini, il mare, 107 corsi d'acqua reali, 95 specchi d'acqua, nove città
per orientarsi. Gli spot sono punti: il colore dice come si presenta la giornata. Nessun
numero stampato sulla mappa, altrimenti diventa un tabellone. Si trascina, si ingrandisce
con il pizzico del trackpad, con due dita o con i tasti in alto a destra; punti e nomi si
contro-scalano e restano della stessa misura a ogni ingrandimento.

Su questa carta ogni spot deve avere **la sua** acqua sotto il punto, e per molti non
c'era: l'elenco dei corsi da scaricare era scritto a mano in `bake-geo.py` e nessuno lo
confrontava con i dati. Sessanta spot su 222 stavano su terra vergine (i quattro della
Limentra di Treppio, il Dardagna, l'Aveto, il Canal Bianco a Ferrara, il Navile, il
Naviglio, il Burana, i laghetti di crinale), e i 19 di mare stavano peggio, perché il mare
non era disegnato affatto. Ora l'elenco lo decidono le schede: si scarica la rete
principale per nome intero, si guarda quali punti sono rimasti senz'acqua addosso, e solo
per quelli si cerca per parole (la scheda dice «Torrente Limentra di Treppio», la mappa
dice «Limentra»), tenendo i corsi che passano davvero vicino a chi li nomina. Alla fine lo
script **dice quali schede sono rimaste scoperte**, invece di lasciarlo scoprire a chi
guarda la mappa.

| | prima | dopo |
|---|---|---|
| Corsi d'acqua sulla carta | 68 | **107** |
| Il mare | non disegnato | **disegnato** |
| Spot senza acqua disegnata entro 500 m | 60 su 222 | **2 su 222** |
| oltre 1,5 km da qualsiasi acqua | 43 | **0** |

La mappa è un comando, non un'illustrazione. Con il mouse il passaggio apre la **scheda
rapida** (indice, acqua, portata, pesce del giorno) e il clic porta dritto alla scheda
dello spot. Al tocco, dove il passaggio non esiste, il primo tocco ferma la scheda rapida
e il secondo apre lo spot; da tastiera il punto si raggiunge con il tabulatore e si apre
con Invio. Il punto sulla mappa e la riga nell'elenco sono lo stesso spot visto da due
parti: accendendo l'uno si accende anche l'altra.

**Locale**: per ogni spot un riquadro fino a 3,6 km con il tratto d'acqua, le strade, le
sterrate, i sentieri, i parcheggi, il **punto in cui fermarsi** (segno pieno) e gli altri
tratti in cui una strada arriva alla riva (segni numerati), calcolati sulla geometria e
non disegnati a mano. Pesa 2,1 MB e per questo viene caricata solo alla prima scheda
aperta, non all'avvio.

Un contorno d'acqua, in OpenStreetMap, arriva **a pezzi**: un lago o un fiume grande è una
relazione, e ogni membro è un arco che da solo non si chiude. Il browser, per riempire,
chiude d'ufficio anche un arco aperto, e dipingeva d'azzurro chilometri di terra asciutta,
con dentro le strade e il nome di un paese. Ora i pezzi si ricuciono per gli estremi prima
di scrivere la carta: quello che torna un anello si riempie, quello che il riquadro ha
tagliato resta una linea di sponda.

Su questa carta si vede **l'acqua su cui si pesca**, non un intrico di righe azzurre
tutte uguali. In una finestra di 3,6 km di rii e fossi ce ne sono a decine: il generatore
confronta il nome che ogni scheda dichiara nel campo `acqua` con i nomi di OpenStreetMap
(per parole, non per stringa intera, perché la scheda dice «Torrente Limentra di Treppio» e
la mappa dice «Limentra»), e incide quel tratto a parte. È l'unico disegnato in grande, in
tinta piena, col nome scritto in legenda.

Il **mare** OpenStreetMap non lo disegna: disegna la linea di riva, con la terra a sinistra
e l'acqua a destra di come è percorsa. Sui 22 spot di mare la carta restava tutta color
terra, con il punto in mezzo al niente. Ora la riva viene tagliata sul quadrato della
finestra e richiusa lungo il bordo dal lato dell'acqua: ne esce un poligono, che è il mare.
Lo stesso trucco vale ora anche sulla carta regionale, dove il quadrato è il rettangolo
della carta e il lato buono lo indica una sonda nell'angolo di nord-est, che lì è mare
aperto: i portocanali di Cervia, Cesenatico, Riccione e Rimini stavano addosso al nome del
paese, senza un filo d'acqua intorno.

Il riquadro infine **segue l'acqua**. Se il tratto d'acqua cade lontano dal punto (una
foce, un fiume largo, una coordinata a mano), la finestra scivola verso l'acqua quel tanto
che basta a tenere dentro tutti e due, e si stringe per non uscire dalla geometria incisa.
Non c'è più una scheda che mostri lo spot senza il suo fiume.

## Precisione delle coordinate

Le coordinate scritte a mano cadevano spesso lontano dall'acqua. `tools/ricalibra.py`
cerca in OpenStreetMap il corso d'acqua che ogni scheda dichiara e sposta la stazione sul
punto più vicino di **quell'**acqua, non della prima che passa.

Nel secondo giro sono state mosse **42 stazioni**: i 22 spot di mare, che nessuno aveva
mai agganciato alla riva, e una manciata di punti finiti nel posto sbagliato. Il Po a
Torricella stava in provincia di Cremona, il Po a Luzzara sette chilometri dentro la
campagna, il Collettore Acque Alte in mezzo a Crevalcore, il porto di Cattolica in centro
paese. Otto sono state agganciate a mano, verificando a ritroso il comune del punto,
perché sui fiumi di confine la sponda cambia provincia.

| | prima | dopo |
|---|---|---|
| Spot con la propria acqua nella carta | 0 su 222 | **219 su 222** |
| di cui entro 100 m | n/d | **217** |
| Distanza mediana dall'acqua dichiarata | n/d | **3 m** |
| Peggior scarto da qualsiasi acqua | 940 m | **423 m** |

Al terzo giro `bake-geo.py` ha trovato **dieci coordinate ancora sbagliate**, che i
controlli di prima non vedevano: misuravano la distanza dal fosso più vicino, e un fosso
c'è quasi sempre. Misurando invece la distanza dall'acqua *dichiarata* sono venuti fuori
il Lago Santo Parmense sei chilometri a valle del suo lago, il Lago Calamone altri sei
chilometri fuori, il Cavo Napoleonico due volte a sei chilometri dal canale, il Po di Goro
otto chilometri dentro la campagna, il Bacino di Santa Maria cinque chilometri dal suo
invaso, e il Collettore Acque Alte, la Valle Fattibello, il Lago di Ponte e il Lago di
Pometo più vicini ma comunque fuori. Ognuna è stata riagganciata all'acqua giusta,
partendo dal paese che il nome della scheda dichiara (Salvatonica, Mirabello, Serravalle)
e non dalla coordinata sbagliata, che avrebbe tirato l'aggancio sul tratto vicino a sé.

Restano tre schede la cui acqua **non esiste in OpenStreetMap con quel nome**: lo Scolo
Riolo a Malalbergo (il punto è su un canale, a 14 m, ma il canale in mappa non ha quel
nome), il Lago di Pometo (un invaso di un chilometro quadro, senza nome) e i Laghi di
Varignana, dove nessuno specchio d'acqua si chiama Pozzo Rosso: quel punto sta a 800 m dal
laghetto più vicino e va verificato sul posto. Il Lago della Fiera di Rimini è nel parco
del quartiere fieristico e in mappa non c'è. Il controllo si rilancia con
`tools/verifica-coordinate.py` sulle mini-carte già scaricate, o con `tools/bake-geo.py`,
che lo rifà contro OpenStreetMap in diretta e stampa l'elenco.

## Dove fermarsi: il secondo punto

«Sull'acqua» non vuol dire «dove si pesca». Agganciare la coordinata all'acqua più vicina,
su un fiume largo, la mette **in mezzo alla corrente**: il tasto «Naviga» mandava dentro
il Po. Misurato sulla carta che il sito disegna, il pin della scheda cadeva sull'azzurro in
**80 spot su 222**. Con la misura di allora (dalla mezzeria, e vertice contro vertice) la
distanza dal punto in cui una strada tocca *quell'*acqua aveva mediana 131 m e lasciava
**53 spot senza nessun accesso**. Rifatta come si deve, la stessa misura dà mediana 62 m e
**5 spot**: quei 53 erano un artefatto del metro, non un fatto del terreno.
`tools/verifica-accessi.py` stampa anche questa riga, così i due numeri si rilanciano.

Il difetto era nella misura, non nei dati. Si misurava dalla **mezzeria** del canale invece
che dalla **sponda**, e si confrontavano i soli vertici delle polilinee: un arginale
rettilineo con due vertici a 400 m di distanza non produceva nessun punto. Sul Po la strada
dista 67–138 m dalla linea di mezzo e **0–50 m dalla sponda**; la sponda c'era in tutti e
23 gli spot del fiume, senza nome in mappa, e non la guardava nessuno.

Perciò le coordinate delle schede **non si toccano**: sono quelle che scelgono la cella di
Open-Meteo e quella della portata, e spostarle di 500 m sul Po fa crollare la portata da
1348 a 0,05 m³/s. `tools/accessi.py` calcola a parte un **secondo punto**, quello in cui
una strada arriva alla riva, e lo scrive in `assets/js/geo-accessi.js`: lo aprono i tasti
OpenStreetMap, Google Maps e Naviga, e nient'altro. Il dato strutturato della pagina resta
sulla coordinata della scheda, che è il punto di cui si mostrano meteo e portata.

Il punto pubblicato è quello **sulla strada**, dove ci si ferma, non un punto proiettato
sull'acqua: i contorni sono semplificati a 23 m, e arretrare di dieci metri da un bordo
incerto di ventitré è un decimale finto. Si scartano i punti in acqua, quelli sulla riva
opposta e quelli su un ponte, ma non su un **guado**, una **briglia** o una **diga**, che
sono attraversamenti anche loro e sono esattamente il posto dove si pesca. Valgono di più
la briglia, il guado, lo scivolo, il pennello (sul Po è taggato `pier`, non `groyne`), il
greto e un parcheggio libero a due passi; valgono di meno l'argine con l'acqua lontana, la
strada privata e la sbarra.

| | prima | dopo |
|---|---|---|
| Punti che cadono sull'azzurro della carta | **80 su 222** | **12**, tutti sul bordo |
| Dentro l'acqua (mezzeria più vicina della sponda) | 82 | **0** |
| Sulla riva opposta a quella da cui si arriva | 18 | **0** |
| Su un ponte | 23 | **10** |
| Distanza dalla sponda, mediana / p90 | 13 m / 91 m | **12 m / 37 m** |
| Spot con un punto di accesso | n/d | **219 su 222** |

I dodici punti che il conteggio crudo trova ancora «dentro» stanno tutti entro **6,9 m**
dal bordo: sono sulla riva, che è dove si sta in piedi, e sotto la tolleranza di 23 m con
cui la sponda è disegnata. Tre spot restano **senza punto**, e la scheda lo dice invece di
inventarne uno: Scolo Riolo, Laghi di Varignana e Lago della Fiera, le cui acque in
OpenStreetMap non esistono con quel nome.

La confidenza esce insieme al punto, con la **causa**: `mezzeria` dove la sponda non è
disegnata, `ponte`, `strada grossa`, `allargato` dove le soglie sono state aperte per
trovare qualcosa. La scheda scrive quella, non una frase sola buona per tutte. Prima
diceva «misurato sulla mezzeria» anche ai trenta spot su cui la misura era sulla sponda.

Le correzioni fatte a mano stanno in `tools/accessi-verificati.json`, sono tracciate da git
e **vincono su ogni rigenerazione**. Ogni voce porta il pin della scheda al momento del
controllo: se quel pin cambia, lo script avvisa e rifà il conto, invece di lasciare lì un
punto vecchio che nessuno sa più leggere.

```zsh
python3 tools/accessi.py            # scrive assets/js/geo-accessi.js
python3 tools/verifica-accessi.py   # confronta prima e dopo, esce 1 se un punto è in acqua
python3 tools/verifica-accessi.py --rete   # controprova su OpenStreetMap, con is_in
```

## Struttura

```
index.html                     4 viste: Oggi · Specie · Regole · Metodo, piu' l'indice
.github/workflows/dati.yml     riscarica le previsioni ogni 2 ore e pubblica su Pages
assets/dati/previsioni.json    le previsioni pronte (generate, non versionate)
assets/og.png                  l'anteprima per chi condivide un link
assets/css/
  style.css                    panna, angoli tondi, ombre morbide, un solo accento
  pagina.css                   il poco in più che serve alle pagine statiche
  caratteri.css                Fraunces e Archivo, incorporati come data URI
assets/fonts/                  i woff2 originali (per rigenerare caratteri.css)
assets/js/
  tavole.js                    18 disegni a linea (16 pesci, calamaro e seppia) + simboli
  data-species.js              42 specie: biologia, profondità, esche, regole
  data-spots-*.js              225 spot in quattro elenchi
  data-index.js                unione, province, categorie, rarità, celle di portata
  data-rules.js                licenze, attrezzi, limiti, zone, avvisi, fonti
  geo-regione.js               geometria della mappa regionale (101 KB, mare compreso)
  geo-locale.js                225 mappe locali (2,1 MB, caricata a richiesta)
  geo-accessi.js               dove fermarsi in ogni spot (13 KB, caricata subito)
  api.js                       legge il file delle previsioni, con Open-Meteo di riserva
  engine.js                    modello dell'indice
  mappa.js                     disegno delle due mappe
  ui.js                        interfaccia
  condividi.js                 il tasto «Condividi», unico script delle pagine statiche
tools/
  aggiorna-dati.py             scarica meteo, portata e mare e scrive previsioni.json
  elenchi.py                   legge gli spot da assets/js con node, per gli altri script
  celle-portata.py             sceglie da quale cella di GloFAS leggere ogni spot
  genera-pagine.py             prepara _sito/: applicazione + 367 pagine + sitemap
  avvisa-motori.py             dopo un push avvisa Bing e gli altri motori IndexNow
  indexnow.txt                 la chiave IndexNow, pubblica per costruzione
  bake-geo.py                  la carta regionale, e l'elenco degli spot senz'acqua
  bake-locale.py               le 225 mini-carte, il mare e l'acqua di ogni scheda
  geom.py                      la geometria delle mini-carte, in un posto solo
  accessi.py                   il punto in cui fermarsi, da quelle stesse carte
  verifica-accessi.py          misura i punti nuovi contro i vecchi, e contro OSM
  accessi-verificati.json      le correzioni a mano: vincono su ogni rigenerazione
  nomi_acqua.py                confronta «Torrente Limentra di Treppio» e «Limentra»
  ricalibra.py                 aggancia le coordinate all'acqua che la scheda dichiara
  og-immagine.py               ridisegna assets/og.png (solo se cambia il marchio)
```

## Copertura

| Provincia | Spot | | Ambiente | Spot |
|---|---|---|---|---|
| Bologna | 47 | | Fiumi | 81 |
| Modena | 36 | | Torrenti | 68 |
| Ferrara | 32 | | Canali e cavi | 29 |
| Forlì-Cesena | 25 | | Mare, moli e foci | 22 |
| Parma | 21 | | Laghi | 12 |
| Reggio Emilia | 20 | | Bacini e dighe | 10 |
| Piacenza | 18 | | Cave | 3 |
| Ravenna | 14 | | | |
| Rimini | 12 | | **di cui no kill** | **33** |

Comprende i piccoli spot di paese (Viazzano, Bocconi, Giumella, Salsominore, Bedogno,
Salvatonica, Isola di Tredozio, Governara, Ponte Organasco, Macerato, Riccovolto,
Bosconure, Ponte di Bagnana), non solo i tratti famosi.

Nel 2026 sono stati aggiunti 51 spot su Bologna (19), Modena (17) e Ferrara (15), dove la
rete d'acqua è più fitta: l'asta del Reno con Idice, Sillaro, Savena, Samoggia, Setta e
Santerno; il Panaro e il Secchia dalla collina alla bassa; i canali di bonifica (Emiliano
Romagnolo, Navile, Naviglio, Diversivo, Burana, Canal Bianco); il Po ferrarese da Stellata
a Berra e i rami del delta fino al mare.

Sul Cavo Napoleonico e sul Canale Emiliano Romagnolo le schede sono state scelte leggendo i
calendari ittici 2026/2027 di Ferrara e di Bologna prima della carta. Due punti che
sembravano buoni sono stati scartati: l'opera di presa sul Reno sta nella zona di
ripopolamento e frega, dove la pesca è vietata tutto l'anno, e il nodo idraulico di Bondeno
cade a nove metri da un sottopasso, dentro i 40 m di divieto permanente attorno ai manufatti
idraulici. Il campo gara del Cavo, che due schede citavano ancora, è stato soppresso dalla
DGR 514/2024.

## Come nasce l'indice

Sei fattori moltiplicati fra loro, specie per specie:

1. **Stagione**: curva di attività mensile per ogni specie, sfumata da un mese
   all'altro. Uno zero (divieto, pesce assente) resta un gradino.
2. **Temperatura dell'acqua**, stimata con un modello a inerzia termica: l'acqua segue
   la media dell'aria degli ultimi N giorni, smorzata verso la temperatura media annua
   alla quota dello spot. N e smorzamento cambiano per ambiente (3 giorni per un
   torrente e per un canale, 14 per un lago o un bacino); su fiumi e torrenti decide la
   quota. È una stima dichiarata, non una misura, ed è tarata sulle misure di ARPAE:
   vedi «Il modello davanti alle misure». Sul mare non si stima: si usa la temperatura
   di superficie di Open-Meteo.
3. **Portata**: dato reale dal modello idrologico GloFAS, confrontato con la mediana
   delle settimane precedenti. Non usata su laghi, cave, mare e canali di bonifica.
   Per 72 spot su 149 si legge la cella accanto a quella dello spot: vedi «La cella
   giusta di GloFAS».
4. **Pioggia e torbidità**: 72 ore precedenti + previsione + scarto di portata,
   confrontate con la preferenza di ogni specie.
5. **Pressione, luce, luna**: variazione barometrica sul giorno prima, copertura
   nuvolosa, fase lunare calcolata in locale.
6. **Divieti e presenza reale**: una specie in divieto o protetta pesa il 34%, e così
   una che il calendario ittico della provincia vieta di trattenere; dove la guida
   regionale scrive «rari», pesa il 42%. Le acque di categoria D, chiuse a ogni specie
   dalla prima domenica di ottobre all'ultima di marzo, in quei mesi hanno indice zero.

Indice = 62% della specie migliore + 38% della media delle prime tre, poi modificatori
d'ambiente (piena, magra, temporali, vento, mare mosso, acqua fresca in giornata
torrida, stagione consigliata) e compressione esponenziale su 100. **Il 100 non è
raggiungibile**: nessun giorno è perfetto. Il mare mosso si legge dall'altezza
dell'onda, non più dal vento a terra.

## Il modello davanti alle misure

A novembre 2026 ogni numero del motore è stato rimesso davanti a un dato misurato o a una
norma letta sulla fonte. Sono usciti errori di tre specie: nei dati in ingresso, nelle
regole e nelle costanti del modello.

### La cella giusta di GloFAS

GloFAS lavora su celle di 5 km e in ogni cella scorre al più un fiume, quello che ci ha
messo il modello. Open-Meteo restituisce la cella più vicina alla coordinata, e se il
fiume del modello sta nella cella accanto lo spot legge il deflusso di un pezzo di
campagna. **72 spot su 149** leggevano una cella almeno cinque volte più povera di una
delle otto intorno; a Pontelagoscuro il Po risultava a 0,06 m³/s, con 1049 nella cella
vicina, e sette spot su diciassette del Po stavano sotto i 0,2 m³/s. Su numeri così lo
scarto sulla mediana è rumore: l'11 novembre il Po ferrarese era dato «in piena» a +225%
per la pioggia caduta sul campo, con il fiume vero a +13%.

`tools/celle-portata.py` chiede le nove celle intorno a ogni spot e sceglie: resta sulla
propria se regge il confronto, altrimenti passa alla più ricca, senza mai dare il Po a un
affluente. La tabella sta in `assets/js/data-index.js` e la leggono `aggiorna-dati.py` e
`api.js`. Meteo e quota restano sulla coordinata dello spot.

| in 47 giorni d'autunno, su 75 spot di fiume | prima | dopo |
|---|---|---|
| giorni-spot senza uno scarto di portata | 27% | **7%** |

Dove lo scarto ora c'è, c'è anche la piena vera: i torrenti romagnoli, che prima non
avevano portata, nei giorni di pioggia adesso scendono.

### La temperatura dell'acqua

Messa davanti alle misure di ARPAE (575 campioni del 2024-2025 su 50 stazioni di fiume e
torrente da 1 a 1043 m, 128 su dieci canali, 126 in superficie su cinque invasi) e a due
anni di temperatura di superficie del mare in tre punti della costa:

| errore medio, °C | prima | dopo |
|---|---|---|
| torrenti (di cui in estate) | 3,4 (4,6 in meno) | **1,9** (0,3 in meno) |
| fiumi | 2,3 (2,1 in meno) | **1,8** (0,3 in meno) |
| canali | 2,6 (1,9 in meno) | **1,7** (pari) |
| invasi | 3,9 (4,3 in meno) | **2,7** (0,5 in meno) |
| mare, stimato dall'aria | 3,8 (5,8 in meno) | **1,1**, ma ora si usa la misura |

L'errore stava quasi tutto d'estate e in basso. Un torrente di pianura prendeva i numeri
di un torrente di sorgente, e a luglio usciva a 19 °C con l'acqua vera a 26: «torrente» è
un nome, non una quota. Ora per le acque correnti decide la quota. I dati di ARPAE hanno
una trappola: nel campo `data`, quando il giorno è 12 o meno, giorno e mese sono
scambiati. Corretti, l'inverno ha media 6,9 °C e l'estate 23,9; lasciati com'erano, 10,1 e
20,2.

Con un'acqua più vera sono stati rivisti anche gli intervalli di temperatura delle
specie, che al limite alto erano tarati sull'acqua sbagliata: con 27 °C misurati in
pianura, il cavedano e la carpa mangiano.

### Le regole

Lette sulla fonte l'11 novembre 2026: l'Allegato 2, il calendario ittico regionale
2026/2027, i nove provinciali e il decreto ministeriale sull'anguilla.

- **Acque D d'inverno.** L'art. 23 del regolamento chiude le acque di categoria D a ogni
  specie dalle 19 della prima domenica di ottobre alle 5 dell'ultima di marzo. Il motore
  fermava solo la trota: 68 spot davano un indice e un «pesce del giorno» per sei mesi in
  acque chiuse. Ora l'indice è zero e la scheda dice quando si riapre. Tre laghi del
  parmense aprono la prima domenica di maggio. L'invaso del Molato resta fuori dalla
  chiusura: la scheda lo dà in categoria D, ma il calendario di Piacenza lo mette fra le
  zone di carp fishing, e la categoria va verificata sulla carta regionale.
- **La stagione della trota** aveva date fisse, 5 ottobre e 25 marzo. Sono domeniche, e
  cambiano: nel 2026 la trota risultava aperta dal 26 al 28 marzo, con l'apertura vera
  domenica 29.
- **Anguilla.** Pesca sportiva vietata in tutta Italia per tutto il 2026 (D.M. 4 marzo
  2026, art. 5), detenzione sempre vietata dal calendario regionale. Il sito dava 40 cm e
  2 capi al giorno su 45 schede. Il decreto è annuale: va riletto a gennaio.
- **Le province.** Tinca e luccio non si trattengono a PC, RE, MO, BO, FE e RA; la lasca
  a PR, RE, MO, FC e RN; il vairone a FC e RN. La carpa è in divieto dal 15 aprile in
  cinque province, e a Rimini i ciprinidi autoctoni si rilasciano dal 15 aprile al 30
  giugno. Stanno in `REGOLE.province` (`data-rules.js`) e il motore le applica dalla
  provincia della scheda: il luccio di Varignana non è più un pesce da portare a casa.

### Il resto

- I laghi S. Anna erano usciti dal file delle previsioni: `aggiorna-dati.py` cercava gli
  spot con una regex, e il campo `titolo` l'aveva rotta. Ora li legge con node
  (`tools/elenchi.py`) e dice quali spot sono rimasti senza meteo.
- Il modello dell'acqua guarda 14 giorni indietro per laghi e bacini, ma il file ne
  portava 10: la finestra veniva tagliata senza dirlo. Ora ne porta 14.
- Sul mare l'onda si legge dal servizio marino. Nei giorni in cui il vento a terra o
  l'onda davano «mare mosso», le due misure erano d'accordo quattro volte su dieci.

Quello che il confronto **non** dice: se l'indice indovina le catture. Non esiste un
registro di catture contro cui provarlo. Sono più giusti i dati che entrano e le regole
che si applicano; i pesi con cui i fattori si combinano restano una scelta.

## Le previsioni: un file, non una chiamata a testa

Open-Meteo è gratuito, senza chiave e con i limiti contati **per indirizzo IP**: 600
chiamate al minuto, 10.000 al giorno. Un caricamento completo del sito ne pesa circa 400
(225 punti × 11 variabili × 21 giorni, più la portata su 149 corsi d'acqua e il mare su 22
spot). Se ogni
visitatore chiamasse dal proprio browser funzionerebbe: mille utenti sono mille quote
diverse. Ma chi ricarica spesso, o sta dietro a un IP condiviso (ufficio, scuola, rete
mobile), si prenderebbe un 429.

Perciò le previsioni le scarica una volta sola GitHub Actions:

```
ogni 2 ore   tools/aggiorna-dati.py  →  assets/dati/previsioni.json  (330 KB, 80 KB compressi)
             il workflow ripubblica il sito con dentro il file fresco
```

Tre richieste in tutto, una per servizio (meteo, portata, mare): Open-Meteo accetta tutte
le coordinate insieme, e un giro dura una quindicina di secondi. Se quella del mare non
arriva il file esce lo stesso, e su quegli spot l'acqua torna stimata dall'aria. Prima erano dieci richieste a lotti di 40 spot, e ogni
lotto dopo il primo si incagliava al primo tentativo per poi riuscire al secondo: con un
tetto di attesa di 180 secondi un giro arrivava a venti minuti, tenendo occupata la coda
di pubblicazione. Non era un rifiuto di Open-Meteo (non arriva mai un 429), ma una
connessione che si apre e non risponde: gli indirizzi di uscita di GitHub Actions sono
condivisi fra molti, e connessioni ravvicinate dallo stesso indirizzo cadono nel vuoto.
Ora il tetto è di 25 secondi, il primo ritentativo è immediato e il passo si interrompe da
solo dopo 7 minuti.

Il browser legge quel file e **non chiama nessun servizio esterno**: prima schermata
immediata, nessun limite da superare, nessun indirizzo IP di chi pesca mostrato a terzi.
Sotto la data compare l'ora del rilevamento.

Se il file manca o ha più di 9 ore (due giri di fila non arrivati, sito aperto con un
doppio clic, pubblicazione senza il workflow), `api.js` torna da solo a chiamare Open-Meteo
dal browser,
come faceva prima: a tre richieste per volta, con ritenta automatica sui 429 e con quello
che arriva mostrato comunque.

### Metterlo in piedi su GitHub Pages

1. carica la cartella in un repo e vai su **Settings → Pages → Source: GitHub Actions**;
2. il workflow parte al primo push, poi ogni due ore (quando GitHub lo fa partire) e quando lo lanci a mano da Actions;
3. se un giro fallisce, il sito resta pubblicato con le previsioni precedenti.

Per un dominio tuo: punta il DNS a GitHub (record `A` verso 185.199.108–111.153 per il
dominio nudo, più un `CNAME` da `www` verso `<utente>.github.io.` perché anche chi scrive
`www.` arrivi), scrivilo in **Settings → Pages → Custom domain**, spunta **Enforce HTTPS**
e aggiungi la variabile `DOMINIO` in **Settings → Secrets and variables → Actions →
Variables**. `genera-pagine.py` scrive il file `CNAME` in ogni pubblicazione, così il
dominio non si perde a ogni deploy, e usa lo stesso valore per gli indirizzi canonici,
per la sitemap e per il `robots.txt`.

Alla prima pubblicazione con un dominio nuovo, dichiara il sito in
[Google Search Console](https://search.google.com/search-console) e manda la sitemap:
`https://<dominio>/sitemap.xml`.

Poi [Bing Webmaster Tools](https://www.bing.com/webmasters), che importa il sito e la
sitemap da Search Console in un passaggio. Da Bing prendono i risultati anche DuckDuckGo
e Yahoo, e un mese dopo il lancio Bing aveva in indice una cinquantina di pagine su 367.
Dopo ogni push il workflow manda la sitemap a IndexNow (`tools/avvisa-motori.py`), che la
passa a Bing, Yandex, Seznam, Naver e Yep; ai giri delle previsioni no, perché lì cambia
solo l'indice del giorno. La chiave sta in `tools/indexnow.txt` e `genera-pagine.py` la
pubblica alla radice del sito, dove i motori la leggono per credere all'avviso: non è un
segreto, ed è fatta per stare in chiaro. Partono solo gli indirizzi pubblici della
sitemap, nessun dato di chi visita il sito.

Due avvertenze: i workflow programmati vengono sospesi da GitHub dopo 60 giorni senza
commit nel repo (basta un commit per riattivarli), e il cron è a discrezione della coda,
quindi può partire con qualche minuto di ritardo. Il file si può anche generare a mano con
`python3 tools/aggiorna-dati.py`.

I dati Open-Meteo sono CC BY 4.0: ripubblicarli in un file è consentito, l'attribuzione è
nel file stesso e nel piede del sito.

## Privacy

Nessun account, nessun cookie, nessun profilo, nessuna pubblicità, nessun font e nessuna
libreria di terze parti. C'è **un** conteggio delle visite: Umami, quello libero, ospitato
su `s.dovepescare.com`, cioè su questo stesso dominio. Manda indirizzo e titolo della
pagina, referente, lingua e misura dello schermo; non scrive cookie e non conserva
l'indirizzo IP accanto alla visita. La pagina `/privacy/` lo dichiara per esteso: prima
diceva «nessuna statistica» mentre lo script era in fondo a ogni pagina, ed era la pagina
a essere sbagliata, non lo script.

Per il resto, pubblicato con il workflow il browser non fa **nessuna chiamata fuori dal
sito**: legge il file delle previsioni servito insieme alla pagina.

Quando invece tocca alla riserva (file assente o vecchio), le chiamate vanno solo a
Open-Meteo, raggruppate in una decina di richieste e tenute in cache 45 minuti in
`localStorage`: solo previsioni, nessun dato personale. La posizione dell'utente non
viene mai richiesta.

## Rigenerare i dati

Gli script in `tools/` servono solo se vuoi aggiornare la geometria o aggiungere spot.
Il sito funziona senza di essi.

```bash
python3 tools/bake-geo.py            # mappa regionale; elenca gli spot senz'acqua
python3 tools/bake-locale.py         # 225 mappe locali (ripresa da cache)
python3 tools/bake-locale.py --riscrivi  # rifa' geo-locale.js dalla cache, senza rete
python3 tools/verifica-coordinate.py # controlla che ogni spot sia sull'acqua
python3 tools/accessi.py             # dove fermarsi: assets/js/geo-accessi.js
python3 tools/verifica-accessi.py    # prima/dopo, esce 1 se un punto e' in acqua
python3 tools/ricalibra.py --correggi # aggancia gli spot al corso d'acqua dichiarato
python3 tools/inline-font.py         # rigenera caratteri.css dai woff2
python3 tools/celle-portata.py       # dopo uno spot nuovo di fiume: la sua cella di portata
python3 tools/aggiorna-dati.py       # previsioni pronte in assets/dati/previsioni.json
python3 tools/genera-pagine.py       # la cartella da pubblicare, in _sito/
python3 tools/og-immagine.py         # ridisegna assets/og.png (serve cairosvg)
```

`tools/.cache-locale.json` conserva le mappe locali già scaricate: cancellalo solo se
vuoi rifare tutto da capo. Overpass limita le richieste: gli script provano più mirror
a rotazione e riprendono da dove si erano fermati.

## Fonti

- **Schede degli spot**: [«Itinerari di pesca sportiva in Emilia-Romagna»](https://agricoltura.regione.emilia-romagna.it/pesca/pubblicazioni/pesca-sportiva/itinerari-di-pesca-sportiva-in-emilia-romagna), Regione Emilia-Romagna (40 itinerari ufficiali, espansi per località).
- **Misure minime, divieti, limiti**: Allegato 2 del [Reg. reg. 1/2018](https://demetra.regione.emilia-romagna.it/al/articolo?urn=er%3Aassemblealegislativa%3Aregolamento%3A2018%3B1), come modificato dal Reg. reg. 1/2020.
- **Zone e regolamenti**: [carta interattiva regionale](https://agricoltura.regione.emilia-romagna.it/pesca/pesca-sportiva-professionale-acque-interne/calendari-ittici/carta-interattiva), Programma ittico regionale 2026/2027, [calendari ittici provinciali](https://agricoltura.regione.emilia-romagna.it/pesca/pesca-sportiva-professionale-acque-interne/calendari-ittici), con le zone di ripopolamento e frega, le zone a regime speciale e le fasce di divieto attorno ai manufatti.
- **Campi gara**: [DGR 514/2024](https://bur.regione.emilia-romagna.it/dettaglio-inserzione?i=196d3c5bed174629bf1c07b1d40d681f), che aggiorna i piani di cui alle DGR 203/2018 e 545/2018.
- **Meteo e portata**: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0), portata dal modello GloFAS.
- **Cartografia**: [OpenStreetMap](https://www.openstreetmap.org/copyright), licenza ODbL.
- **Caratteri**: interfaccia con il carattere di sistema (San Francisco su Apple), Archivo
  come ripiego altrove; Fraunces per titoli e numeri. Licenza SIL Open Font 1.1.

## Limiti dichiarati

Il modello non conosce la pressione di pesca, gli orari esatti dei rilasci delle dighe,
la torbidità reale, le schiuse di insetti, le chiusure temporanee decise ieri, né lo
stato delle strade di crinale in inverno. È uno strumento di orientamento, non
un'autorizzazione: fa fede solo il Regolamento regionale vigente e il calendario ittico
della provincia.

## Da fare, eventualmente

- Livelli idrometrici reali dai dati aperti ARPAE, più precisi di GloFAS sui corsi minori.
- Foto reali degli spot: il codice è pronto a sostituire le illustrazioni.
- Registro personale delle catture in `localStorage`, per pesare gli spot sull'esperienza.
