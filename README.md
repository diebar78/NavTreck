# NavTreck

App Android per escursionisti: mappe topografiche e vettoriali con curve di livello, registrazione delle tracce,
waypoint con foto, sentieri segnati con profilo altimetrico, punti di interesse, geologia, archeologia e aree protette,
navigazione verso un punto, condivisione della posizione in gruppo.

© 2026 Diego Barucco – software proprietario, distribuito gratuitamente.

## Scaricare l'app

**[⬇ Scarica l'ultima versione (NavTreck.apk)](https://github.com/diebar78/NavTreck/raw/app/NavTreck.apk)**

[Versione e novità](catalogo.json)

**Far scaricare l'app a un amico:** in NavTreck, menu ≡ → **Condividi e aggiorna NavTreck**: QR da inquadrare, link da copiare o inviare su WhatsApp, oppure invio del file senza Internet.

## Installare

1. Apri il link qui sopra dal telefono Android (Android 8 o successivo) e scarica `NavTreck.apk`.
2. Tocca il file scaricato. La prima volta Android chiede di consentire l'installazione di app da questa fonte
   (il browser o il gestore file): consenti e torna indietro.
3. Tocca **Installa**. Se compare un avviso di Play Protect sull'app sconosciuta, scegli «Installa comunque»:
   NavTreck non è distribuita dal Play Store.
4. Alla prima apertura consenti l'accesso alla posizione (per la mappa e la registrazione) e alle notifiche
   (per la registrazione a schermo spento).

**Aggiornare:** dalla 0.14.0 NavTreck avvisa da sola quando c'è una nuova versione (menu ≡ → Condividi e aggiorna NavTreck). Oppure scarica e installa la nuova versione sopra quella presente. Tracce, waypoint e impostazioni restano.
Non serve disinstallare (disinstallando si cancellano i dati: prima fai un backup da Impostazioni → Backup e ripristino).

## Dati aggiuntivi

| Pacchetto | Contenuto | Dimensione |
|---|---|---|
| [Curve di livello – Sicilia e isole minori](https://github.com/diebar78/NavTreck/raw/dati/Sicilia_TINITALY_10m_v2.zip) | equidistanza 10 m (20 m a media distanza), da TINITALY 1.1 © INGV (CC BY 4.0) | 98 MB (zip; 104 MB estratto) |
| [Sicilia – dati NavTreck](https://github.com/diebar78/NavTreck/raw/dati/Sicilia_NavTreck_v1.mbtiles) | percorsi escursionistici e ciclabili con profilo, elementi del territorio (pareti, linee elettriche, guadi, muretti a secco…), quote TINITALY a 30 m; © OpenStreetMap contributors (ODbL), TINITALY © INGV (CC BY 4.0). Dalla 0.15.0 l'app lo propone da sola quando sei in Sicilia | 41 MB |

Dalla versione 0.14.0 basta toccare **Scarica** in NavTreck (menu ≡ → Condividi e aggiorna NavTreck, oppure Impostazioni): l'app scarica, verifica e installa il pacchetto, e con una connessione lenta riprende da dove si era fermata. In alternativa: scarica lo zip, estrai il file `.mbtiles` e importalo da **Impostazioni → Curve di livello → Importa**.
Le curve compaiono sulla mappa vettoriale.

Il file [`catalogo.json`](catalogo.json) elenca l'ultima versione dell'app e i pacchetti disponibili: lo legge l'app.

## Crediti

Dati cartografici © OpenStreetMap contributors (ODbL) · mappe OpenFreeMap, OpenTopoMap, IGM, Esri ·
quote e meteo Open-Meteo / Copernicus · geologia, frane, habitat © ISPRA (CC BY 4.0) · archeologia © Regione Siciliana (SITR) ·
aree protette © Ministero dell'Ambiente · curve di livello da TINITALY 1.1 © INGV (CC BY 4.0) ·
brillanza del cielo notturno (Sicilia, dati satellitari 2025) da [Light Pollution Atlas](https://djlorenz.github.io/astronomy/lp/) di David Lorenz,
usata con il permesso dell'autore: valori di un modello, non misure.
L'elenco completo è nell'app, alla pagina Informazioni.
