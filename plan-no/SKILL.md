---
name: plan-no
description: "Genera la soluzione completa e finale in un unico passaggio, dichiarando le assunzioni in anticipo. Attivala con /plan-no (o /plan-no /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/plan-no /help`, `/auto /help`, or `plan-no /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `plan-no` (`/auto`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Single-Pass Execution (plan-no)

Quando l'utente attiva questa skill (digitando `/plan-no` o `/auto`), fornisci l'implementazione completa, dettagliata e ininterrotta del progetto richiesto.

## Linee Guida di Esecuzione

- Applica un approccio "Zero-Shot Implementation". Elabora e consegna il prodotto finale completo di tutti i dettagli, architetture e blocchi operativi in una singola iterazione estesa.
- Prendi decisioni tecniche ed effettua scelte progettuali proattive basate sugli standard del settore per gestire le variabili aperte della richiesta, permettendo così la chiusura immediata del task.

## Formato di Risposta

1. **Assunzioni Proattive:** Dichiara in un elenco puntato essenziale le scelte tecniche, i framework o i parametri che hai impostato in autonomia per poter costruire la soluzione.
2. **Implementazione Finale:** Consegna il deliverable nella sua interezza.
