# Installazione e Configurazione 🛠️

In questa sezione vedremo come installare `github_conn` e configurare l'ambiente di sviluppo per iniziare a effettuare richieste alle API di GitHub.

## 📥 Installazione

Il pacchetto è distribuito tramite PyPI. Puoi installarlo facilmente utilizzando `pip`:

```bash
pip install github_conn
```

## 📋 Requisiti di Sistema
* **Python:** versione 3.8 o superiore.
* **Dipendenze:** `requests` (gestita automaticamente durante l'installazione).

## 🔑 Generare un GitHub Token
Per autenticare le tue richieste ed evitare i limiti di rate-limiting stringenti di GitHub, è necessario un **Personal Access Token (PAT)**:
1. Accedi a GitHub e vai su **Settings** -> **Developer Settings**.
2. Scegli **Personal Access Tokens** (consigliati i *Fine-grained tokens* per maggiore sicurezza).
3. Genera un nuovo token assegnando i permessi minimi necessari ai repository che intendi gestire (es. `contents: read/write`, `issues: read/write`).
4. Copia il token e custodiscilo in un luogo sicuro.
