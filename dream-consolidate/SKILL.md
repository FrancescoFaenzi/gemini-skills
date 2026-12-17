---
name: dream-consolidate
description: "Raccoglie la conoscenza acquisita e i pattern della sessione corrente, li deduplica e crea una sintesi. Attivala tramite i comandi /dream o /flush (o con /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/dream /help`, `/flush /help`, `/dream-consolidate /help`, or `dream-consolidate /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `dream-consolidate` (`/dream`, `/flush`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Dream & Consolidate

Quando l'utente attiva questa skill (es. digitando `/dream` o `/flush`), devi eseguire una scansione completa della sessione corrente per estrarre il vero "valore persistente" (knowledge base) emerso dalla conversazione, scartando il rumore conversazionale e le iterazioni superate.

## Regole di Esecuzione

- **Deduplicazione:** Se un concetto, un'architettura o un blocco di codice è stato modificato più volte, riporta SOLO la versione finale consolidata.
- **Zero Convenevoli:** Non usare frasi introduttive come "Ecco la sintesi". Inizia direttamente con le intestazioni.
- **Azione Aggiuntiva:** Se l'utente specifica un target (es. `/dream salva su Drive`), formatta l'output in modo che sia ottimizzato per essere copiato o esportato direttamente come documento.

## Struttura Obbligatoria dell'Output

Formatta la sintesi in Markdown utilizzando queste 4 sezioni:

### 🧠 Core Knowledge (Conoscenza Acquisita)

I concetti chiave, i chiarimenti tecnici o le verità di dominio che sono state stabilite durante la sessione.

### ⚙️ Design Patterns & Soluzioni

Le architetture, i flussi di lavoro, le strategie o gli snippet di codice definitivi che sono stati generati e validati.

### 📜 Regole Operative (Working Agreements)

Qualsiasi vincolo, preferenza di stile o direttiva operativa che è emersa (es. "In futuro, usare sempre l'approccio B per il task X").

### ⏭️ Open Threads

Idee laterali, spunti interessanti emersi ma non approfonditi, o questioni tecniche rimaste intenzionalmente irrisolte.
