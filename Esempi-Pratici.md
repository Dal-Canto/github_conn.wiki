# Esempi Pratici 📈

In questa pagina raccogliamo script completi pronti all'uso per compiti comuni di automazione.

## 🤖 Script 1: Generatore Automatico di Report Giornaliero
Questo script estrae tutte le issue aperte nelle ultime 24 ore e stampa un riepilogo testuale.

```python
from github_conn import GitHubConn
from datetime import datetime, timedelta

conn = GitHubConn()
owner = "mio_username"
repo = "mio_progetto"

# Estrae le issue
all_issues = conn.list_issues(owner, repo, state="all")
ieri = datetime.now() - timedelta(days=1)

print(f"--- REPORT ISSUE PER {repo} ---")
for issue in all_issues:
    data_creazione = datetime.strptime(issue['created_at'], "%Y-%m-%dT%H:%M:%SZ")
    if data_creazione > ieri:
        print(f"[{issue['state'].upper()}] #{issue['number']}: {issue['title']}")
```

## 🧹 Script 2: Pulizia Etichette Obsolete
Rinomina o standardizza in blocco i tag all'interno dei tuoi progetti.

```python
# Aggiungi qui gli snippet avanzati man mano che sviluppi nuove feature!
```
