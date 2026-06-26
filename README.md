# n8n Workflow Templates — Automazioni AI pratiche

![License](https://img.shields.io/badge/license-MIT-blue)
![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991)

Raccolta di 6 workflow n8n pronti all'uso, con documentazione didattica generata per ogni automazione. Ogni cartella contiene il file JSON importabile in n8n e una guida Markdown con panoramica, diagramma del flusso a colori (Mermaid) e configurazione nodo per nodo.

> Stack principale: OpenAI GPT-4.1-mini / GPT-4o-mini, Google Drive/Sheets, Telegram, LinkedIn, Runway ML, ElevenLabs, Tavily.

---

## Workflow inclusi

| # | Cartella | Descrizione | Stack |
|---|----------|-------------|-------|
| 1 | [`riepilogo-automatico-documenti`](riepilogo-automatico-documenti/) | Monitora Google Drive e riassume ogni nuovo PDF con GPT-4.1-mini, salvando il risultato strutturato su Sheets | Google Drive, OpenAI, Sheets |
| 2 | [`guida-nodi-ai-n8n`](guida-nodi-ai-n8n/) | Bacheca didattica: dimostra tutti i principali nodi AI di n8n (Agent, LLM Chain, Extractor, Sentiment, RAG) | OpenAI, Supabase |
| 3 | [`valutatore-cv-hr-expert`](valutatore-cv-hr-expert/) | Form di raccolta CV: estrae dati, qualifiche, genera un riassunto e assegna un punteggio da 1 a 10 | OpenAI, Google Drive, Sheets |
| 4 | [`automazione-post-linkedin`](automazione-post-linkedin/) | Da un messaggio Telegram genera testo + immagine AI e pubblica automaticamente su LinkedIn | Telegram, OpenAI, Tavily, LinkedIn |
| 5 | [`tracciatore-spese-ai`](tracciatore-spese-ai/) | Chatbot conversazionale: l'utente descrive una transazione in linguaggio naturale, l'AI la salva su Sheets | OpenAI, Sheets |
| 6 | [`generatore-storie-ai`](generatore-storie-ai/) | Pipeline multimodale: testo → prompt anime-style → immagine → video (Runway) → audio (ElevenLabs) → Drive | OpenAI, Runway ML, ElevenLabs |

---

## Struttura del progetto

```
progetto1/
├── riepilogo-automatico-documenti/
│   ├── Document_Summarizer.json          # Workflow n8n importabile
│   └── guida.md                          # Guida didattica con diagramma
├── guida-nodi-ai-n8n/
│   ├── Panoramica_Nodi_AI.json
│   └── guida.md
├── valutatore-cv-hr-expert/
│   ├── HR_Expert.json
│   └── guida.md
├── automazione-post-linkedin/
│   ├── Linkedin_Automation.json
│   └── guida.md
├── tracciatore-spese-ai/
│   ├── Finance_Tracker.json
│   └── guida.md
├── generatore-storie-ai/
│   ├── AI_Story_Generator.json
│   ├── AI_Story_Creator.pdf
│   └── guida.md
├── index.html                            # Landing page (GitHub Pages)
├── .env.example                          # Template variabili d'ambiente
├── .gitignore
└── README.md
```

---

## Come usare i workflow

### 1. Importa il JSON in n8n

1. Apri n8n → menu in alto a destra → **Import from file**
2. Seleziona il file `.json` della cartella corrispondente
3. Configura le credenziali (vedi sezione sotto e il file `guida.md` del workflow)
4. Attiva il workflow con il toggle in alto a destra

### 2. Consulta la guida Markdown

Ogni cartella contiene un file `guida.md` con:
- Panoramica e scopo del workflow
- Diagramma del flusso a colori (Mermaid)
- Configurazione manuale nodo per nodo
- Tabella credenziali richieste
- Note tecniche e avvertenze

### 3. Configura le variabili d'ambiente

Copia `.env.example` in `.env` e compila con le tue chiavi API. Il file `.env` è già nel `.gitignore` — non committarlo mai.

```bash
cp .env.example .env
# Poi apri .env e compila le chiavi
```

---

## Credenziali richieste

| Servizio | Workflow | Come ottenerla |
|----------|----------|----------------|
| OpenAI API | Tutti | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| Google OAuth2 | 1, 3, 4, 5, 6 | Google Cloud Console → Credentials → OAuth 2.0 |
| Telegram Bot Token | 4 | [@BotFather](https://t.me/BotFather) → `/newbot` |
| Tavily Search | 4 | [tavily.com](https://tavily.com) → API Keys |
| LinkedIn OAuth2 | 4 | [developer.linkedin.com](https://developer.linkedin.com) → scope `w_member_social` |
| Supabase | 2 (opzionale) | [supabase.com](https://supabase.com) → Project Settings → API |
| Runway ML API | 6 | [runwayml.com](https://runwayml.com) → Account → API Keys |
| ElevenLabs API | 6 | [elevenlabs.io](https://elevenlabs.io) → Profile → API Key |

---

## Prerequisiti

- **n8n** v1.0+ (self-hosted o cloud). Documentazione: [docs.n8n.io](https://docs.n8n.io)
- Per visualizzare i diagrammi Mermaid nelle guide: GitHub li renderizza automaticamente, oppure usa [mermaid.live](https://mermaid.live)

---

## Problemi noti

| Workflow | Problema | Soluzione |
|----------|----------|-----------|
| `AI_Story_Generator.json` | ~~Chiave OpenAI hardcoded~~ | ✅ Risolto — usa credenziale n8n |
| `AI_Story_Generator.json` | ~~Campo `Prompt` vs `prompt` inconsistente~~ | ✅ Risolto — uniformato a minuscolo |
| `Linkedin_Automation.json` | `YOUR_LINKEDIN_PERSON_ID` placeholder | Sostituire con il proprio Person ID (vedi guida) |
| `HR_Expert.json` | Google Sheets senza credenzialId nel JSON | Ricollegare le credenziali dopo l'import |
| `Panoramica_Nodi_AI.json` | `Question and Answer Chain` non connesso | Workflow didattico — nodo standalone intenzionale |

---

## GitHub Pages

La landing page `index.html` è configurata per GitHub Pages. Per attivarla:

1. Su GitHub: **Settings → Pages → Source**: seleziona `main` branch, root `/`
2. La pagina sarà disponibile su `https://<username>.github.io/<repo>/`

---

## Autore

**Pietro Cammise** — AI/ML Engineer  
[github.com/Auticad](https://github.com/Auticad) · [auticad.github.io/cv_cammise](https://auticad.github.io/cv_cammise/)

---

## Licenza

MIT — libero di usare, modificare e distribuire con attribuzione.
