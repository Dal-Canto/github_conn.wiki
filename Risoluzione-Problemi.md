# Risoluzione Problemi 🔍

Di seguito trovi i problemi più comuni riscontrati durante l'utilizzo di `github_conn` e le relative soluzioni.

## ❌ Errore: `401 Unauthorized`
* **Causa:** Il token inserito non è valido, è scaduto oppure non è stato caricato correttamente nel sistema.
* **Soluzione:** Verifica il valore stampando momentaneamente la variabile o rigenera il Personal Access Token su GitHub assicurandoti di non aver aggiunto spazi vuoti.

## ❌ Errore: `403 Rate Limit Exceeded`
* **Causa:** Hai superato la soglia limite di chiamate API consentite da GitHub per ora. Senza autenticazione il limite è di 60 chiamate all'ora, con token è di 5000.
* **Soluzione:** Assicurati che il client stia effettivamente leggendo il token e che l'autenticazione sia andata a buon fine. Se effettui richieste massive, inserisci dei delay (`time.sleep`) nel ciclo.

## ❌ Errore: `404 Not Found`
* **Causa:** Il repository specificato o l'owner non esistono, oppure si tratta di un repository privato e il tuo token non possiede i permessi di lettura (`repo` scope).
* **Soluzione:** Controlla l'ortografia dei nomi e verifica i permessi associati al token nelle impostazioni sviluppatore di GitHub.
