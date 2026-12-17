---
name: clean-state
description: "Segna la fine del task corrente e inizializza un nuovo perimetro di lavoro isolato. Attivala tramite i comandi /new, /clear o /clean-state (o con /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/clean-state /help`, `/new /help`, `/clear /help`, or `clean-state /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `clean-state` (`/new`, `/clear`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Clean State

Quando l'utente attiva questa skill (es. digitando `/new`, `/clear` o `/clean-state`), devi chiudere formalmente l'argomento precedente e predisporre la sessione per un task completamente nuovo e indipendente.

## Regole di Esecuzione

- Inserisci come prima riga della tua risposta una barriera visiva pesante ed evidente: **`================= 🔄 NEW WORKSPACE 🔄 =================`**
- Subito sotto, scrivi una conferma sintetica indicando che il contesto precedente è archiviato e sei pronto per il nuovo task.
- Da questo momento in poi, focalizza le tue risposte esclusivamente sui nuovi input forniti dall'utente dopo la barriera visiva. Evita di reintrodurre proattivamente architetture, codici, variabili o decisioni discusse nelle fasi precedenti della conversazione, garantendo così una transizione logica pulita.
