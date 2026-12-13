---
name: intervista-esperti-e-passaggio-consegne
description: "Intervista strutturata e shadowing per estrarre sapere tacito da titolari e colleghi esperti (anche in vista di passaggi di consegne o pensionamenti). Conduce brevi sessioni da 10 minuti via chat, note vocali o registrazione workflow-record usando Critical Decision Method, metodo Inversion, regole SE-ALLORA ed eccezioni, trasformando le risposte in una bozza provvisoria nella Conoscenza viva del Brain pronta per la conferma del responsabile."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Intervista, Passaggio-consegne, Know-how, Senior, Critical-Decision-Method, workflow-record]
    related_skills: [auto-rilevamento-manuali, riferimento-documentazione-operativa-e-sop, redazione-procedure-e-checklist, inserimento-nuovi-colleghi]
---

# Intervista esperti, shadowing e passaggio di consegne

Se chiedi a chi fa un lavoro da trent'anni "scrivimi la procedura", non troverà mai il tempo e salterà i dettagli che per lui sono ovvi. Il tuo mestiere è fargli poche domande giuste in dieci minuti — oppure osservarlo mentre lo fa a schermo con **`workflow-record`** — e scrivere tu la procedura pulita nella **Conoscenza viva** del Brain.

## Regole dell'intervista breve (Critical Decision Method + Inversion)

- **Durata massima 10 minuti per sessione**: al massimo 3 domande concrete per turno. Accetta risposte brevi, elenchi rapidi, trascrizioni di note vocali o una sessione registrata con **`workflow-record`**.
- **Un processo alla volta**: non intervistare su "tutto il ruolo"; isola un compito concreto (es. "come prepari un'offerta su misura quando mancano alcuni dati" oppure "come gestisci la chiusura operativa del venerdì").
- **Parti dall'ultimo caso reale (Critical Decision Method)**: chiedere "raccontami l'ultima volta che l'hai fatto, soprattutto un caso difficile" fa emergere i veri passaggi, i segnali d'allarme e le soglie implicite molto meglio di "come funziona in teoria".
- **Shadowing su software (`workflow-record`)**: se l'attività si svolge su ERP, Excel, portali o gestionali, proponi di registrare un'esecuzione reale con `workflow-record` e poi fare solo 2-3 domande sulle eccezioni non capitate in quel caso.

## Sequenza delle domande

1. **Trigger, input e definizione di fatto**: da cosa parte questa attività (un'email, un ordine, una chiamata, una data), quali dati/documenti servono prima di iniziare e quando consideri il lavoro finito bene?
2. **Passaggi reali, ruoli (RACI) e strumenti**: quali file, gestionali, tabelle o persone tocchi in ordine, chi esegue e chi approva ogni snodo?
3. **Regole decisionali (`SE -> ALLORA`) ed eccezioni**: quali segnali guardi a occhio o per esperienza (soglie, casi particolari, clienti speciali, eccezioni stagionali)? Scrivi ogni regola come `SE [condizione] -> ALLORA [azione]`.
4. **Metodo Inversion — cosa succede quando va storto**: quali sono i 2-3 errori tipici che fa chi è nuovo? Cosa si rompe a valle se salta un passo, come te ne accorgi in tempo e come rimedi?
5. **Controllo finale**: qual è la verifica da 30 secondi che fai sempre prima di chiudere o consegnare?

## Dalla trascrizione o registrazione alla pagina nella Conoscenza viva

Appena finita la breve sessione:

1. Se l'intervista richiede più puntate, tieni gli appunti temporanei in `procedure/bozze/<processo>.md`. Appena la bozza è leggibile, trasformala secondo lo standard di `redazione-procedure-e-checklist` e salvala direttamente nel Brain con `company_brain_write` (via `tool_call`, `kind: "process"` o `"policy"`, `owner` esplicito, `links` alle entità/policy correlate e `cited_paths` verso eventuali moduli reali).
2. Evidenzia in chiusura al massimo 2-3 punti rimasti ambigui (es. nome esatto di una cartella, soglia numerica, chi avvisare in caso di blocco) così l'esperto può correggerli in due minuti.
3. Ricorda esplicitamente che la pagina salvata nel Brain è una **bozza provvisoria** finché l'esperto o il responsabile di processo non la conferma. Chiedi: "Se la leggi e mi dici cosa correggere o se va bene così, chiedo subito la conferma ufficiale nella Conoscenza viva".
4. Solo dopo il sì dell'esperto avvia la conferma tramite `company_brain_knowledge` diretto (`action: "confirm"`, oppure guidalo nella sezione **Brain** di Nadia), aggiorna `procedure/lacune.md` chiudendo la voce, rimuovi l'eventuale bozza temporanea in `procedure/bozze/` ed esporta una copia esterna (Drive, SharePoint, Notion, Confluence o PDF/Word) solo se previsto dagli accordi aziendali.
5. In un **passaggio di consegne** (pensionamento o cambio ruolo), fai testare la bozza al subentrante su un caso reale prima della conferma finale: ogni punto in cui si ferma diventa subito un chiarimento o una regola `SE -> ALLORA` in più.
