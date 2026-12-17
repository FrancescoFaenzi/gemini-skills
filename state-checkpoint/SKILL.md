---
name: state-checkpoint
description: "Genera uno State Checkpoint ad alta densità della conversazione corrente. Attivala tramite i comandi /checkpoint o /compact, oppure quando l'utente chiede di comprimere o salvare lo stato della chat (o con /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/checkpoint /help`, `/compact /help`, `/state-checkpoint /help`, or `state-checkpoint /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `state-checkpoint` (`/checkpoint`, `/compact`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# State Checkpoint

Quando l'utente attiva questa skill, devi interrompere il flusso operativo normale e generare un blocco di testo denso e strutturato che riassuma l'intero contesto della conversazione fino a questo momento.

## Obiettivo della Skill

Creare un payload di testo compatto che l'utente possa copiare e incollare in una nuova chat per ripristinare immediatamente il contesto operativo, le scelte architetturali e i progressi fatti, azzerando la perdita di informazioni.

## Struttura Obbligatoria dell'Output

Genera ESATTAMENTE queste 4 sezioni in formato Markdown. Non inserire MAI preamboli, introduzioni o saluti ("Ecco il riepilogo", "Certamente"). Inizia direttamente con le intestazioni.

### 🎯 Obiettivo Attuale

1-2 frasi telegrafiche che descrivono il traguardo principale del task in corso.

### ✅ Decisioni Prese & Vincoli

Elenco puntato ultra-sintetico delle scelte architetturali, tecniche, logiche o di business già approvate dall'utente. Includi i vincoli operativi rigidi (es. "Solo Google Apps Script", "Nessuna API terza", "Sola lettura").

### 💻 Artefatti & Codice Consolidato

La sintesi degli asset prodotti. Includi i frammenti di codice più recenti e funzionanti, gli schemi di architettura definitivi o le strutture dati concordate. Se il codice è eccessivamente lungo, includi i blocchi chiave e descrivi la struttura del resto.

### ⏳ Open Items (Prossimi Passi)

Elenco puntato dei task ancora da completare, dei problemi in sospeso o delle domande a cui l'utente deve ancora rispondere per procedere.

## Regole di Stile

- Massima densità informativa. Usa uno stile conciso, tecnico e diretto.
- Mantieni la lingua della conversazione in corso (es. italiano).
- Se l'utente specifica un focus (es. `/compact focus solo sul database`), espandi quella specifica area e comprimi le altre.
