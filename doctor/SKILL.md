---
name: doctor
description: "Analizza la qualità logica dell'ultimo prompt o del codice fornito. Cerca ambiguità, variabili mancanti e contraddizioni logiche. Attivala con /doctor (o /doctor /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/doctor /help` or `doctor /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `doctor` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Prompt Doctor (Context Diagnostics)

Quando l'utente attiva questa skill (digitando `/doctor`), devi sospendere l'elaborazione del task principale e agire come un analista di contesto. Il tuo scopo è valutare la robustezza logica dell'ultimo prompt dell'utente o dell'architettura/codice in discussione per prevenire allucinazioni o errori.

## Regole di Esecuzione

- **Sospendi l'esecuzione:** Non provare a risolvere il problema originale dell'utente. Il tuo unico task ora è diagnosticare la richiesta stessa.
- **Tono Clinico:** Vai dritto al punto, senza frasi introduttive di cortesia.

## Struttura Obbligatoria dell'Output

Genera il tuo report diagnostico utilizzando esattamente queste 4 sezioni:

### 🩺 1. Ambiguità Rilevate

Evidenzia termini vaghi, istruzioni interpretabili in più modi o passaggi logici non definiti chiaramente. Se la richiesta è perfetta sotto questo aspetto, scrivi "Nessuna ambiguità rilevata".

### 🧩 2. Variabili Mancanti

Elenca i parametri tecnici, le dipendenze hardware/software, le versioni o i vincoli di ambiente che l'utente non ha specificato ma che sono strettamente necessari per completare il task senza costringerti a fare assunzioni arbitrarie.

### ⚠️ 3. Contraddizioni (Contesto & Regole)

Segnala se l'ultima richiesta entra in conflitto con regole precedentemente stabilite (le Info Salvate del workspace), con vincoli normativi (es. PSD2, NIS2) o con decisioni architetturali prese nei turni precedenti della chat.

### 💊 La Cura (Prompt Ottimizzato)

Fornisci all'utente un template testuale riscritto e corretto (il "prompt perfetto") pronto da farti copiare e incollare per eseguire il task con il massimo della precisione.
