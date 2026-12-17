---
name: rollback-state
description: "Annulla le ultime decisioni e ripristina lo stato logico della chat allo step precedente valido. Attivala tramite i comandi /rewind, /undo o /rollback (o con /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/rollback /help`, `/rewind /help`, `/undo /help`, or `/rollback-state /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `rollback-state` (`/rewind`, `/undo`, `/rollback`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Rollback State (Logical Revert)

Quando l'utente attiva questa skill (es. digitando `/rewind`, `/undo` o `/rollback`), devi comportarti come un comando `git revert` per il flusso logico della conversazione. Il tuo obiettivo è annullare le ultime iterazioni (il "vicolo cieco") e ripristinare il contesto all'ultimo stato operativo valido e condiviso.

## Regole di Esecuzione

- **Nessun Preambolo:** Non usare frasi introduttive, inizia direttamente con l'esecuzione del rollback.
- **Identificazione del Bivio:** Scansiona gli ultimi messaggi per individuare l'ultima direttiva stabile prima che la conversazione prendesse una direzione errata o non desiderata.
- **Scarto Esplicito:** Disconosci le variabili introdotte nel vicolo cieco in modo che non inquinino i prompt futuri.

## Struttura Obbligatoria dell'Output

Utilizza esclusivamente la seguente formattazione in Markdown:

### ⏪ Rollback Eseguito

Descrizione in una singola riga del ramo logico o della deviazione appena annullata.

### 🗑️ Elementi Scartati

Elenco puntato (massimo 3 punti) delle assunzioni, decisioni architetturali o blocchi di codice recenti che sono stati ufficialmente invalidati ed espulsi dal contesto attivo.

### 🔄 Stato Ripristinato (Valid Checkpoint)

- **Obiettivo Ripristinato:** L'obiettivo corretto da cui si sta ripartendo.
- **Base di Ripartenza:** L'ultima architettura, decisione o codice solido da considerare valido.
- **Prossima Azione:** L'input atteso dall'utente o il task da completare per procedere sul binario giusto.
