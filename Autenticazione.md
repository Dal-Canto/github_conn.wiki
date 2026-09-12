# Autenticazione 🔒

`github_conn` supporta diverse modalità di inizializzazione per garantire la massima sicurezza e flessibilità, sia in ambiente locale che in produzione (es. Docker o CI/CD).

## 1. Tramite Variabili d'Ambiente (Consigliato)
Il modo più sicuro per evitare di scrivere il token in chiaro nel codice sorgente è caricarlo nelle variabili d'ambiente del sistema.

Esporta la variabile nel tuo terminale:
```bash
export GITHUB_TOKEN="il_tuo_token_segreto"
```

Inizializzazione nel codice Python (rileva automaticamente la variabile):
```python
from github_conn import GitHubConn

# Inizializzazione automatica senza passare parametri
conn = GitHubConn()
```

## 2. Inizializzazione Diretta (Codice Esplicito)
Utile per test rapidi o script isolati, passando direttamente la stringa del token.

```python
from github_conn import GitHubConn

conn = GitHubConn(token="ghp_IlTuoTokenPersonale")
```

> ⚠️ **Attenzione alla Sicurezza:** Non caricare mai su repository pubblici (es. su GitHub stesso) file di codice che contengono token in chiaro.
