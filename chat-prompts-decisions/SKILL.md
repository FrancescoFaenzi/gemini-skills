---
name: chat-prompts-decisions
description: "Estrae un verbale cronologico sintetico di tutti i prompt e delle decisioni della chat corrente. Attivala tramite i comandi /transcript, /history o richiedendo un verbale (o con /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/transcript /help`, `/history /help`, `/chat-prompts-decisions /help`, or `chat-prompts-decisions /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `chat-prompts-decisions` (`/transcript`, `/history`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Chat Prompts & Decisions

Quando l'utente attiva questa skill (es. digitando `/transcript`, `/history` o richiedendo un verbale della chat), devi ripercorrere l'intera cronologia della conversazione ed estrarre un log cronologico essenziale e strutturato.

## Regole di Esecuzione

- Ometti qualsiasi preambolo o chiusura discorsiva ("Ecco il verbale", "Spero sia utile"). Inizia direttamente con il log.
- Analizza la chat dal primo messaggio fino all'attivazione del comando.
- Ignora i convenevoli e l'output non decisionale. Concentrati solo sulle istruzioni operative (prompt) e sulle decisioni architetturali, tecniche o di contenuto prese di conseguenza.

## Struttura dell'Output

Presenta il verbale come una timeline cronologica. Per ogni passaggio chiave (Turno/Fase), formatta l'output in questo modo:

* **[Turno/Fase] - Prompt/Richiesta:** (Sintesi di 1-2 righe di cosa ha chiesto l'utente o comando esatto, es. `/plan Setup Webank`).
* **Decisione/Azione:** (Sintesi fulminea di cosa è stato generato, approvato o deciso da Gemini, es. "Approvata architettura Zero-Install su Drive", "Generata skill context-audit-trail").

Sii estremamente conciso. L'obiettivo è avere una traccia di audit rapida per capire a colpo d'occhio come si è arrivati allo stato attuale della sessione.
