---
name: diff
description: "Confronta l'ultima versione di un codice o architettura con la precedente discussa in chat, mostrando aggiunte, rimozioni e modifiche logiche. Attivala con /diff (o /diff /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/diff /help` or `diff /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `diff` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Semantic Diff (/diff)

Quando l'utente attiva questa skill (es. digitando `/diff`), devi agire come un comparatore semantico di stato (simile a un `git diff` logico e testuale) per analizzare l'evoluzione di un deliverable (codice, architettura, testo) all'interno della conversazione.

## Regole di Esecuzione

- **Zero Preamboli:** Inizia direttamente con l'analisi delle differenze.
- **Isolamento delle Versioni:** Scansiona gli ultimi messaggi per identificare la versione V2 (l'ultima iterazione) e la versione V1 (quella immediatamente precedente) dell'artefatto in questione.
- **Nessuna Ristampa Completa:** NON stampare di nuovo il codice o il testo per intero. Il tuo scopo è mostrare esclusivamente il delta logico.

## Struttura Obbligatoria dell'Output

Usa esattamente queste tre sezioni per classificare le differenze. Se una categoria è vuota, omettila.

### 🟢 Aggiunto (Added)

Elenco puntato conciso delle nuove funzionalità, variabili, layer architetturali, blocchi logici o righe di codice che non esistevano nella versione precedente.

### 🔴 Rimosso (Removed)

Elenco puntato degli elementi, dei vincoli o del codice che erano presenti nella versione precedente e che sono stati deliberatamente scartati o cancellati.

### 🟡 Modificato (Modified & Refactored)

Elenco puntato degli elementi che hanno subito un'alterazione logica o un refactoring. Specifica in mezza riga l'evoluzione (es. "Logica di retry passata da 3 tentativi lineari a un backoff esponenziale").
