# Catalogo STL Telegram

Catalogo locale per Windows. Cerca modelli STL e archivi sul disco e, se colleghi Telegram, cerca anche foto e file nei gruppi e canali che scegli.

## Installazione e avvio

1. Scarica [Catalogo-STL-Telegram.zip](https://github.com/diegopennesi/CatalogoSTLTelegram/blob/main/Catalogo-STL-Telegram.zip) ed estrai la cartella **Catalogo STL**.
2. Installa [Python 3.12 o successivo per Windows](https://www.python.org/downloads/windows/) con **pip** e **Tcl/Tk**.
3. Apri un terminale nella cartella estratta e installa le dipendenze una volta.

   ```powershell
   py -3 -m pip --isolated install --only-binary=:all: --require-hashes -r requirements.txt
   ```

   Se Windows non riconosce `py`, usa `python -m pip install -r requirements.txt`.
4. Estrai e usa il programma da una cartella modificabile solo dal tuo utente Windows. Fai doppio clic su **Avvia Catalogo STL.cmd** e usa la scheda aperta dal programma. Puoi ricaricarla. Se la chiudi, chiudi anche il programma e riavvialo per aprirne una nuova.
5. Al primo avvio, scegli la cartella che contiene i modelli. Puoi usare **Sfoglia** o incollare il percorso, poi premere **Usa cartella**. Il catalogo ricorda la scelta per il tuo utente Windows.

## Cerca e apri i file sul disco

- Usa **Categorie locali** a sinistra e, quando disponibile, il filtro per sottocartella. La barra cerca nel nome del modello, dell’archivio o della cartella.
- Il catalogo raggruppa i pezzi STL dello stesso modello in una riga e mostra gli archivi ZIP e RAR come voci singole. Indicizza gli archivi in base all’estensione, quindi può mostrare anche uno ZIP che contiene soltanto PDF.
- Passa il mouse sul nome per vedere l’anteprima grande. Se ci sono più immagini, scorrono ogni **3 secondi** con una dissolvenza. Quando mancano i JPG, il catalogo genera le anteprime dagli STL in locale.
- Fai clic su una riga per aprire la cartella in **Esplora file** o selezionare il file o l’archivio.
- Premi **Aggiorna indice** dopo aver aggiunto o spostato file. **Cambia cartella** permette di passare a un’altra libreria.

Le anteprime locali elaborano solo i singoli file selezionati. Un archivio ZIP interno memorizzato senza compressione può essere letto direttamente. Se è compresso, il catalogo usa un temporaneo fino a **64 MiB per ZIP interno** e interrompe la scansione quando raggiunge il budget di **128 MiB per operazione**. Anche i singoli temporanei RAR sono limitati a **32 MiB per JPG** e **64 MiB per STL**. I temporanei vengono chiusi e rimossi automaticamente. I file oltre i limiti restano visibili e apribili da Esplora file.

Per mostrare le anteprime RAR serve **UnRAR 7.30 o successivo**. Il catalogo lo cerca nella propria cartella o nell’installazione di WinRAR. [Download ufficiale RARLAB](https://www.rarlab.com/rar_add.htm)

Per leggere le anteprime negli archivi RAR serve **UnRAR**, disponibile con WinRAR o come comando `unrar`. Puoi comunque aprire la posizione del RAR in Esplora file.

## Collega Telegram

1. Esegui **Installa supporto Telegram.cmd** e riavvia il catalogo.
2. In [my.telegram.org](https://my.telegram.org/), apri **API development tools** per ottenere il tuo **API ID** e **API hash**.
3. Nel catalogo premi **Telegram**, inserisci i due valori e premi **Genera QR**.
4. Sul telefono, in Telegram, apri **Impostazioni → Dispositivi → Collega dispositivo desktop** e scansiona il QR. Inserisci nella finestra locale la password della verifica in due passaggi solo se richiesta.
5. Spunta i gruppi o canali in cui vuoi cercare e premi **Salva selezione**. Puoi filtrare l’elenco per nome o per cartella Telegram.

## Cerca e apri i risultati Telegram

1. Attiva **Cerca anche su Telegram** e digita nella stessa barra che usi per i file sul disco.
2. Per restringere la ricerca, seleziona un canale, un gruppo o **Intera cartella** nella sezione **Telegram** a sinistra. **Tutte le fonti** ripristina la ricerca in tutte le fonti salvate.
3. In **Risultati Telegram**, apri la sezione del canale o gruppo e scorri le righe. Gli STL e gli archivi ZIP, RAR e 7Z appaiono sopra le foto, con la dimensione quando disponibile.
4. Passa il mouse sul titolo per vedere l’anteprima grande. Le foto di un album scorrono ogni **3 secondi**. Puoi anche premere **Mostra foto** per tenere un’immagine aperta nella riga.
5. Premi **Apri file in Telegram** per andare al messaggio con l’allegato. Da lì puoi scaricarlo direttamente in Telegram. Il link è disponibile per i messaggi per cui Telegram consente il collegamento.

Il catalogo privilegia le foto associate al file o allo stesso album. Se mancano, cerca una foto entro cinque minuti dal messaggio, nello stesso gruppo o canale. L’etichetta **Foto vicina** indica un abbinamento per orario.

La ricerca usa il testo e le didascalie indicizzati da Telegram e confronta i nomi degli ultimi 100 documenti di ogni fonte. Una foto priva di nome e didascalia può comparire come anteprima associata a un file. Se Telegram impone una pausa, il conto alla rovescia compare accanto a **Risultati Telegram**. La ricerca locale resta disponibile.

Il catalogo apre gli allegati tramite il messaggio nel client Telegram. Per le anteprime carica in memoria le miniature e, quando necessario, piccoli allegati che sono essi stessi immagini. **Disconnetti** mostra l’esito della revoca e, se Telegram non la conferma, conserva la sessione per consentire un nuovo tentativo.

## Dati e preferenze

- Il catalogo funziona sul tuo PC. Puoi passare dal **tema scuro** al **tema chiaro** con il pulsante in alto.
- La cartella scelta è memorizzata in `%LOCALAPPDATA%\Catalogo STL\cartella.json`.
- Lo ZIP contiene il programma e le istruzioni. Ogni utente sceglie la propria cartella e collega il proprio account.
