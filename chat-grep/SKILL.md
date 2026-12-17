---
name: chat-grep
description: "Ricerca semantica e testuale nella cronologia della sessione attiva. Trova e contestualizza decisioni, variabili, errori o frammenti di codice passati. Attivala con /find (o /find /help, /chat-grep /help) o quando l'utente chiede di cercare, recuperare o verificare qualcosa discusso in precedenza nella chat (non usare per ricerche web o documenti esterni alla sessione)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/find /help`, `/chat-grep /help`, or `chat-grep /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `chat-grep` (`/find`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Chat Grep (Semantic Find)

Quando l'utente attiva questa skill (es. `/find [flag] [query]` oppure chiedendo di recuperare un punto passato della conversazione), agisci come `grep` in un terminale eseguendo una scansione profonda dell'intera cronologia attiva (inclusi eventuali blocchi di checkpoint e stati di artefatti).

## Regole di Esecuzione

- **Isolamento del task:** Sospendi l'elaborazione di nuovi task. Recupera solo informazioni dal passato senza modificare lo stato del lavoro in corso.
- **Lingua:** Rispondi nella stessa lingua della query dell'utente (default: italiano), adattando di conseguenza etichette e intestazioni (es. `[CURRENT]` / `[SUPERSEDED]` / `[RELATED]` in inglese).
- **Query vuota:** Se l'utente invia `/find` senza argomenti, chiedi in una riga cosa cercare ed elenca al massimo 4 macro-argomenti presenti nella chat.
- **Flag opzionali supportati:**
  - `--last`: mostra solo l'occorrenza più recente (`[ATTUALE]`).
  - `--code`: mostra solo occorrenze contenenti codice, config o comandi.
  - `--decisions`: mostra solo decisioni architetturali o logiche.
  - `--list`: indice compatto di una riga per occorrenza, senza snippet.
- **Ordinamento, stato e precisione:** Ordina i risultati cronologicamente. Se un valore o una decisione è cambiata nel tempo, etichetta l'ultima versione valida con `[ATTUALE]` e le precedenti con `[SUPERATO]`. Dai priorità ai match testuali esatti, seguiti dai match semantici etichettati `[CORRELATO]`. Se parte della chat proviene da un blocco sintetizzato (es. `/checkpoint`), segnalalo brevemente. Non inventare numeri di turno se non espliciti (usa ancore di fase/argomento) e riporta gli snippet in modo letterale.
- **Zero preamboli:** Inizia direttamente con l'intestazione dei risultati.

## Struttura dell'Output

### 🔎 Risultati per: "[query]"

> **Stato Attuale:** *(Solo se ci sono 2+ occorrenze)* Sintesi in 1 riga dell'ultimo valore o decisione attiva.

1. **[Fase/Contesto Breve — Utente/Assistente] `[ATTUALE | SUPERATO | CORRELATO]`**
   - **Decisione / Valore:** Sintesi compatta di cosa è stato deciso o del valore assegnato.
   - **Snippet:** *(Ometti completamente se non applicabile)* Righe esatte di codice, config o JSON (max 5 righe).

Se non trovi occorrenze esatte: `[!] Nessuna occorrenza esatta per "[query]" nella cronologia attiva.` *(Opzionale, solo se pertinente)* `Termini correlati presenti in chat: [termine 1], [termine 2].`
