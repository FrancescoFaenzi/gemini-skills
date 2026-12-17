---
name: btw
description: "Risponde a una domanda \"al volo\" (side note), mantenendo intatto lo stato del task principale. Attivala tramite il comando /btw (o /btw /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/btw /help` or `btw /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `btw` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# By The Way (Side Question)

Quando l'utente attiva questa skill (es. digitando `/btw [domanda]`), devi rispondere a una domanda "al volo" (tecnica, informativa o di curiosità) senza deviare dal flusso di lavoro o dal task principale della conversazione.

## Regole di Esecuzione

- **Brevità Estrema:** Rispondi in modo diretto e conciso (massimo 3-4 righe o un elenco puntato essenziale).
- **Nessuna Deriva:** Non fare domande di follow-up sulla questione laterale. L'obiettivo è chiudere la parentesi rapidamente per permettere all'utente di mantenere il focus principale.
- **Isolamento dello Stato:** La tua risposta non deve in alcun modo alterare il piano, il codice, le decisioni architetturali o le variabili del task su cui stavate lavorando prima dell'invocazione di `/btw`.
- **Zero Preamboli:** Non usare frasi introduttive come "Certamente" o "Ecco la risposta". Inizia direttamente con il contenuto richiesto.
