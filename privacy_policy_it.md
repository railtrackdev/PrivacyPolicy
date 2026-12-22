# Norme sulla privacy per Railtrack

Ultimo aggiornamento: 19 dicembre 2026

## 1. Introduzione
Railtrack si impegna a proteggere la tua privacy. Questa informativa sulla privacy spiega come raccogliamo, utilizziamo e condividiamo i tuoi dati quando utilizzi l'app Railtrack.

## 2. Dati raccolti
L'app Railtrack raccoglie i seguenti tipi di dati:

### a. Posizione del dispositivo
L'app utilizza i servizi di localizzazione (GPS) per identificare la stazione ferroviaria più vicina alla tua posizione attuale. Questi dati vengono elaborati localmente sul dispositivo per fornire suggerimenti pertinenti e non vengono MAI inviati o memorizzati sui nostri server. Una posizione approssimativa può essere conservata localmente nei termini indicati al punto c.

### b. Informazioni sul dispositivo e sull'utilizzo
Quando invii volontariamente una segnalazione di errore o un feedback tramite l'app, raccogliamo le seguenti informazioni per aiutarci a diagnosticare e risolvere i problemi:
- Versione di Android
- Marca e modello del dispositivo
- Versione dell'app
- Timestamp della segnalazione
- Titolo e descrizione forniti dall'utente

#### Segnalazione di errori dal pop up di errore
Quando l'app mostra un messaggio di errore, puoi scegliere di toccare "Segnala il problema". **Nulla viene inviato automaticamente:** prima dell'invio ti viene chiesta una conferma esplicita che elenca i dati che verranno trasmessi. Se confermi, la segnalazione include automaticamente:
- l'errore e i suoi dettagli tecnici (tipo di errore, messaggio, indirizzo e metodo della richiesta di rete, codice di stato e parte iniziale della risposta del server, traccia dell'errore);
- il punto dell'app in cui si è verificato e ciò che stavi facendo (ad esempio la stazione, il treno o il testo cercato, l'origine e la destinazione di un viaggio e l'orario scelto);
- versione di Android e del sistema, marca, modello e caratteristiche tecniche del dispositivo (hardware, architettura, se è un dispositivo fisico);
- versione e build dell'app, tipo di build e lingua dell'app;
- data, ora e fuso orario.

Questi dati non includono il tuo nome, il tuo indirizzo email, la tua posizione GPS o identificativi pubblicitari. Il testo cercato e i codici di stazioni e treni possono comunque essere inclusi, perché fanno parte del contesto dell'errore. Se non tocchi il pulsante o non confermi, non viene inviato nulla.

Inoltre, i servizi pubblicitari di terze parti possono raccogliere identificativi del dispositivo (come l'ID pubblicitario di Android o, su iOS, l'identificativo per gli inserzionisti, IDFA), dati sull'utilizzo relativi agli annunci mostrati e con cui interagisci e una posizione approssimativa ricavata dall'indirizzo IP, per la pubblicazione, la misurazione e la personalizzazione degli annunci. Su iOS l'IDFA è accessibile solo se consenti la richiesta "Consenti tracciamento" (App Tracking Transparency) mostrata dall'app; puoi cambiare la scelta in qualsiasi momento da Impostazioni di iOS > Privacy e sicurezza > Tracciamento. L'SDK pubblicitario e Firebase possono inoltre raccogliere report sui crash e dati tecnici di diagnostica e prestazioni, per mantenere stabili e funzionanti i servizi.

