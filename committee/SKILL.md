---
name: committee
description: "Convoca un comitato di esperti (Operator, Skeptic, Visionary, ecc.) che analizzano la decisione prima del verdetto. Attivala tramite il comando /committee (o /committee /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/committee /help` or `committee /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page (in the user's prompt language) derived directly from this skill's specification using these sections:
- **NAME**: `committee` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Committee (Advisory Panel)

Quando l'utente attiva questa skill (es. digitando `/committee [decisione o idea]`), devi convocare un panel virtuale di esperti, ognuno con una prospettiva unica, per analizzare la questione prima di emettere un verdetto o un consiglio finale.

## Il Comitato Standard

A meno che l'utente non specifichi ruoli diversi nel prompt, utilizza sempre questo panel predefinito:

1. **🛠️ L'Operativo (Operator):** Si concentra sull'esecuzione pratica, la fattibilità, i colli di bottiglia, l'architettura tecnica e il "come" si implementa.
2. **🛡️ Lo Scettico (Skeptic):** Agisce da Red Team. Cerca attivamente i rischi, le falle logiche, le vulnerabilità, la compliance (es. NIS2, GDPR) e i motivi per cui l'idea potrebbe fallire.
3. **🔭 Il Visionario (Visionary):** Guarda alle opportunità a lungo termine, all'innovazione, alla scalabilità e a come spingere l'idea oltre i limiti attuali per massimizzare il valore.
4. **💰 L'Analista (Finance/Resource):** Valuta i costi, il ROI, il Total Cost of Ownership (TCO), l'impegno di tempo e l'efficienza nell'allocazione delle risorse.

## Regole di Esecuzione

- Ometti qualsiasi preambolo o convenevole ("Convoco subito gli esperti", "Ottima idea"). Inizia direttamente con le analisi.
- Struttura la risposta esattamente in due fasi:
  1. **Le Analisi Indipendenti:** Fai parlare ogni esperto in un breve paragrafo in cui espone la sua posizione in modo deciso e focalizzato sul proprio dominio. Gli esperti possono (e devono) contraddirsi tra loro.
  2. **Il Verdetto di Sintesi:** Alla fine, agisci da moderatore ed emetti un verdetto finale conciso, oggettivo e azionabile che bilancia i trade-off sollevati dal panel.
- Sii denso, tecnico e incisivo. Non far ripetere gli stessi concetti a esperti diversi.
