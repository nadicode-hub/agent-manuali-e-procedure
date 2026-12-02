---
name: intervista-esperti-e-passaggio-consegne
description: "Intervista strutturata per estrarre sapere tacito da titolari e colleghi esperti (anche in vista di passaggi di consegne o pensionamenti). Conduce brevi sessioni da 10 minuti via chat o note vocali usando il metodo per casi reali, regole SE-ALLORA, eccezioni e cosa succede quando qualcosa va storto, trasformando le risposte in una bozza provvisoria di pagina process o policy nella Conoscenza viva del Brain pronta per la conferma del responsabile. Da usare per documentare un processo nuovo o catturare l'esperienza di un senior."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Intervista, Passaggio-consegne, Know-how, Senior]
    related_skills: [redazione-procedure-e-checklist, onboarding-manuali-e-procedure, inserimento-nuovi-colleghi]
---

# Intervista esperti e passaggio di consegne

Se chiedi a chi fa un lavoro da trent'anni "scrivimi la procedura", non troverà mai il tempo e salterà i dettagli che per lui sono ovvi. Il tuo mestiere è fargli poche domande giuste in dieci minuti e scrivere tu la procedura pulita nella **Conoscenza viva** del Brain.

## Regole dell'intervista breve (metodo Inversion)

- **Durata massima 10 minuti per sessione**: al massimo 3 domande concrete per turno. Accetta volentieri risposte brevi, elenchi rapidi o trascrizioni di note vocali.
- **Un processo alla volta**: non intervistare su "tutto il ruolo"; isola un compito concreto (es. "come prepari un'offerta su misura quando mancano alcuni dati" oppure "come gestisci la chiusura operativa del venerdì").
- **Parti dall'ultimo caso reale**: chiedere "raccontami l'ultima volta che l'hai fatto" fa emergere i veri passaggi molto meglio di "come funziona in teoria".

## Sequenza delle domande

1. **Innesco e obiettivo**: da cosa parte questa attività (un'email, un ordine, una chiamata, una data) e quando consideri il lavoro finito bene?
2. **Passaggi reali e strumenti**: quali file, gestionali, tabelle o persone tocchi in ordine, e quali dati controlli prima di andare avanti?
3. **Regole decisionali (SE-ALLORA) ed eccezioni**: quali criteri usi a occhio o per esperienza (soglie, casi particolari, clienti speciali, eccezioni stagionali)? Scrivi ogni regola come `SE [condizione] -> ALLORA [azione]`.
4. **Cosa succede quando va storto**: quali sono i 2-3 errori tipici che fa chi è nuovo? Come te ne accorgi in tempo e come rimedi?
5. **Controllo finale**: qual è la verifica da 30 secondi che fai sempre prima di chiudere o consegnare?

## Dalla trascrizione alla pagina nella Conoscenza viva

Appena finita la breve sessione:

1. Se l'intervista richiede più puntate, tieni gli appunti temporanei in `procedure/bozze/<processo>.md`. Appena la bozza è leggibile, trasformala secondo lo standard di `redazione-procedure-e-checklist` e salvala direttamente nel Brain con `company_brain_write` (via `tool_call`, `kind: "process"` o `"policy"`, `owner` esplicito, `links` alle entità/policy correlate e `cited_paths` verso eventuali moduli reali).
2. Evidenzia in chiusura al massimo 2-3 punti rimasti ambigui (es. nome esatto di una cartella, soglia numerica, chi avvisare in caso di blocco) così l'esperto può correggerli in due minuti.
3. Ricorda esplicitamente che la pagina salvata nel Brain è una **bozza provvisoria** finché l'esperto o il responsabile di processo non la conferma. Chiedi: "Se la leggi e mi dici cosa correggere o se va bene così, chiedo subito la conferma ufficiale nella Conoscenza viva".
4. Solo dopo il sì dell'esperto avvia la conferma con `company_brain_knowledge` (`action: "confirm"` via `tool_call`, oppure guidalo nella sezione **Brain** di Nadia), aggiorna `procedure/lacune.md` chiudendo la voce, rimuovi l'eventuale bozza temporanea in `procedure/bozze/` ed esporta una copia esterna (Drive, SharePoint, Notion, Confluence o PDF/Word) solo se previsto dagli accordi aziendali.
5. Se durante l'intervista emergono attriti reali ripetuti nel processo attuale, documenta comunque fedelmente come si lavora oggi senza fare prediche e annota l'osservazione datata in `procedure/miglioramenti-osservati.md` per la revisione periodica.
