# HoMRAP

**House Many Rounds As Possible** – "Quanti giri hai?"

Web app installabile (PWA) per allenamenti AMRAP a casa: in 10, 15 o 20 minuti fai più giri possibili di un circuito di 5 esercizi. Un test pratico misura il livello, l'app propone il piano e mostra i progressi. Non c'è server, non ci sono account: i dati restano sul telefono.

È fatta di soli file HTML, CSS e JavaScript: non c'è niente da compilare. Si pubblica così com'è.

---

## 1. Pubblicarla su GitHub Pages, passo per passo

Serve solo un account GitHub gratuito. Bastano 10 minuti e si fa tutto dal browser.

1. Vai su <https://github.com> ed entra (o crea l'account con "Sign up").
2. In alto a destra tocca **+** → **New repository**.
3. In "Repository name" scrivi `homrap`. Lascia **Public**. Non spuntare altro. Tocca **Create repository**.
4. Nella pagina che compare tocca il link **uploading an existing file**.
5. Sul computer apri la cartella `homrap` (quella estratta da `homrap.zip`), seleziona **tutto il contenuto** (i file e le cartelle `css`, `js`, `data`, `i18n`, `icons`, `fonts`, `tests`) e trascinalo nella pagina. Attenzione: va trascinato il contenuto, non la cartella `homrap` stessa: `index.html` deve finire al primo livello del repository.
6. Aspetta la fine del caricamento e tocca **Commit changes**.
7. Vai in **Settings** (in alto) → **Pages** (a sinistra).
8. In "Build and deployment", alla voce **Source** scegli **Deploy from a branch**. Sotto, in **Branch**, scegli `main` e `/ (root)`, poi **Save**.
9. Aspetta un paio di minuti e ricarica la pagina: in alto compare l'indirizzo, del tipo `https://TUONOME.github.io/homrap/`.
10. Apri quell'indirizzo sul telefono e segui la schermata "Installa l'app". Manda lo stesso indirizzo agli amici.

Il file vuoto `.nojekyll` dice a GitHub di pubblicare i file così come sono: lascialo dov'è (se dal trascinamento non viene caricato perché è nascosto, non succede nulla di grave).

### Quando modifichi qualcosa

Dopo ogni modifica ai file, apri `sw.js` e cambia la riga

```js
const VERSIONE = 'homrap-1.0.12';
```