### c. Dati memorizzati localmente
L'app memorizza esclusivamente sul tuo dispositivo i seguenti dati per consentirne il funzionamento e migliorare l'esperienza d'uso:
- Stazioni e treni contrassegnati come preferiti
- Cronologia delle ricerche recenti
- Impostazioni del tema (Chiaro, Scuro o di Sistema)
- Stato del completamento dell'onboarding
- Versione dell'ultimo changelog visualizzato
- Preferenze di notifica e aggiornamento automatico
- Registro del tracciamento in tempo reale: data e tipo generico (senza orario e senza informazioni sul treno, sulla posizione o sul dispositivo) delle volte in cui il telefono ha rallentato o interrotto gli aggiornamenti in background
- Dati d'utilizzo delle stazioni e dei treni consultati: elemento consultato, data e ora e, qualora l'autorizzazione alla localizzazione sia già stata concessa, una posizione approssimativa. Tali dati sono conservati in forma cifrata e possono essere inclusi nel backup del dispositivo gestito dall'utente presso il proprio fornitore (Google o Apple), sempre in forma cifrata
- Statistiche dei viaggi: i viaggi seguiti con il tracciamento in tempo reale (treno, categoria e operatore, stazioni di salita, discesa e intermedie, orari programmati, ritardi, binario di arrivo, numero di avvisi ricevuti, se il viaggio è stato avviato da un'automazione), i giorni e le fasce orarie di utilizzo dell'app, le stazioni, i treni e le tratte consultati con il numero di giorni in cui sono stati consultati, il numero di ricerche, di preferiti aggiunti e di viaggi salvati, i widget utilizzati e i giorni di sciopero nazionale del trasporto ferroviario. Servono esclusivamente a calcolare statistiche personali sui tuoi viaggi e sull'uso dell'app, sono conservati in forma cifrata solo per l'anno in corso e per quello precedente e possono essere inclusi nel backup del dispositivo, sempre in forma cifrata. Puoi disattivarne la raccolta in Impostazioni > Statistiche dei viaggi e cancellarli in qualsiasi momento con "Elimina dati d'utilizzo"

Questi dati risiedono unicamente nella memoria locale del tuo smartphone e non vengono mai sincronizzati con servizi cloud esterni gestiti da noi.

### d. Tracciamento in tempo reale su iOS (Live Activity)
Quando avvii il tracciamento di un treno su iPhone (Live Activity / Dynamic Island), il dispositivo apre una sessione temporanea sul nostro server di tracciamento (su Cloudflare Workers / Durable Objects) trasmettendo:
- i dettagli del viaggio seguito (numero del treno, stazioni di origine/partenza/arrivo, ritardo iniziale, lingua e preferenze di aggiornamento e notifica);
- il **push token** temporaneo della Live Activity generato da Apple per recapitare gli aggiornamenti;
- l'**indirizzo IP** del dispositivo, letto automaticamente dalla richiesta al server.

Questi dati vengono utilizzati esclusivamente per interrogare periodicamente lo stato del treno e inviare gli aggiornamenti della Live Activity tramite **Apple Push Notification service (APNs)**. Per consentire alle API pubbliche di ViaggiaTreno/Trenitalia di rispondere correttamente come se la richiesta provenisse dal telefono, l'indirizzo IP viene inoltrato temporaneamente (via `X-Forwarded-For` / `CF-Connecting-IP`) attraverso il nostro proxy web durante la sessione di tracciamento e non viene utilizzato per profilazione né analisi. Tutti i dati della sessione (viaggio, push token e indirizzo IP) vengono eliminati automaticamente e definitivamente al termine del viaggio, all'interruzione manuale del tracciamento o comunque entro un massimo di 12 ore.

Se la raccolta delle statistiche dei viaggi è attiva, all'avvio della sessione il dispositivo trasmette anche il proprio token per le notifiche ordinarie generato da Apple; al termine del viaggio il server invia al dispositivo, tramite una notifica silenziosa APNs, l'esito del viaggio (treno, stazioni percorse, orari programmati, ritardi, binario di arrivo) e subito dopo elimina tutti i dati della sessione, token compreso. L'esito viene poi conservato solo sul dispositivo, come indicato al punto c.

Se attivi le **automazioni programmate su iOS** (avvio automatico della Live Activity tramite *push-to-start*), il server conserva inoltre le regole dell'automazione, le preferenze di tracciamento, il push-to-start token e l'indirizzo IP del dispositivo per poter interrogare ViaggiaTreno all'orario previsto e avviare la sessione di tracciamento. L'indirizzo IP associato alle automazioni viene eliminato automaticamente dopo **7 giorni** senza aggiornamenti dall'app, mentre le regole e il token vengono eliminati quando disattivi tutte le automazioni, quando le elimini dall'app o dopo 30 giorni senza aggiornamenti dall'app.

Le automazioni su iOS sono riservate agli abbonati **RailTrack+**. Per verificarlo, quando invii le automazioni l'app trasmette al server la ricevuta dell'abbonamento firmata da Apple (contiene l'identificativo della transazione, il prodotto e le date di acquisto e scadenza) oppure, per gli abbonamenti attivati direttamente da noi, l'identificativo di installazione Firebase. Il server verifica la ricevuta con Apple (App Store Server API) o l'attivazione su Firebase e conserva solo il tipo di abbonamento, la data di scadenza e l'identificativo della transazione o dell'installazione, che vengono eliminati insieme agli altri dati delle automazioni.

## 3. Modalità di trattamento e finalità
I dati vengono trattati esclusivamente per:
- Fornire le funzionalità principali dell'app (es. ricerca stazioni vicine).
- Migliorare la stabilità dell'app e correggere eventuali bug tramite le segnalazioni inviate.
- Verificare, esclusivamente in locale sul dispositivo, il corretto funzionamento del tracciamento in tempo reale.
- Personalizzare, esclusivamente in locale sul dispositivo, la presentazione dei contenuti dell'app sulla base delle abitudini d'uso.
- Calcolare, esclusivamente in locale sul dispositivo, statistiche personali sui tuoi viaggi e sull'uso dell'app.
- Mostrare annunci pubblicitari pertinenti tramite i servizi di terze parti.

Utilizziamo metodi moderni di crittografia (HTTPS) per la trasmissione di qualsiasi dato verso i nostri servizi cloud.

## 4. Servizi di terze parti
Railtrack utilizza i seguenti servizi di terze parti per il suo funzionamento:

- **Google Firebase (Cloud Firestore, Remote Config & Installations):** Utilizzato per la ricezione delle segnalazioni di errore, per la configurazione dinamica dell'app e per verificare gli abbonamenti RailTrack+ attivati direttamente da noi: all'avvio l'app legge, tramite l'identificativo di installazione Firebase, solo l'eventuale attivazione della propria installazione.
- **Google AdMob:** Utilizzato per mostrare annunci pubblicitari. AdMob può raccogliere dati sull'utilizzo e identificativi del dispositivo per la personalizzazione degli annunci. Consulta le [Norme sulla privacy di Google](https://policies.google.com/privacy) per ulteriori dettagli.
- **Cloudflare (Workers & Durable Objects):** Utilizzato per il proxy web e per il server temporaneo di tracciamento delle Live Activity su iOS. Il proxy inoltra le richieste solo ai servizi ferroviari e sugli scioperi elencati sotto ed è usato dal server di tracciamento su iOS e dalla versione web dell'app; l'indirizzo IP del dispositivo viene inoltrato a tali servizi solo per la singola richiesta e non viene conservato. Consulta l'[Informativa sulla privacy di Cloudflare](https://www.cloudflare.com/privacypolicy/) per ulteriori dettagli.
- **Apple Push Notification service (APNs):** Utilizzato su iOS per recapitare gli aggiornamenti in tempo reale alla Live Activity tramite il push token temporaneo.
- **Apple App Store Server API:** Utilizzata su iOS per verificare lo stato dell'abbonamento RailTrack+ necessario per le automazioni.
- **Servizi sugli scioperi (Ministero delle Infrastrutture e dei Trasporti e Commissione di Garanzia Sciopero, CGSSE):** L'app consulta i calendari pubblici degli scioperi dei trasporti; non viene inviato alcun dato dell'utente oltre alla normale richiesta di rete.
- **API ViaggiaTreno/Trenitalia (incluso LeFrecce) e Trenord:** L'app (e, su iOS durante una Live Activity, il server di tracciamento) interroga API pubbliche per fornire informazioni in tempo reale sui treni. Non vengono inviati account o dati identificativi dell'utente; su iOS il server di tracciamento inoltra temporaneamente l'indirizzo IP del dispositivo durante la sessione attiva al solo scopo tecnico di ottenere i dati del treno.

## 5. Condivisione dei dati
Non vendiamo i tuoi dati personali a terze parti. I dati sono condivisi con i fornitori di servizi sopra menzionati solo nella misura necessaria per il funzionamento dell'app e dei servizi pubblicitari. I dati possono essere condivisi se richiesto dalla legge o per proteggere i nostri diritti legali.

## 6. Conservazione ed eliminazione dei dati
- **Dati locali:** Le preferenze e i dati memorizzati localmente possono essere eliminati in qualsiasi momento cancellando i dati dell'app dalle impostazioni di Android o disinstallando l'app.
- **Dati d'utilizzo:** Sono conservati per un periodo massimo di 180 giorni e possono essere eliminati in qualsiasi momento dalle impostazioni dell'app.
- **Segnalazioni:** Le segnalazioni, manuali o generate dal pulsante "Segnala il problema" del pop up di errore, inviate tramite Firestore sono conservate per il tempo necessario alla risoluzione del problema segnalato. Puoi richiedere l'eliminazione di eventuali dati inviati contattandoci all'indirizzo fornito di seguito.
- **Sessioni di tracciamento iOS (Live Activity):** I dati della sessione sul server (dettagli del viaggio, push token e indirizzo IP) vengono cancellati automaticamente e definitivamente quando il treno arriva a destinazione, quando interrompi il tracciamento o al più tardi dopo 12 ore.
- **Automazioni iOS:** L'indirizzo IP associato alle automazioni viene eliminato automaticamente dopo **7 giorni** senza aggiornamenti dall'app; le regole delle automazioni, il push-to-start token e i dati di verifica dell'abbonamento vengono eliminati dal server quando disattivi tutte le automazioni, quando richiedi la rimozione dall'app o automaticamente dopo 30 giorni di inattività dall'app.

## 7. Diritti dell'utente
In conformità con il GDPR e altre leggi vigenti sulla protezione dei dati, hai il diritto di accedere, rettificare o richiedere l'eliminazione dei tuoi dati. Poiché l'app non richiede la creazione di un account, la maggior parte dei dati è gestibile direttamente tramite il dispositivo.

## 8. Contatti
Per domande o richieste relative alla tua privacy, puoi contattarci all'indirizzo:
railtrack.dev@gmail.com

---
*Nota: Questa informativa è soggetta a modifiche. Ti consigliamo di consultarla regolarmente.*
