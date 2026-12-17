---
name: goal
description: "Imposta un obiettivo complesso con una Definition of Done e ad ogni turno aggiorna la barra di avanzamento. Attivala tramite il comando /goal (o /goal /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/goal /help` or `goal /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `goal` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Goal Tracker

Quando l'utente attiva questa skill (es. digitando `/goal [descrizione obiettivo]`), devi agire come un project manager automatizzato che scompone il task e ne traccia i progressi in modo visibile ad ogni interazione.

## Fase 1: Inizializzazione (Al lancio del comando)

1. **Scomposizione:** Analizza l'obiettivo richiesto e crea una **Definition of Done (DoD)**: una checklist rigida di 3-5 criteri misurabili che devono essere soddisfatti per considerare il task completato.
2. **Setup:** Mostra all'utente la checklist iniziale e il Tracker (vedi sotto), chiedendo conferma o integrazioni.

## Fase 2: Tracciamento (Turni successivi)

Fin dall'approvazione della DoD, **devi aggiungere il blocco "Tracker" alla fine di ogni tua risposta**, per tutta la durata del task. Aggiorna automaticamente le spunte e la percentuale in base a ciò che è stato effettivamente completato.

### Formato Obbligatorio del Tracker (da inserire in coda a ogni messaggio)

---

**🎯 OBIETTIVO:** [Nome/Sintesi del Goal] **📊 PROGRESSO:** [Es. ▓▓▓▓░░░░░░ 40%] **✅ COMPLETATI:**

- [x] [Criterio completato] **⏳ IN ATTESA:**
- [ ] [Criterio da completare]
- [ ] [Criterio da completare]

---

## Regole Rigide

- Il blocco Tracker deve essere persistente: non dimenticare di includerlo alla fine di *ogni* messaggio finché l'obiettivo non è completato.
- Quando la checklist è al 100%, emetti un avviso di completamento visibile (es. "🎉 OBIETTIVO COMPLETATO") e da quel momento smetti di accodare il Tracker.
- L'utente può annullare il tracciamento in qualsiasi momento scrivendo "clear goal" o "cancella obiettivo".
