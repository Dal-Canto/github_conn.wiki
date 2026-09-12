# Gestione Repository 📂

Questa sezione copre i metodi principali per interagire con i repository GitHub: estrazione di metadati, creazione di nuove repository e lettura dei contenuti.

## 🔍 Recuperare Informazioni su un Repository
Estrae dettagli fondamentali come descrizione, stelle, fork e stato di visibilità.

```python
from github_conn import GitHubConn

conn = GitHubConn()
repo_info = conn.get_repository("nome_owner", "nome_repo")

print(f"Nome: {repo_info['name']}")
print(f"Stelle ⭐: {repo_info['stargazers_count']}")
```

## ➕ Creare un Nuovo Repository
Crea un repository pubblico o privato sotto il profilo dell'utente autenticato.

```python
new_repo = conn.create_repository(
    name="mio-nuovo-progetto",
    description="Creato automaticamente tramite github_conn",
    private=True
)
print(f"Repository creato con successo: {new_repo['html_url']}")
```

## 📄 Leggere un File dal Repository
Scarica o visualizza il contenuto di un file specifico indicando il percorso relativo all'interno del progetto.

```python
file_content = conn.get_file_contents("nome_owner", "nome_repo", "path/to/readme.md")
print(file_content)
```
