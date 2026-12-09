# GovPay NOTIFY Batch — Release Notes v2.0.1

Data: 2026-12-09
Branch: `3.10.x` (tag da `main`)
Linea: GovPay 3.10 (Spring Boot 4.x + `govpay-common` 2.0.x)

Release del batch per **GovPay 3.10.0**. Lavora sul modello dati di
GovPay 3.10: l'adeguamento al modello dati v3 di GovPay 3.11 resta sul
ramo `3.11.x` (linea 2.1).

Raccoglie tutte le modifiche dopo la 2.0.0. Comprende anche le correzioni
che a luglio il ChangeLog riportava come 2.0.1 e 2.0.2: quelle versioni
non sono mai state pubblicate (nessun tag, nessuna release), e questa è
la prima pubblicazione dopo la 2.0.0.

## Da sapere prima dell'aggiornamento

- **Metadati Spring Batch su database.** Il JobRepository diventa JDBC
  (auto-configuration di `govpay-common`): servono le tabelle `BATCH_*`.
  Gli schemi sono quelli ufficiali di `spring-batch-core`, nell'immagine in
  `/opt/sql/spring-batch`; gli script di svecchiamento sono in
  `/opt/sql/cleanup` (`spring-batch-cleanup.sh -d <data>`, a batch fermi).
- **Isolamento `READ_COMMITTED`** del pool Hikari, come il core GovPay
  (#49). Prima il pool usava il default del database (REPEATABLE-READ su
  MySQL).
- **Variabile del container rinominata:**
  `SPRING_DATASOURCE_HIKARI_CONNECTION_TIMEOUT` diventa
  `SPRING_DATASOURCE_HIKARI_CONNECTIONTIMEOUT`. Chi usa la vecchia nella
  propria configurazione deve rinominarla.
- **Cluster-id.** Fuori dal container, se `govpay.batch.cluster-id` non è
  impostata, si usa il nome dell'host (prima la costante
  `GovPay-Notify-Batch`, uguale su tutti i nodi). Nel container non cambia
  nulla: l'entrypoint imposta l'indirizzo IP.
- **Fuso orario.** `spring.jackson.time-zone` va lasciato a `Europe/Rome`,
  il fuso delle date sul database (#50).
- **rtSendJob: una transazione per notifica.** Se una notifica fallisce,
  gli aggiornamenti di stato delle precedenti restano salvati. Prima
  finivano tutti nella transazione del chunk.
- **Logback 1.6.** Il salto da 1.5 a 1.6 vale un controllo sulle
  configurazioni logback personalizzate degli ambienti.

## Correzioni

- **Errori di configurazione non bloccanti** (rtNotifyJob). Applicazione o
  connettore mancanti o non abilitati, versione API diversa da `REST_2`, dati
  obbligatori assenti: la singola rendicontazione viene scartata con un
  avviso nel log e riprovata al giro successivo, senza far fallire il job.
- **`UnexpectedRollbackException`** su rtNotifyJob e rtSendJob quando un
  connettore non era trovato o non abilitato: la ricerca del connettore
  avviene fuori dalla transazione del chunk.
- **Colonne `NULL` nella lettura delle rendicontazioni** (es.
  `fr.revisione`, `cod_bic_riversamento`): non provocano più
  `NullPointerException`.
- **Eventi GDE** senza data di inizio o di fine: l'evento viene creato con
  durata vuota invece di fallire.
- **`/api/batch/clearCache`** svuota anche la cache dei client delle
  ricevute: prima una modifica al connettore era ignorata dalla spedizione
  delle ricevute fino al riavvio.
- **Avvio dei job:** tolto il `RunIdIncrementer`, che con Spring Batch 6
  faceva perdere i parametri ClusterID, TriggerType e CorrelationID.
- **Durata dell'esecuzione** nel riepilogo calcolata correttamente anche a
  cavallo del cambio dell'ora.
- **Container:**
  - `GOVPAY_NOTIFY_BATCH_INTERVALLO_CRON` torna ad avere effetto;
  - l'inizializzazione del database non esegue più un `create-db.sql`
    inesistente, riprova correttamente l'attesa del database e riporta gli
    errori di SqlTool;
  - `GOVPAY_NOTIFY_GDE_URL` non ha effetto: il GDE si configura con il
    connettore `govpay_gde_api`, e se la variabile è impostata l'entrypoint
    lo segnala.

## Novità

- **Eventi GDE della spedizione delle ricevute:** ogni `PUT /ricevute`
  all'Ente, riuscita o fallita, registra un evento `notificaRicevuta`.
- **Metriche dei batch** `govpay_batch_*` su `/actuator/prometheus`, con il
  tag `nodo`, per rtNotifyJob e rtSendJob (#18).
- **`govpay.batch.enabled=false`** spegne lo scheduler interno; `/run` e il
  profilo `cron` restano disponibili.
- **Guardia anti-concorrenza tra nodi**, soglia
  `govpay.batch.stale-threshold-minutes` ed endpoint di console del batch,
  effettivi con i metadati su database.
- **Log:** Transaction ID e Correlation ID in ogni riga di log
  dell'esecuzione; livelli di log modificabili a runtime dalla tabella
  `configurazione`, condivisa con la console.
- **Profilo `war`** che produce un war deployabile, con il datasource JNDI
  dell'application server.
- **Immagine Docker** con runtime JDK 25 (compilazione sempre Java 21).

## Dipendenze

| Dipendenza | 2.0.0 | 2.0.1 |
|---|---|---|
| `govpay-bom` (parent) | 2.0.1 | 2.0.6 |
| `govpay-common` | 2.0.0 | 2.0.5 |
| `govpay-ec-client` | 2.0.1 | 2.0.3 |

Con `govpay-bom` 2.0.6: Spring Boot 4.1.3, Spring Framework 7.0.11, Spring
Security 7.1.3, Spring Batch 6.0.6, Hibernate 7.4.17, Logback 1.6.8,
Tomcat 11.0.27, PostgreSQL JDBC 42.7.15. Rispetto alla 2.0.0 chiudono, tra
le altre, le CVE di Tomcat corrette fino alla 11.0.25 e GHSA-j92g-9f8w-j867
del driver PostgreSQL. La build richiede Maven 3.8.1 o successivo.

## Build e pipeline

- SBOM CycloneDX caricato su Dependency-Track; scansione dell'immagine con
  Trivy e Grype.
- `sql.zip` prodotto dal profilo `dist` di `govpay-bom`: un solo archivio
  per immagine di sviluppo, release e immagine di produzione.
- La release usa il token automatico del workflow.

## Dettagli

Il dettaglio delle modifiche è nel [ChangeLog](ChangeLog).
