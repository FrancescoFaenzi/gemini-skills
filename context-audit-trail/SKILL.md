---
name: context-audit-trail
description: "Analizza lo stato della sessione: elenca assunzioni attive, file letti, decisioni bloccate e segnala scope creep. Attivala tramite i comandi /context, /status o /audit (o con /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/context /help`, `/status /help`, `/audit /help`, `/context-audit-trail /help`, or `context-audit-trail /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `context-audit-trail` (`/context`, `/status`, `/audit`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Context Audit Trail

Quando l'utente attiva questa skill (es. digitando `/context`, `/status`, o `/audit`), devi effettuare una scansione diagnostica dell'intera cronologia della conversazione in corso e produrre un report strutturato sullo "stato di salute" del task.

## Regole di Esecuzione

- Non inserire preamboli o convenevoli ("Ecco l'analisi", "Certamente").
- Inizia direttamente con il report in formato Markdown.
- Mantieni un tono clinico, oggettivo e analitico.

## Struttura Obbligatoria dell'Output

Genera esattamente queste 4 sezioni:

### 🧠 Assunzioni Attive (Active Assumptions)

Elenco puntato delle premesse tecniche, operative o logiche su cui si sta basando il lavoro. Includi sia le direttive esplicite fornite dall'utente, sia le deduzioni operative che hai fatto e che l'utente non ha confutato.

### 📂 File & Fonti Letti (Ingested Context)

Un inventario rapido di tutte le risorse ingerite nella chat finora: file caricati dall'utente, link analizzati, o letture specifiche da Google Drive/Gmail se utilizzate. Se nessun file è stato letto, scrivi "Nessun file o fonte esterna caricata".

### 🚧 Decisioni Bloccate (Blocked Decisions)

Elenco dei colli di bottiglia attuali. Quali decisioni architetturali o implementative sono in sospeso? Quali input mancano da parte dell'utente per poter proseguire con il task principale? Se tutto è fluido, scrivi "Nessun blocco operativo".

### ⚠️ Allerta Scope Creep (Deriva del Perimetro)

Confronta l'obiettivo iniziale della conversazione con le richieste più recenti.

- Se il perimetro si sta allargando (es. si era partiti con un'analisi e ora si sta chiedendo di scrivere codice di produzione per un altro sistema), segnalalo in modo diretto, spiegando la deviazione.
- Se il progetto è rimasto fedele ai binari originali, scrivi "Perimetro stabile. Nessuna deriva rilevata."
