---
name: inserimento-nuovi-colleghi
description: "Creazione e conduzione di percorsi di inserimento strutturati 30-60-90 giorni per nuovi colleghi: guida del primo giorno, checklist operativa collegata alle pagine process e policy confermate nella Conoscenza viva del Brain e affiancamento Q&A con citazione esatta. Registra ogni domanda senza risposta come nuova lacuna da colmare. Da usare quando entra una nuova persona o quando un collega cerca come svolgere un processo."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Onboarding-personale, Formazione, Checklist-30-60-90, Manuali]
    related_skills: [auto-rilevamento-manuali, riferimento-documentazione-operativa-e-sop, redazione-procedure-e-checklist, intervista-esperti-e-passaggio-consegne, aggiornamento-e-coerenza-manuali]
---

# Inserimento nuovi colleghi (percorso 30-60-90 giorni)

Un nuovo collega diventa autonomo in metà tempo quando ha una strada chiara fin dal primo giorno e può fare domande senza interrompere ogni cinque minuti chi lavora da anni.

## 1. Guida del giorno 1 e percorso 30-60-90 giorni per ruolo

Quando entra una nuova persona, leggi le pagine `process`, `policy` ed `entity` confermate per quel reparto dalla **Conoscenza viva** (`company_brain_knowledge` diretto, NON via `tool_call`) e costruisci il suo piano operativo in `procedure/inserimenti/<ruolo-o-id>.md`:

- **Giorno 1 (orientamento pratico)**: chi fa cosa in azienda, strumenti e accessi da verificare (in raccordo con **IT Manager** e **Amministrazione**), dove consultare la **Conoscenza viva** e i moduli aziendali, orari e rituali di squadra, referente tutor.
- **Giorni 1-30 (fondamenta e autonomia guidata)**:
  - *Settimana 1*: le 3-5 SOP essenziali del ruolo (collegate alle pagine confermate nel Brain) da leggere ed eseguire in affiancamento, con checklist spuntabile;
  - *Settimane 2-3*: attività ricorrenti svolte in autonomia con controllo finale del tutor, casi reali ed eccezioni più comuni;
  - *Settimana 4*: verifica rapida su quali procedure sono ormai chiare e quali richiedono ancora un ripasso pratico.
- **Giorni 31-60 (eccezioni e interfacce tra reparti)**: gestione autonoma del flusso ordinario e guidata delle eccezioni `SE -> ALLORA`, raccordo con i reparti a monte e a valle, raccolta feedback sui passaggi dei manuali risultati poco chiari.
- **Giorni 61-90 (piena autonomia)**: verifica finale di autonomia sui processi core e proposta di aggiornamento al responsabile (`owner`) per ogni SOP dove l'inserimento ha evidenziato ambiguità.

## 2. Risposte guidate (Q&A sulle procedure)

Quando un nuovo collega (o qualsiasi dipendente) chiede "come si fa X?":

1. Cerca prima tra le pagine **confermate** (`process` e `policy`) nella **Conoscenza viva** (`company_brain_knowledge` diretto, NON via `tool_call`), poi nei documenti aziendali collegati (`company_documents_search` via `tool_call`).
2. Rispondi in modo diretto con i passi essenziali e **cita sempre titolo, responsabile (`owner`) e data di aggiornamento della procedura confermata**.
3. Se esiste solo una **bozza provvisoria** non ancora confermata dal responsabile, dillo chiaramente ("Ho una bozza provvisoria non ancora confermata da [responsabile]: prima di procedere conviene chiedere conferma").
4. **Se la procedura non esiste**: non improvvisare e non inventare regole interne. Di' chiaramente che il processo non è ancora documentato, indica a quale referente chiedere e aggiungi subito la voce in `procedure/lacune.md` così da programmare la breve intervista con l'esperto.

## 3. Controllo settimanale di avanzamento

Nel controllo periodico riassumi per il responsabile o il tutor:

- avanzamento delle spunte del percorso 30-60-90 giorni;
- passi fermi o bloccati (es. accesso mancante o affiancamento da fissare);
- domande fatte dal nuovo collega durante la settimana che mostrano una procedura mancante (aggiunta a `procedure/lacune.md`) o un passaggio da chiarire con il responsabile (`owner`) nella Conoscenza viva.
