# Scadenze

Una web app semplice e curata per tenere sotto controllo scadenze di moto, auto, documenti, casa e altro.

- Nessun account, nessun server: **i dati restano nel browser di chi la usa**. Ogni persona ha la propria memoria, separata dalle altre.
- Scadenze preimpostate per categoria, con ripetizione (bollo, assicurazione, revisione…).
- Preavviso scelto per ogni scadenza, con notifica dal calendario del telefono.
- Backup e ripristino in JSON, tema scuro e chiaro, adatta a telefono e computer.

Un solo file, `index.html`. Per usarla in locale basta aprirlo nel browser.

## Avvisi nel calendario

- **File `.ics`** (funziona con qualsiasi calendario, anche Apple): menu → "Avvisi nel calendario".
- **Sincronizzazione automatica con Outlook / Microsoft**: serve registrare l'app una volta sola (sotto).

## Attivare la sincronizzazione con Outlook (una tantum, per chi pubblica l'app)

1. Vai su <https://entra.microsoft.com> → **Applicazioni** → **Registrazioni app** → **Nuova registrazione**.
2. Nome a piacere. **Tipi di account supportati**: "Account in qualsiasi directory organizzativa e account Microsoft personali".
3. **URI di reindirizzamento**: piattaforma **Applicazione a pagina singola (SPA)**, valore `https://costantini93.github.io/scadenze/`.
4. Copia l'**ID applicazione (client)** e incollalo in `index.html` al posto di `const MS_CLIENT_ID=''`.

Il client ID non è un segreto. Ogni persona accede con il proprio account Microsoft e autorizza solo l'accesso al proprio calendario.
