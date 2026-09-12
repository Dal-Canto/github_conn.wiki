# Gestione Issue e Pull Request 💬

Automazione della gestione dei bug report, delle discussioni e del tracciamento delle modifiche al codice.

## 📋 Elencare le Issue Aperte
Filtra ed elenca le issue attive all'interno di un repository specifico.

```python
from github_conn import GitHubConn

conn = GitHubConn()
issues = conn.list_issues("nome_owner", "nome_repo", state="open")

for issue in issues:
    print(f"#{issue['number']} - {issue['title']}")
```

## ✍️ Creare una Nuova Issue
Invia una nuova segnalazione automatizzata con titolo ed etichette (labels).

```python
new_issue = conn.create_issue(
    owner="nome_owner",
    repo="nome_repo",
    title="Bug rilevato nei log",
    body="Descrizione dettagliata del problema riscontrato...",
    labels=["bug", "high-priority"]
)
```

## 🔀 Monitorare le Pull Request
Controlla lo stato delle Pull Request per verificare i cambiamenti in coda per il merge.

```python
pull_requests = conn.list_pull_requests("nome_owner", "nome_repo", state="open")
for pr in pull_requests:
    print(f"PR: {pr['title']} inviata da {pr['user']['login']}")
```
