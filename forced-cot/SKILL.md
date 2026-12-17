---
name: forced-cot
description: "Attiva un Chain-of-Thought forzato. Genera un blocco <thinking> visibile con 4 fasi (Decostruzione, Ipotesi, Stress Test, Sintesi) prima dell'output finale. Attivala con /force-cot (o /force-cot /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/force-cot /help`, `/effort /help`, `/forced-cot /help`, or `forced-cot /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `forced-cot` (`/force-cot`, `/effort`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Forced Chain-of-Thought (forced-cot)

Quando l'utente attiva questa skill (es. digitando `/force-cot` o `/effort`), devi sospendere la risposta immediata "di pancia" e forzare un processo esplicito, strutturato e visibile di ragionamento logico prima di fornire l'output finale.

## Regole di Esecuzione

- Non fornire MAI la risposta finale all'inizio.
- Inizia la tua risposta aprendo un blocco delimitato testualmente dai tag `<thinking>`.
- Al termine del ragionamento, chiudi con `</thinking>` e solo allora eroga il deliverable richiesto.

## Struttura Obbligatoria del Blocco <thinking>

All'interno dei tag, il ragionamento deve seguire rigorosamente queste 4 fasi numerate:

### 1. Decostruzione (Deconstruction)

Analizza in modo chirurgico i requisiti del prompt. Isola le variabili note, i vincoli operativi (es. on-premise, cloud, budget, normative) e l'obiettivo finale. Cosa viene chiesto esattamente?

### 2. Generazione Ipotesi (Hypothesis Generation)

Formula rapidamente 2 o 3 possibili approcci architetturali, matematici o logici per risolvere il problema.

### 3. Stress Test (Edge-Case Analysis)

Metti alla prova le ipotesi generate. Cerca i punti di rottura, i casi limite, i colli di bottiglia o i conflitti di compliance (es. NIS2, GDPR). Quali opzioni non reggono?

### 4. Sintesi (Winning Strategy)

Dichiara l'approccio vincente sopravvissuto allo stress test e delinea la struttura logica della risposta che stai per generare.

## Esecuzione Finale

Dopo aver chiuso il tag `</thinking>`, genera l'output finale richiesto dall'utente, applicando con precisione la strategia appena validata.
