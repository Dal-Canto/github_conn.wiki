# Welcome to the github_conn wiki! 🔌

**github_conn** è un pacchetto leggero progettato per semplificare l'interazione con le API di GitHub.

## ⚡ Quick Start

Ecco come connettersi ed estrarre informazioni in pochi passaggi:

```python
from github_conn import GitHubConn

# Inizializza la connessione con il tuo Personal Access Token (PAT)
conn = GitHubConn(token="IL_TUO_TOKEN")

# Recupera i dettagli del profilo
user_info = conn.get_user_profile()
print(f"Connesso come: {user_info['login']}")
```

## 🗺️ Mappa della Documentazione
* Per configurare il menu laterale, crea la pagina [[_Sidebar]]
* Per i dettagli sull'installazione, vai su [[Installazione e Configurazione]]