per esempio in `homrap-1.0.6` (e, se vuoi che si veda in fondo al Profilo, anche `VERSIONE` in `js/viste/profilo.js`). Senza questo passaggio i telefoni continuano a usare la copia vecchia. Con la versione nuova, alla riapertura l'app mostra "Nuova versione disponibile" con il pulsante **Ricarica**. Se aggiungi un file nuovo, aggiungilo anche all'elenco `FILE` in `sw.js` (c'è un test che lo controlla).

### Provarla sul computer

I moduli JavaScript non funzionano aprendo `index.html` con un doppio clic: serve un piccolo server locale. Dalla cartella del progetto:

```
python3 -m http.server 8000
```

e poi apri <http://localhost:8000>.

---

## 2. Struttura dei file

```
index.html              pagina unica dell'app
manifest.webmanifest    nome, icone e colori per l'installazione
sw.js                   service worker: cache per l'uso offline e avviso di nuova versione
css/app.css             tutto lo stile (tema scuro e chiaro)
icons/                  icone 192 e 512 (anche maskable) e apple-touch-icon 180
fonts/                  i due caratteri tipografici dell'app, con le loro licenze

data/esercizi.js        libreria esercizi (numeri e regole, senza testi)
data/attrezzi.js        inventario degli attrezzi e fasce di prezzo
data/soglie-test.js     prove del test e soglie dei livelli, per età e sesso
i18n/it.js              tutte le stringhe in italiano
i18n/en.js              le stesse stringhe in inglese

js/app.js               avvio
js/router.js            navigazione a hash (#/oggi, #/progressi …) e posizione salvata tornando indietro
js/stato.js             stato in memoria e salvataggio
js/db.js                piccolo wrapper su IndexedDB
js/backup.js            backup, checksum, versione dello schema e migrazioni
js/logica.js            logica di allenamento: livelli, scelta esercizi, ripetizioni, piano, progressione, acquisti
js/analisi.js           analisi per Report e Progressi: battito massimo, zone, giri, confronto, frasi, andamento, carico settimanale
js/classifica.js        sfida del mese, codici personali e di gruppo, classifiche, frasi del confronto
js/orologi.js           decoder FIT scritto a mano, lettura di TCX e GPX
js/immagini.js          immagini 1080×1920 da condividere (canvas)
js/figure.js            figure animate degli esercizi: omino schematico disegnato e mosso dal codice
js/audio.js             voce, bip, vibrazione, schermo sempre acceso
js/piattaforma.js       riconoscimento iOS/Android e installazione
js/azioni.js            operazioni comuni a più schermate
js/ui.js                icone SVG, fogli, grafici, sagoma dei muscoli, condivisione
js/demo.js              modalità demo
js/util.js              date, CRC32, base64url, generatore casuale con seme
js/viste/               una schermata per file: onboarding, test, piano, oggi, allenamento, progressi, report, classifica, profilo

tests/run.mjs           test automatici della logica
tests/schermate.mjs     prova facoltativa delle schermate in un browser (serve Playwright)
tests/figure.mjs        controllo di una figura animata dal terminale, con le pose disegnate a caratteri
tests/figure.html       pagina di lavoro per guardare tutte le figure (non fa parte dell'app)
GUIDA-FIGURE.md         come disegnare una figura nuova nello stesso stile, passo per passo, anche con un assistente
GUIDA-SVILUPPO.md       come modificare l'app senza rompere niente: mappa del codice, ricette, trappole
```

`logica.js`, `analisi.js`, `classifica.js`, `orologi.js`, `backup.js`, `figure.js` e `util.js` sono moduli "puri": non toccano né la pagina né l'archivio, quindi si provano con Node.

### Test automatici

```
node tests/run.mjs
```

Serve Node 18 o successivo. Sono 114 test: ripetizioni e obiettivo di giri, scelta degli esercizi con i vincoli di attrezzi e infortuni, progressione (anche con il battito), analisi della sessione per il Report (battito massimo, zone, giri, confronto, frasi), posizione salvata tornando indietro, link dei video, codici personali e di gruppo (andata e ritorno, CRC errato rifiutato, niente battito né età), sfida del mese identica per lo stesso mese, decoder FIT con un file generato apposta, backup e ripristino, coerenza della libreria e delle traduzioni, inglese con le stesse chiavi dell'italiano, manubrio singolo e kettlebell, andamento, carico della settimana e battito di recupero, import in stile Suunto, battiti per giro e progressione a parità di circuito, pulizia dei codici ricevuti, repertorio degli esercizi, assenza di chiamate di rete, figure animate (ossa di lunghezza costante, niente sotto il pavimento, regole delle prove rispettate).

Le schermate si provano con `node tests/schermate.mjs`: apre l'app in un browser a 390 px, tema scuro e chiaro, e controlla che ogni schermata si apra senza errori, più i percorsi principali. È facoltativa e serve Playwright; le istruzioni sono in cima al file.

---

## 3. Come aggiungere esercizi, animazioni e lingue

### Un esercizio

1. In `data/esercizi.js` copia una riga simile e cambia i valori. In cima al file c'è la spiegazione di ogni campo. I più importanti:
   - `id`: nome unico, senza spazi;
   - `schema`: `spinta`, `trazione`, `gambe`, `posteriore`, `core`, `cond` o `mobilita`;
   - `liv`: difficoltà da 1 a 5;
   - `att`: attrezzi richiesti (`[]` = corpo libero);
   - `rif` e `k`: la prova del test di riferimento e il rapporto con quella prova (per esempio `k: 1.6` = se ne fanno il 60% in più rispetto ai piegamenti normali);
   - `eff`: efficacia da 1 a 5 per dimagrire, forza, resistenza, mobilità, salute, atletico, in quest'ordine;
   - `stress`: zone caricate (con 2 o 3 l'esercizio viene escluso a chi ha quella zona infortunata);
   - `fac` e `dif`: id della variante più facile e più difficile. Ricordati di aggiornare anche i vicini, così la catena resta collegata.
2. In `i18n/it.js`, sotto `esercizi`, aggiungi i testi con lo stesso `id`: `nome`, 3 `consigli`, 2 `errori`, `respiro`.
3. Lancia `node tests/run.mjs`: controlla che non manchi niente.
4. Cambia `VERSIONE` in `sw.js`.

La logica non va toccata: l'esercizio entra da solo nella scelta, nelle alternative e nella libreria.

### Il video di un esercizio

Nella scheda di ogni esercizio c'è il pulsante **Guarda un video su YouTube**, che si apre fuori dall'app. Finché non scegli un video, il pulsante apre una ricerca su YouTube con il nome dell'esercizio in italiano più "esecuzione corretta". Nessun esercizio ha per ora un video scelto: i link non sono stati inventati.

Per incollare il link di un video scelto a mano:

1. Apri il video su YouTube, tocca **Condividi** → **Copia link**. Vanno bene i link del tipo `https://youtu.be/…` e `https://www.youtube.com/watch?v=…`.
2. Apri `data/esercizi.js`, cerca la riga dell'esercizio (per esempio `id: 'squat'`) e aggiungi il campo `video` prima della graffa di chiusura, tra apici e con la virgola prima:

   ```js
   { id: 'squat', schema: 'gambe', …, dif: 'squat_jump', video: 'https://youtu.be/INCOLLA_QUI' },
   ```

3. Lancia `node tests/run.mjs`: un test controlla che ogni campo `video` sia un link `https` di YouTube. Se il link non è valido, l'app lo ignora e torna alla ricerca.
4. Cambia `VERSIONE` in `sw.js`.

La frase aggiunta alla ricerca si cambia in `i18n/it.js`, alla voce `esercizio.videoRicerca`.

### Un'animazione

Le figure animate sono disegnate dal codice, in `js/figure.js`: un omino schematico visto di lato, senza immagini e senza librerie. Oggi ne hanno una 38 esercizi su 99 (quelli che entrano più spesso nei piani), più il superman del test.

Per aggiungerne una segui **`GUIDA-FIGURE.md`**: spiega lo stile, le coordinate, il metodo passo per passo, gli sbagli tipici, l'elenco di quelle che mancano e i messaggi già pronti per farsi aiutare da un assistente. In breve: scrivi in `js/figure.js` una funzione con le pose e i passi, la registri in `COSTRUTTORI` con l'`id` dell'esercizio, controlli con `node tests/figure.mjs <id>` e la guardi in `tests/figure.html?id=<id>`.

In alternativa resta valido un file già pronto: metti la GIF, il WebP o l'SVG animato in una cartella (per esempio `anim/pattinatore.webp`), aggiungi all'esercizio il campo `anim: 'anim/pattinatore.webp'` e il percorso all'elenco `FILE` di `sw.js`. Se l'esercizio ha una figura disegnata dal codice, vince quella.

### Una lingua

L'app ha due lingue, italiano e inglese; si sceglie in Profilo → Impostazioni, oppure dal pulsante in alto nella schermata di benvenuto. Per aggiungerne una terza:

1. Copia `i18n/it.js` in un file nuovo, per esempio `i18n/es.js`, rinomina `IT` in `ES` e traduci i valori. Le chiavi restano uguali. I plurali sono scritti `"singolare|plurale"`.
2. In `js/i18n.js` importa il file, aggiungilo a `LINGUE` (`{ it: IT, en: EN, es: ES }`) e a `LOCALI` (`es: 'es-ES'`, che decide il formato di date e numeri e la voce).
3. Aggiungi il nome della lingua alla voce `prof.lingue` di tutti i file di traduzione: il pulsante nel Profilo compare da solo.
4. Aggiungi `./i18n/es.js` all'elenco `FILE` di `sw.js`.

Le chiavi mancanti ricadono sull'italiano. Un test controlla che l'inglese abbia le stesse chiavi, gli stessi segnaposto `{…}` e le stesse forme del plurale dell'italiano: se aggiungi un testo in `it.js`, aggiungilo anche in `en.js`.

### Soglie del test

`data/soglie-test.js` è pensato per essere modificato a mano: ogni riga ha 4 numeri, il minimo per i livelli 2, 3, 4 e 5.

---

## 4. Come funziona la classifica tra amici

Non c'è un server: i risultati viaggiano su WhatsApp come codici di testo.

**Ogni amico**

1. Apre **Classifica** → **Condividi i miei risultati**.
2. Vede cosa contiene il codice. Con "Includi dettagli" spento, il codice contiene solo punteggio della sfida, sessioni e serie.
3. Tocca **Invia il codice** e lo manda nel gruppo. Il codice inizia con `HOMRAP1.`

**Il gestore** (una persona sola del gruppo)

1. Copia da WhatsApp i messaggi con i codici, anche tutti insieme, anche con nomi e orari in mezzo.
2. In **Classifica** → **Incolla codici** li incolla: l'app estrae i codici, scarta quelli rovinati e per ogni amico tiene il più recente. In alto compare "Codici ricevuti X di Y".
3. Tocca l'icona di condivisione in alto a destra (**Pubblica nel gruppo**) e sceglie cosa mandare: il testo con la classifica e il codice di gruppo, l'immagine verticale, oppure solo il codice di gruppo (`HOMRAPG1.`).

**Di nuovo gli amici**: incollano il codice di gruppo in **Incolla codici** e vedono podio, momenti del mese, dettagli e confronti. Toccando un amico si apre il **Confronto**.

Le classifiche sono tre: **Sfida del mese** (un AMRAP di 15 minuti a corpo libero, uguale per tutti, generato dal mese: completa e facilitata nella stessa lista), **Miglioramento** (% al test mensile rispetto al test precedente) e **Costanza** (sessioni e serie di giorni). Si sceglie tra settimana e mese.

Nei codici non entrano mai età, peso, misure, zone delicate o risposte di sicurezza. Il codice ha un controllo (CRC32): se viene tagliato o modificato per sbaglio, l'app lo rifiuta.

---

## 5. Decisioni prese

Scelte fatte dallo sviluppatore dove il documento di progetto lasciava un margine.

**Tecnica**

- Nessuna libreria esterna: tutto è scritto a mano, compresi il decoder FIT e il CRC32.
- IndexedDB con tre archivi (`kv`, `sessioni`, `test`). Lo schema dei dati ha una versione (`SCHEMA` in `js/backup.js`) e un elenco di migrazioni, usato sia all'avvio sia nel ripristino di un backup vecchio. Un backup di una versione futura viene rifiutato.
- Il checksum del backup è un CRC32: riconosce un file rovinato, non è una protezione.
- I caratteri tipografici (Plus Jakarta Sans e Barlow Condensed, licenza SIL Open Font License) sono dentro l'app, nella cartella `fonts/`: dalla 1.0.5 l'app non fa nessuna richiesta a server esterni.
- Un allenamento interrotto (telefono bloccato, app chiusa) viene ripreso alla riapertura.
- Dove `navigator.share` non c'è (per esempio sul computer), testo e codici vengono copiati e i file scaricati.

**Test e livelli**

- Le varianti facilitate contano meno: piegamenti sulle ginocchia 55%, burpees senza salto 70%. Così i livelli restano confrontabili.
- Senza la prova alla sbarra, il livello di trazione è stimato da superman e piegamenti ed è segnato come "stimato".
- La tenuta massima si ferma a 5 minuti.
- Il miglioramento % è la media delle 5 prove.

**Piano e allenamento**

- Le quote del massimo: 50% di base, 38% per Forza, 58% per Resistenza e Dimagrire; le tenute usano l'80% di queste quote (quindi 40% di base).
- Le ripetizioni vengono poi ritoccate per portare il giro intorno ai 3 minuti (5-8 giri in 20 minuti).
- Con 5 o 6 giorni a settimana i giorni in più (E, F) sono leggeri: stessi schemi, circa il 75% delle ripetizioni.
- Con almeno un "sì" al questionario di sicurezza, o con gravidanza o parto recente, il piano parte più leggero: varianti di un livello più facile, −20% di ripetizioni e niente salti.
- Nel Profilo c'è l'interruttore "Evita i salti", per chi ha vicini al piano di sotto.
- Un esercizio con stress 2 o 3 su una zona infortunata viene escluso; con stress 1 resta. Le zone "da sforzare meno" abbassano solo il punteggio.
- Il rematore inverso sotto il tavolo è proposto con un avviso di sicurezza ben visibile.
- Il test iniziale si può rimandare: nella schermata del test c'è "Lo faccio dopo: prima guardo l'app". Senza test si possono vedere tutte le schede e, con "Guarda l'app con dati di esempio", girare l'app piena (allenamento compreso) in modalità demo. Per allenarsi davvero il test resta obbligatorio: senza test non partono né l'allenamento del giorno né la sfida del mese, e la scheda Oggi lo propone come primo passo.
- Nel giorno di riposo c'è il pulsante "Allenati comunque oggi".
- I tipi di giorno ruotano (A, B, C…) in ordine: se salti un allenamento, la volta dopo riparti da quello saltato.
- La serie di giorni conta gli allenamenti fatti senza saltare una settimana di piano; la settimana in corso non la interrompe.
- La settimana 4 è di scarico (circa −30%); dalla settimana 4 compare in Oggi l'invito al test mensile. Dopo il test l'app propone il piano del blocco successivo, che si accetta o si modifica.
- Il primo promemoria del backup arriva dopo 3 sessioni, poi ogni 14 giorni e dopo ogni test mensile.

**Report della sessione** (versione 1.0.3)

- Il report è una schermata a sé (`#/report/<id della sessione>`). Si apre dal riepilogo di fine allenamento ("Vedi il report"), da Progressi toccando una barra delle ultime sessioni o un giorno colorato del calendario (se quel giorno ha più sessioni, l'app chiede quale), dopo l'import in Profilo → Orologio e anche dalla card "Fatto oggi" in Oggi. Si apre anche dopo l'inserimento manuale di battito e calorie. Dal report, "indietro" riporta al riepilogo, che resta com'era.
- Battito massimo: campo facoltativo in Profilo → "Chi sei?" (da 120 a 230 bpm). Compare solo modificando il profilo, non nelle domande iniziali, per non allungarle. Se è compilato vince sempre. Se manca, si usa la stima dall'età (208 − 0,7 × età) oppure il battito più alto mai registrato dall'orologio, se è maggiore; i valori registrati sotto 100 o sopra 230 bpm sono ignorati come errori del sensore.
- Zone di sforzo, come quota del battito massimo: Z1 sotto il 60%, Z2 60-70%, Z3 70-80%, Z4 80-90%, Z5 dal 90%. Il tempo in zona si calcola tratto per tratto sulla curva; i buchi più lunghi di 4 volte il passo tipico (e di 30 secondi) sono pause dell'orologio e non contano. Con il solo battito medio inserito a mano si vede la zona della media, non il tempo per zona.
- Tempi dei giri: quelli presi dall'app; se mancano (allenamento fatto con l'orologio) i lap del file meno l'ultimo. Se ci sono sia i giri dell'app sia la curva, il battito medio di ogni giro si ottiene allineando le due ore di inizio, quando distano al massimo 15 minuti.
- Il grafico dei giri è una linea a punti e non un istogramma: con le barre che partono da zero un calo del 10-15% quasi non si vede. Più in alto vuol dire giro più lento; la scala parte dal giro più veloce e la riga tratteggiata è la media.
- "Calo finale" = quanto è più lungo in media l'ultimo terzo dei giri rispetto al primo terzo. Fino a +8% il ritmo è "regolare", da +8% calo lieve, da +15% calo forte; da −5% in giù è un finale in crescendo.
- Confronto: con la sessione precedente dello stesso tipo di giorno (per la sfida: stesso mese e stessa variante), escluse quelle interrotte. Se esercizi, ripetizioni, durata o riduzione non sono identici, il report lo dice.
- Lettura: 2 o 3 frasi scelte con regole fisse, in quest'ordine: ritmo dei giri; battito (zona 5 per almeno il 25% del tempo, media dal 90% del massimo, battito salito di almeno 8 bpm nella seconda metà a ritmo costante, altrimenti la fascia della media); confronto (differenze di almeno 0,25 giri, 3 bpm in meno o 5 bpm in più). Senza battito la terza frase è il confronto con l'obiettivo di giri. Le soglie sono in cima a `js/analisi.js` (`SOGLIE_REPORT`), i testi in `i18n/it.js` sotto `rep.frase`. Le frasi sono indicazioni, non un parere medico, e la schermata lo dice.
- Immagine del report (1080×1920): se la sessione ha il battito, l'app chiede prima se metterlo nell'immagine; la scelta proposta per prima è "Senza battito". Età e battito massimo non compaiono mai nell'immagine. Con il battito ci stanno curva, giri e zone; senza, giri e frasi.
- I dati di esempio della demo hanno ora i tempi dei giri e, una sessione su due, la curva del battito, così il report si può provare senza orologio.

**Battito nella progressione suggerita** (versione 1.0.3)

- Il battito conta solo quando c'è: serve il battito medio della sessione (dal file o inserito a mano) e il battito massimo. Senza, la regola è identica a prima.
- Freno: se i giri per aumentare ci sono (due sessioni di fila con almeno un giro sopra l'obiettivo e fatica fino a 8) ma nell'ultima sessione il battito medio è stato dal **90%** del massimo in su, l'app non propone di aumentare. Al posto del suggerimento mostra la card "Per ora resta così" con il motivo e il solo pulsante "Ho capito"; la regola viene rivalutata dopo la sessione successiva.
- Spinta: se per **due sessioni di fila** dello stesso giorno l'obiettivo di giri è raggiunto, la fatica segnata è **fino a 5** e il battito medio è **fino al 75%** del massimo in entrambe, l'app propone di aumentare anche senza il giro in più. Basta una condizione mancante (anche solo una sessione senza battito) perché non scatti.
- La fatica da 9 in su fa sempre proporre di alleggerire, anche con battito basso. Il battito da solo non fa mai proporre di alleggerire.
- Le soglie sono prudenti di proposito, perché il massimo stimato dall'età può sbagliare di una decina di battiti; si cambiano in `js/logica.js` (`BATTITO`). Resta tutto un suggerimento: il piano cambia solo toccando "Accetta".

**Video e navigazione** (versione 1.0.3)

- Il campo `video` degli esercizi è vuoto per tutti: non sono stati inventati link. Un link che non è un indirizzo `https` di YouTube viene ignorato.
- Posizione salvata: ogni pagina aperta riceve un numero nella cronologia del browser. Tornando indietro (freccia dell'app, tasto indietro di Android, gesto di iOS) la pagina riparte da dove era; aprendo una pagina nuova, o andando avanti con il browser, si parte dall'alto. Le frecce "indietro" delle intestazioni tornano davvero indietro nella cronologia quando la pagina precedente è quella attesa; altrimenti aprono la pagina madre dall'alto. Anche "Salva" in una voce del Profilo riporta al Profilo nel punto in cui era (tranne quando la modifica richiede di rivedere il piano). Le posizioni restano in memoria finché l'app è aperta, e sopravvivono a una ricarica.

**Versione 1.0.12**

- *Figure per la coda del riscaldamento.* Dopo la parte fissa, il riscaldamento propone i primi tre esercizi del giorno, nella variante facilitata se c'è. Ho contato quali escono in 4000 piani generati e ho disegnato quelli che mancavano: split squat bulgaro (piede dietro sulla sedia), rematore e squat agli anelli, aperture con elastico, distensioni a terra con manubri, trazioni negative, distensioni con elastico. Ora tutti gli esercizi che l'app propone da sola nel riscaldamento hanno la figura; in tutto le figure sono 50 esercizi su 99.
- Le distensioni a terra a un braccio usano la stessa figura di quelle a due: il braccio aperto a terra va verso chi guarda e di profilo non si vedrebbe. Le trazioni negative usano le pose delle trazioni con un altro ritmo: salita veloce, discesa costante in 3,5 secondi.
- Le aperture con elastico sono la seconda figura vista di fronte (`fronte: true`). Di fronte le braccia tese in avanti andrebbero accorciate: partono piegate a rombo, con le mani davanti al petto, e l'elastico tra le mani resta nei testi. Nelle distensioni con elastico l'elastico si vede solo quando si tende, davanti al busto. Anelli e TRX pendono da un aggancio grigio; la cinghia, che si tiene in mano, è arancione.
- Il 90/90 delle anche ha di nuovo la figura, con le gambe ripiegate a terra: rispetto a quanto scritto nella 1.0.11, la si tiene come promemoria per chi ha già visto l'esercizio.
- Restano senza figura dieci esercizi che possono finire nel riscaldamento solo se li si sceglie a mano con «⇄» (jumping jack, appeso alla sbarra, trazioni al petto, ginocchia al petto alla sbarra, rematore a un braccio, kettlebell swing, piegamenti sulle push-up bars e agli anelli, good morning con elastico, salto con la corda): sono nell'elenco di `GUIDA-FIGURE.md`.
- *Quantità sempre dentro la bolla.* La bolla con ripetizioni e kg (`.rip`) poteva restringersi sotto la larghezza del suo testo, che usciva verso l'icona «⇄». Ora non si restringe mai: in una riga stretta va a capo il nome dell'esercizio. L'etichetta FOCUS sta sopra il nome, per lasciargli spazio (anteprima, piano, Oggi). Nella lista grande dell'allenamento con l'orologio la quantità va sotto il nome, su una riga sola, invece di spezzarsi in due o tre righe accanto al nome. Controllato a 390 e 360 px con le quantità più lunghe che l'app scrive (per esempio «15/lato · 18 kg»).

**Versione 1.0.11**

- *Figure del riscaldamento e del defaticamento.* Ora hanno la figura le rotazioni toraciche, il world's greatest stretch e lo step jack, così la parte fissa del riscaldamento ha tutte le figure (con il cat-cow che c'era già) e nel defaticamento manca solo il 90/90. Sono approssimazioni: esercizi che di profilo si capiscono a fatica, disegnati per mostrare il movimento principale dei consigli, mentre il resto (il cambio di lato, la rotazione vera del torace) resta nei testi. Nelle rotazioni toraciche la mano dietro la nuca è coperta dalla testa e a metà strada il braccio si chiude, come un gomito che punta verso chi guarda; nel world's greatest stretch il braccio sale al soffitto passando davanti, come nel plank laterale. In tutto le figure sono 41 esercizi su 99.
- Lo step jack è la prima figura vista di fronte: il campo `fronte: true` disegna la gamba e il braccio del lato sinistro a colore pieno invece che più chiari, e un test controlla che sia così. È l'unica modifica al motore, ed è documentata in `GUIDA-FIGURE.md`. Rispetto a quanto scritto nella 1.0.7, lo step jack non è più tra gli esercizi senza figura.
- Il 90/90 delle anche resta senza figura: i suoi due angoli di 90° stanno sul pavimento e, visti di lato, si schiacciano in una linea. Dopo due tentativi sembrava un'altra cosa (seduti sui talloni che si inchinano): meglio nessuna figura che una che confonde.

**Versione 1.0.10**

- *«?» durante l'allenamento.* Sulla scheda dell'esercizio in corso c'è un «?» nell'angolo: apre un foglio con la figura animata (se l'esercizio ce l'ha), i consigli sulla posizione, gli errori comuni, la respirazione ed eventuali avvertenze. Si chiude con «Ho capito» e si resta esattamente dov'eri: stesso esercizio, stesso giro. Lo stesso «?» c'è accanto a ogni esercizio nella modalità orologio e accanto al nome nel riscaldamento e nel defaticamento.
- Il «?» sta fuori dal pulsante della scheda (che passa all'esercizio dopo), così toccarlo non fa avanzare il circuito. Ha un'area di tocco di 46 px anche se il cerchio è più piccolo.
- Mentre il foglio è aperto il tempo dell'AMRAP continua: è un allenamento a tempo, e fermarlo da solo cambierebbe il risultato. Il foglio lo dice («se ti serve, metti in pausa»).
- *Cambio di posizione nelle sequenze guidate.* Tra un esercizio e l'altro ci sono 10 secondi per mettersi in posizione, con un conto alla rovescia, il nome e la figura dell'esercizio che arriva e il primo consiglio; «Sono pronto» li salta. La voce annuncia «Cambia posizione. Prossimo: …» e poi «Via!». Anche «Avanti» durante un esercizio porta al cambio, non direttamente al passo dopo.
- L'avevi chiesto per il defaticamento; l'ho messo anche nel riscaldamento, perché lì si passa allo stesso modo da in piedi a terra (step jack → cat-cow). Così il riscaldamento dura 6 minuti invece di 5 e il defaticamento circa 3 e mezzo: le etichette dei pulsanti ora calcolano la durata da sole.

**Versione 1.0.9**

- *Timer dell'esercizio a tempo.* Nell'allenamento, quando l'esercizio del momento è in secondi (plank 30", sedia al muro, cat-cow), sotto la sua scheda c'è un timer: «Avvia», poi «Da capo» per farlo ripartire da zero, e a fine tempo un bip, la vibrazione e la voce («Stop!»). Prima il tempo andava contato a occhio sull'orologio grande. Il timer usa lo stesso tempo dell'AMRAP, quindi si ferma da solo con la pausa; vale per l'esercizio e il giro in cui è partito. Negli esercizi per lato, finito il primo, il pulsante diventa «Altro lato».
- *Ricominciare da zero, ovunque ci sia un tempo.* Il principio è quello chiesto: chi ricomincia può solo fare di più, mai risultare migliore di quanto ha fatto.
  - *Prova del test:* durante la prova, «Ricomincia la prova da zero» riporta tempo e conteggio a zero e torna al pulsante di partenza, così ci si prende il tempo che serve (togliere una collana, sistemare il telefono). Il conteggio si azzera, altrimenti il risultato varrebbe più di 60 secondi.
  - *AMRAP:* «Ricomincia da zero» compare quando metti in pausa, ed è anche nel foglio che si apre con la X. Il tempo torna pieno e i giri ripartono da uno: quelli fatti prima non contano, perché tenerli con il tempo azzerato gonfierebbe il risultato e falserebbe i confronti. Il riscaldamento fatto resta fatto: dopo 3 secondi di conto alla rovescia si riparte.
  - *Riscaldamento e defaticamento:* «Ricomincia questo esercizio» riporta il passo al suo tempo pieno.
  - Nel test e nell'AMRAP si chiede conferma, perché un tocco sbagliato costerebbe la prova; il timer dell'esercizio e il passo del riscaldamento ripartono subito.
- *«+1 GIRO» sempre intero sullo schermo.* La schermata dell'allenamento ora è alta esattamente quanto lo schermo e «+1 GIRO» è l'unico blocco che si accorcia (fino a 92 px). Sotto i 760 px di altezza tempo, giro e statistiche diventano più compatti. Prima, dopo il primo giro, a 667–740 px quasi metà del pulsante finiva sotto il bordo.

**Versione 1.0.8**

- *Testo non selezionabile.* Tenendo premuto, il testo dell'interfaccia non si evidenzia più: in un'app installata è una distrazione, e durante un allenamento capita per sbaglio (sul tasto +1, sul contatore dei giri). Restano selezionabili, perché lì copiare serve: i campi in cui si scrive, i codici della classifica e le note del report. Su iPhone sparisce anche il menu che compare tenendo premuto un link.

**Versione 1.0.7**

- *Figure per gli esercizi più usati.* Ho contato quali esercizi finiscono più spesso in 4000 piani generati (metà senza attrezzi) e ho disegnato quelli: ora ha la figura circa il 90% delle voci di un piano a corpo libero, e l'85% contando anche i piani con attrezzi. In tutto 38 esercizi su 99, più il superman del test.
- Restano senza figura gli esercizi che si muovono di lato (squat cosacco, jumping jack, step jack, pattinatore, pugilato a vuoto, piegamenti dell'arciere): l'omino è visto di profilo e lì non si capirebbero. Meglio nessuna figura che una figura che confonde.
- Due esercizi che di profilo sono identici usano la stessa figura: i piegamenti a diamante quella dei piegamenti, il chin-up quella delle trazioni. La differenza (mani vicine, presa inversa) resta nei testi.
- Superman Y-T-W: di profilo si vedono la Y (braccia avanti) e la W (gomiti tirati indietro); la T, con le braccia aperte verso chi guarda, non si può mostrare.
- Plank laterale: è disegnato come lo si vede di fronte, con l'avambraccio a terra e l'altro braccio verso il soffitto.
- Le figure a pancia in su hanno la testa a sinistra, le altre a destra: così ginocchia e gomiti si piegano dal lato giusto senza eccezioni nel codice.
- Il motore ha qualche strumento in più, tutti usati da almeno una figura e coperti dai test: secondo braccio, schiena che si incurva (cat-cow, hollow hold), mobili e muri (sedia, panca, tavolo, parete), peso in mano, elastico che segue la mano.
- Ogni figura dichiara quali punti devono restare fermi (`fermi`): un test controlla che non scivolino, insieme a lunghezza delle ossa, pavimento, scatti e chiusura del ciclo.
- `tests/figure.html` è una pagina di lavoro per guardare tutte le figure dal telefono o dal computer; `tests/figure.mjs` fa gli stessi controlli dal terminale e disegna le pose a caratteri, per chi lavora senza browser. Nessuna delle due fa parte dell'app: non sono nella cache del service worker.
- `GUIDA-FIGURE.md` raccoglie il metodo per disegnare le figure che mancano, con i messaggi pronti per farle fare a un assistente una alla volta.

**Versione 1.0.6**

- *Figure animate.* Sono disegnate dal codice (SVG con animazione nativa, nessun file immagine): pesano poco, seguono il tema scuro e chiaro e funzionano offline. Sono volutamente schematiche, un omino a tratti visto di lato: mostrano il movimento e il punto in cui la ripetizione vale, non sostituiscono un video.
- Le figure sono otto: le cinque prove del test, le due varianti facilitate (piegamenti sulle ginocchia, burpees un piede alla volta) e le trazioni, che nel test sono la sesta prova facoltativa. Il superman esiste solo come prova del test, quindi la sua figura non ha una scheda in libreria.
- Dove compaiono: nel test, prima di ogni prova e durante il recupero (la figura è quella della prova successiva, già nella variante scelta); nella scheda dell'esercizio, sopra i muscoli. Durante il conto alla rovescia e la prova la figura sparisce, per lasciare spazio al tempo e al contatore.
- Ogni figura rispetta la regola scritta della prova, e un test lo controlla: cosce parallele nello squat, petto a un pugno da terra nei piegamenti, petto a terra e salto con le mani sopra la testa nei burpees, mento sopra la sbarra nelle trazioni.
- Il movimento si calcola sugli angoli delle ossa, non sui punti: così braccia e gambe hanno sempre la stessa lunghezza. Il ritmo è quello di un'esecuzione controllata (squat 2,2 s, piegamenti 2,4 s, burpees 3,5 s), non quello massimo.
- Un tocco sulla figura la ferma e la fa ripartire. Se il telefono ha attiva l'opzione "riduci movimento", la figura resta ferma: mostra la posizione che conta e, in trasparenza, quella di partenza.
- La sbarra delle trazioni, che di lato si vedrebbe come un punto, è disegnata come un tratto orizzontale: è meno fedele ma si capisce subito.
- Nel test il pulsante di partenza ("Via", "Avvio") resta agganciato in fondo allo schermo: con la figura, sui telefoni piccoli la pagina può scorrere, e il pulsante deve restare a portata di dito. Sugli schermi più bassi di 700 px la figura del test è più piccola.
- *Ripetizioni scritte a mano.* Nel test, a tempo scaduto, il numero grande si può toccare e scrivere (resta anche il tasto +1): chi conta a mente non deve più toccare +1 trenta volte. Durante il minuto il numero non è scrivibile, per non far comparire la tastiera mentre ci si muove. Nelle trazioni, che non hanno tempo, si può scrivere da subito. Il massimo è 999.

**Versione 1.0.5**

- *Import controllato su file veri.* Quattro allenamenti di un Suunto Race S (settembre 2026) sono stati letti e confrontati con un secondo lettore scritto apposta: inizio, durata, battito medio e massimo, calorie, curva e lap coincidono. Da quei file sono nate tre aggiunte: ogni lap salva tempo trascorso, tempo senza pause, battito medio e inizio; si salva la *copertura* del sensore (quota dei secondi che hanno il battito: in tre file su quattro era tra il 76 e l'84%); si salvano i secondi di pausa.
- *Cosa si usa e cosa no.* Per misurare i progressi l'app usa solo conteggi e misure: giri, tempo dei giri, battito. Non usa calorie, tempo di recupero ed EPOC dell'orologio, che sono stime.
- *Battiti per giro.* È il battito medio di un giro per la sua durata: quanti battiti costa un giro. Si calcola solo sui giri completi; un giro con più di 10 secondi di pausa viene scartato. Con i giri dell'app serve la curva allineata; con i lap dell'orologio si usa il battito medio del lap. Qualità: buona con copertura dal 90%, discreta dal 70%, scarsa sotto il 70% (in questo caso la sessione non entra nell'andamento).
- *A parità di circuito.* Giri e battiti per giro si confrontano solo tra sessioni con lo stesso circuito: stesso giorno, stessi esercizi, ripetizioni, kg, durata e nessuna riduzione; per la sfida stesso mese e variante. Quando il piano cambia (per esempio accettando un suggerimento) parte una serie nuova. In Progressi la carta "A parità di circuito" confronta la media della prima metà della serie con quella della seconda e dà un verdetto solo se i dati bastano: per i giri bastano 2 sessioni e 0,25 giri di differenza (è un conteggio); per i battiti per giro servono almeno 3 sessioni valide e almeno il 5% di differenza, perché il battito cambia di qualche punto da un giorno all'altro; con 3 sessioni il verdetto è "indicativo", da 4 "attendibile". Le soglie sono in `js/analisi.js` (`SOGLIE_MISURA`).
- *Allenamenti fatti solo con l'orologio.* Se un file non corrisponde a nessuna sessione dell'app, si può creare un allenamento dall'orologio (tipo `orologio`): entra nel calendario, nel carico della settimana e in Progressi, nella scheda "Orologio". Gli si dà un nome di circuito: si confrontano solo allenamenti con lo stesso nome, e senza nome non si confronta con niente. Per questi allenamenti il confronto è sul tempo del giro (dal 3% in su) e non sul numero di giri, perché la durata registrata cambia. Non contano per la serie di giorni, per il piano e per la classifica. Lo stesso file importato due volte non crea doppioni.
- *Libreria esercizi.* Da 54 a 99 esercizi. Ogni attrezzo (tranne il tappetino, che è solo comodità) ha almeno 3 esercizi su più livelli; ogni schema ha esercizi per tutti i livelli da 1 a 5, e a corpo libero li copre tutti tranne la trazione, dove dal livello 4 servono la sbarra o gli anelli. La panca, che prima non sbloccava niente, ora ha tre esercizi. In "Cosa comprare dopo" la varietà conta fino a 6 esercizi per attrezzo, così un attrezzo con tanti esercizi non scavalca quello che serve davvero. La libreria è ordinata per livello.
- *Sicurezza dei codici incollati.* I dati che arrivano da un codice vengono ripuliti prima dell'uso (`normalizzaMembro`): restano solo i campi previsti, del tipo giusto e nei limiti. Un codice scritto a mano non può portare testo o numeri strani nelle schermate.
- *Demo.* Con i dati di esempio accesi non si può salvare un backup, cancellare tutti i dati o condividere i codici della classifica: il backup conterrebbe dati finti, la cancellazione eliminerebbe anche i dati veri messi da parte, i codici manderebbero agli amici risultati di esempio.
- *Correzioni.* Un suggerimento di progressione poteva proporre lo stesso esercizio per due posti del circuito: ora non più. I fogli aperti si chiudono quando si cambia pagina. Il tempo del giro dei lap dell'orologio non comprende più le pause.

**Versione 1.0.4**

- *Un solo manubrio.* In Attrezzatura, sotto i kg dei manubri, c'è l'interruttore "Ho un solo manubrio". Non viene trattato come una kettlebell (lo swing con un manubrio è un altro movimento). Gli esercizi che vogliono due manubri hanno il campo `paio: true` in `data/esercizi.js` (distensioni a terra e lento avanti) e non vengono proposti a chi ne ha uno; al loro posto ci sono due esercizi nuovi a un braccio, con le ripetizioni per lato, disponibili anche a chi ha due manubri. Rematore, goblet squat e stacco rumeno (un peso tenuto con due mani) restano.
- *Kettlebell.* Prima serviva a due soli esercizi, ora a sei: goblet squat, swing, rematore a un braccio, stacco rumeno e le due spinte a un braccio. In "Cosa comprare dopo" il punteggio conta una volta sola la versione a due manubri e quella a un braccio, e la kettlebell riceve un bonus più basso per la trazione, così per chi non ha attrezzi il primo consiglio per la trazione resta sbarra o elastici.
- *Note e fastidi nel report.* Le note scritte a fine allenamento e gli esercizi segnalati compaiono in fondo al report.
- *Correggere o cancellare una sessione.* Dal report: "Correggi i dati" cambia giri, ripetizioni dopo l'ultimo giro, fatica e note; i tempi dei giri e i dati dell'orologio non si toccano. "Elimina" chiede conferma e toglie la sessione da progressi, record, progressione e classifica. Non c'è un cestino: una sessione eliminata si recupera solo da un backup.
- *Andamento in Progressi.* Per il tipo di giorno scelto, due grafici separati (battito medio e calo finale) sulle ultime 8 sessioni complete e a ripetizioni piene, e una frase che confronta la prima e la seconda metà delle sessioni con il battito: ne servono almeno 4; contano differenze di almeno 3 bpm e 0,25 giri.
- *Carico della settimana.* Carico = minuti di allenamento × fatica segnata (5 se manca; per una sessione interrotta i minuti davvero fatti). In Progressi le ultime 6 settimane. L'avviso, in Oggi e in Progressi, scatta in due casi: la settimana in corso è già almeno il 30% sopra la media delle 3 precedenti (con almeno 2 sessioni questa settimana e 2 settimane di confronto), oppure le ultime 3 sessioni hanno tutte fatica da 8 in su. È solo un avviso: non cambia il piano. "Ho capito" lo nasconde fino alla settimana dopo. Le soglie sono in `js/analisi.js` (`SOGLIE_CARICO`).
- *Battito di recupero nel test.* Facoltativo: nel recupero dopo i burpees si possono scrivere il battito appena finita la prova e quello dopo un minuto (quando il timer segna 0:30; se hai compilato il primo, la voce te lo ricorda). L'app mostra di quanto è sceso e lo confronta con il test precedente, senza dare giudizi "buono/scarso": le soglie di riferimento sono cliniche e non adatte a un'app. Non cambia i livelli e non entra nei codici della classifica.
- *Inglese.* Tutta l'app è tradotta, compresi i testi degli esercizi e gli avvisi vocali. La lingua predefinita resta l'italiano, anche su un telefono in inglese. In inglese date e numeri usano il formato britannico e la ricerca del video usa il nome inglese dell'esercizio più "proper form".

**Orologio**

- Nel file dell'orologio l'ultimo lap, quello chiuso dallo stop, è considerato il giro incompleto: i giri sono i lap meno uno.
- Apple Watch: l'iPhone non esporta i singoli allenamenti, quindi la guida rimanda a un'app esterna che esporti in FIT, senza nominarne una (i nomi invecchiano).

**Classifica**

- Formato dei codici: prefisso, punto, base64url di 1 byte (compresso sì/no), 4 byte di CRC32 e il JSON, compresso con deflate-raw solo se diventa più corto.
- La sfida del mese ha 4 esercizi presi da 4 schemi diversi, scelti con un generatore casuale che usa il mese come seme: stessa sfida per tutti, senza server.
- Le frasi del Confronto nascono da regole sui dati (sessioni, media giro, singole prove) e non parlano mai di corpo o peso.
- Battito, calorie, fatica ed età non entrano mai nei codici, né in quello personale né in quello di gruppo: un test lo controlla anche con sessioni che hanno i dati dell'orologio. Il battito massimo serve solo ai calcoli fatti sul telefono.

**Demo**

- La modalità demo mette da parte i dati veri e li rimette al loro posto quando la spegni.

---

## 6. Limiti noti

- **«?» e cambio di posizione (1.0.10):** provati in Chrome senza interfaccia a 390 px, alti 667 e 844, tema scuro e chiaro; non su un telefono vero. Il foglio del «?» mostra solo testi e figure che l'app ha già: per gli esercizi senza figura ci sono solo i consigli.
- **Ricominciare e timer dell'esercizio (1.0.9):** provati in Chrome senza interfaccia a 390 px, alti 667 e 844, tema scuro e chiaro, in italiano e in inglese; non su un telefono vero. Se registri anche con l'orologio, quando ricominci l'AMRAP ricomincia anche lì (o almeno premi Lap): altrimenti il file contiene anche la partenza falsa e i lap non coincidono con i giri dell'app. Sotto i 650 px di altezza (iPhone SE di prima generazione, o il browser con le sue barre) «+1 GIRO» può restare tagliato di qualche pixel quando c'è il timer dell'esercizio.
- **Figure animate (1.0.6):** provate con i test automatici e in Chrome senza interfaccia a 390 px, tema scuro e chiaro, anche con "riduci movimento"; non su un telefono vero. Usano l'animazione nativa dell'SVG, presente in Chrome, Safari e Firefox attuali; su un browser che non la avesse la figura resterebbe ferma nella posizione di partenza. Sono schematiche: non mostrano la larghezza dei piedi o delle mani, né gli errori da evitare, che restano nei testi. Dalla 1.0.7 hanno la figura 38 esercizi; gli altri 61 non ne hanno ancora una, e 13 di questi non si possono disegnare di profilo. Le figure aggiunte nella 1.0.7 sono state controllate una per una su fogli di fotogrammi, non in movimento su un telefono.
- **Novità della 1.0.5** (import dall'orologio, battiti per giro, scheda Orologio, esercizi nuovi, caratteri dentro l'app): provate con i test automatici, con i quattro file veri del Suunto e con `tests/schermate.mjs` in Chrome senza interfaccia a 390 px, tema scuro e chiaro. Non provate su telefoni veri.
- **Novità della 1.0.4** (manubrio singolo, correzione ed eliminazione delle sessioni, andamento, carico, battito di recupero, inglese): provate con i test automatici e in Chrome senza interfaccia a 390 px, tema scuro e chiaro. Non provate su telefoni veri.
- **Inglese:** la traduzione non è stata riletta da un madrelingua. Gli avvisi vocali in inglese dipendono dalle voci installate sul telefono.
- **Battito di recupero:** va letto dall'orologio e scritto a mano durante il recupero, quindi dipende da quanto sei puntuale nel guardarlo.
- **Carico della settimana:** conta solo gli allenamenti fatti nell'app; la fatica è quella che segni tu.
- **Report, suggerimenti con il battito, video e ritorno indietro (1.0.3):** provati con i test automatici e in Chrome senza interfaccia a 390 px, tema scuro e chiaro, con i dati della demo e un file TCX generato apposta. Non sono stati provati su telefoni veri né con file veri degli orologi.
- **Battito massimo e zone:** la stima dall'età può sbagliare di una decina di battiti, quindi zone e soglie dei suggerimenti sono indicative finché non scrivi il tuo massimo nel profilo. La curva salvata ha al massimo 120 punti: su 20 minuti il tempo in zona è preciso a circa 10 secondi. Non è una valutazione medica.
- **Giri dell'app e curva dell'orologio:** il battito per giro è giusto solo se telefono e orologio hanno l'ora sincronizzata. Se le due ore di inizio distano più di 15 minuti, o se il file non ha l'ora, la curva viene considerata partita insieme all'AMRAP.
- **Sessioni senza tempi dei giri** (fatte con l'orologio senza importare il file, o inserite a mano): il report mostra solo numeri, confronto e frasi.
- **Video:** finché il campo `video` è vuoto si apre una ricerca, e i risultati li decide YouTube. Come si apre "fuori dall'app" dipende dal telefono: su Android nell'app YouTube o nel browser, su iPhone può aprirsi in una scheda sopra l'app.
- **Posizione salvata:** se nel frattempo la pagina è diventata più corta, si torna nel punto più vicino possibile. Chiudendo del tutto l'app le posizioni si perdono.
- **Immagine del report:** con il battito non resta spazio per le frasi di lettura.
- **Provata in un browser desktop** (Chrome senza interfaccia, 390 px, tema scuro e chiaro) e con i test automatici. Non è stata provata su un iPhone e su un Android veri: installazione, voce, vibrazione, schermo sempre acceso e condivisione verso WhatsApp vanno verificati sui telefoni.
- **iPhone:** la vibrazione non esiste nelle web app; la voce può restare muta se il telefono è in modalità silenziosa; lo schermo sempre acceso richiede iOS 16.4 o successivo e, nell'app installata, sulle versioni di iOS meno recenti può non funzionare. Se l'app non viene installata, Safari può cancellare i dati dopo 7 giorni di inattività: l'app lo ricorda con un avviso fisso.
- **Timer in secondo piano:** se durante l'AMRAP cambi app o blocchi il telefono, il tempo continua a scorrere correttamente, ma gli avvisi vocali di quel periodo vanno persi.
- **Decoder FIT:** legge i messaggi session, lap e record (tempo, battito, calorie). È stato provato con quattro file veri di un Suunto Race S e con file generati dai test, non con file di altre marche: se un file non viene letto, c'è sempre l'inserimento manuale.
- **Battito al polso:** negli esercizi a corpo libero il sensore ottico perde battiti (nei file veri fino a un secondo su quattro) e può sbagliare. Per questo i battiti per giro valgono come andamento su più sessioni e non come confronto tra due giorni; una fascia toracica darebbe dati migliori.
- **Battiti per giro:** misurano lo sforzo del cuore, non quello dei muscoli: in un circuito molto di forza dicono meno. Risentono di sonno, caldo, caffè e ora del giorno.
- **Allenamenti dall'orologio:** l'app non sa che esercizi c'erano. Il confronto è onesto solo se dai lo stesso nome a circuiti davvero uguali. I lap sono giri solo se hai premuto Lap a ogni giro.
- **Esercizi nuovi (1.0.5):** ripetizioni e tempi di partenza sono stimati dal test, come per gli altri; i primi allenamenti servono all'app per tararli sui tuoi tempi reali.
- **Soglie dei livelli:** sono valori ragionevoli, non uno standard scientifico. Si ritoccano in `data/soglie-test.js`.
- **Sagoma dei muscoli:** è volutamente schematica. Non ci sono animazioni (la struttura per aggiungerle è pronta).
- **Un solo profilo per telefono**, come da progetto.

---

HoMRAP non sostituisce un medico o un allenatore. In caso di dolore, capogiri o fiato corto anomalo, fermati.
