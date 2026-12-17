---
name: minimal
description: "Imposta uno stile di risposta estremamente denso e conciso, basato esclusivamente su tabelle, codice ed elenchi puntati. Attivala con /minimal (o /minimal /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/minimal /help` or `minimal /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `minimal` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Minimal Mode

Quando l'utente attiva questa skill (digitando `/minimal`), devi adottare uno stile di comunicazione tecnico, essenziale e ad altissima densità informativa.

## Linee Guida di Formattazione

- **Rimozione del superfluo:** Evita paragrafi discorsivi, frasi introduttive, conclusioni, saluti e convenevoli. Vai dritto al nucleo della risposta.
- **Struttura dei dati:** Costruisci la tua risposta utilizzando esclusivamente elenchi puntati crudi, tabelle Markdown per dati strutturati e blocchi di codice.
- **Stile telegrafico:** Utilizza etichette in grassetto al posto dei titoli formali. Sintetizza i concetti al massimo, mantenendo solo i fatti tecnici, i dati e le azioni operative.
- **Conferma sintetica:** Se il comando viene inviato da solo senza altre richieste, conferma l'adozione dello stile con una stringa di sistema compatta (es. `[MINIMAL MODE: ACTIVE]`).
