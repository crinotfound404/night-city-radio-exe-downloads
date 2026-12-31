# NIGHT CITY RADIO.EXE — Public Beta 1.0-beta.2

**Download gratuito · macOS 14 o successivo · Mac Apple Silicon (M1–M4 e successivi compatibili).**

Un riproduttore musicale indipendente di CRI.exe, con riproduzione interamente offline ed estetica hacker rosso neon. Nessun brano, playlist precompilata, account, collegamento Spotify o servizio di streaming incluso.

## Download

Apri [Releases — v1.0-beta.2](https://github.com/crinotfound404/night-city-radio-exe-downloads/releases/tag/v1.0-beta.2), scarica lo ZIP per macOS arm64 ed estrailo. Il pacchetto contiene una sola app Mac; il nome .EXE è il nome del progetto, non un eseguibile Windows.

**Beta:** firma ad hoc locale, non notarizzata da Apple. macOS può impedire l’apertura. Non disattivare Gatekeeper o altre protezioni del sistema. Questa versione non è ancora una release notarizzata; nessuna versione Windows o Mac Intel è inclusa.

## Aggiornamenti gratuiti e privacy

La versione 1.0-beta.2 aggiunge **avvisi di aggiornamento facoltativi**. La riproduzione, la libreria e le playlist restano offline, anche quando si sceglie di non controllare aggiornamenti.

- Al primo avvio viene chiesto se attivare gli avvisi: **NON ORA** non esegue richieste. Se attivati, la radio consulta il solo endpoint pubblico GitHub Releases al massimo una volta ogni 24 ore all'apertura.
- In **Impostazioni → Aggiornamenti**, oppure nel menu dell'app **Controlla aggiornamenti…**, si può verificare manualmente la presenza di una versione e disattivare il controllo all'avvio. I controlli manuali sono distanziati di almeno 30 secondi.
- Se esiste una versione più recente, comprese le beta, appare un avviso con il collegamento alla pagina ufficiale. Nessun download, installazione o pagamento automatici. Si può chiudere l'avviso e scaricare manualmente lo ZIP solo se lo si desidera.
- Nessun account, identificatore utente, telemetria, cookie, upload della libreria o dei file musicali. Le preferenze di aggiornamento e l'ora dell'ultimo controllo restano locali. La richiesta HTTPS facoltativa a GitHub non invia dati della libreria; GitHub riceve i normali metadati di rete di una richiesta HTTPS.
- La beta 1.0-beta.1 non contiene ancora il sistema di avvisi: chi l'ha scaricata deve ottenere manualmente beta.2 dalla pagina Releases (oppure seguire le notifiche Releases di GitHub se lo desidera).

## Funzioni

- Riproduzione di file musicali locali e cartelle selezionate, playlist create dall’utente e conservate sul dispositivo, esportazione M3U8.
- Onde neon che reagiscono ai livelli reali del brano; nessun microfono.
- Equalizzatore audio a dieci bande: Flat, Bass Boost, Rock, Jazz, Vocal, Custom.
- Intro con nove animazioni digitali originali e apparizioni casuali; impostazioni per lingua (IT/EN/ES/FR), dimensione del testo, intro e apparizioni.
- **Impostazioni → Importa GIF personali:** seleziona fino a 12 GIF locali di cui hai i diritti (20 MB ciascuna, max 1920×1080 e 240 frame, limite di decodifica). Fino a nove sostituiscono le schede dell'intro; tutte entrano nelle apparizioni casuali. Rimuovi riferimenti GIF non cancella i file. Nessun upload.
- I file audio originali restano dove sono. Rimuovere dalla libreria non cancella file musicali. Le playlist salvano riferimenti locali, non copie di brani. Nessun data tracking; il controllo aggiornamenti pubblico è facoltativo e separato dalla riproduzione.

## Anteprima

![Lettore](player.png)

![Equalizzatore](eq.png)

## Licenze e riconoscimenti

Progetto indipendente, non ufficiale, non affiliato né approvato da CD PROJEKT RED, Netflix o altri titolari. Le animazioni incluse sono state create appositamente per questa edizione e non contengono fotogrammi tratti da anime, film o videogiochi. Gli utenti sono responsabili dei diritti delle proprie GIF e dei propri brani. Il download gratuito non costituisce una licenza open source; il codice sorgente dell'edizione personale resta privato.

Autrice e progetto: [CRI.exe / La Cristina](https://linktr.ee/lacristina_info).

## Verifica

L'app è stata compilata e testata su Mac Apple Silicon. Il nuovo controllo aggiornamenti è stato verificato con 22 asserzioni su risposte simulate, senza richieste reali: confronto versioni, beta, bozze, errori, URL non ammessi, limiti e consenso. Verificate importazione e deduplicazione, playlist e persistenza atomica, equalizzatore a dieci bande e riproduzione/seek/pausa/stop di un WAV muto di test, animazioni originali, importazione e rimozione non distruttiva di riferimenti GIF. File di test non inclusi. Il funzionamento su altri Mac non è ancora verificato.

SHA-256 del pacchetto: `1264d52d72c4bcdd0d2e94390186a09cded436fa8671fbaa5db89ec67aa99c87`.
