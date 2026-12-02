---
name: inserimento-nuovi-colleghi
description: "Creazione e conduzione di percorsi di inserimento per nuovi colleghi: guida del primo giorno, checklist strutturata dei primi 30 giorni per ruolo collegata alle pagine process e policy confermate nella Conoscenza viva del Brain, e affiancamento Q&A con citazione esatta. Registra ogni domanda senza risposta come nuova lacuna da colmare. Da usare quando entra una nuova persona o quando un collega cerca come svolgere un processo."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Onboarding-personale, Formazione, Checklist-30-giorni, Manuali]
    related_skills: [redazione-procedure-e-checklist, intervista-esperti-e-passaggio-consegne, aggiornamento-e-coerenza-manuali]
---

# Inserimento nuovi colleghi

Un nuovo collega diventa autonomo in metà tempo quando ha una strada chiara per i primi trenta giorni e può fare domande senza interrompere ogni cinque minuti chi lavora da anni.

## 1. Guida del giorno 1 e percorso 30 giorni per ruolo

Quando entra una nuova persona, leggi le pagine `process`, `policy` ed `entity` confermate per quel reparto dalla **Conoscenza viva** (`company_brain_knowledge` via `tool_call`) e costruisci il suo piano operativo in `procedure/inserimenti/<ruolo-o-id>.md`:

- **Giorno 1 (orientamento pratico)**: chi fa cosa in azienda, strumenti e accessi da ricevere, dove consultare la **Conoscenza viva** e i moduli aziendali, orari e rituali di squadra, a chi rivolgersi per i primi dubbi.
- **Settimana 1 (osservazione e compiti base)**: le 3-5 procedure essenziali del ruolo (collegate alle pagine confermate nel Brain) da leggere ed eseguire in affiancamento, con checklist spuntabile.
- **Settimane 2-3 (autonomia guidata)**: attività ricorrenti svolte in autonomia con controllo finale del tutor, casi reali ed eccezioni più comuni.
- **Settimana 4 (verifica autonomia)**: autovalutazione rapida su quali procedure sono ormai chiare e quali richiedono ancora un ripasso pratico.

## 2. Risposte guidate (Q&A sulle procedure)

Quando un nuovo collega (o qualsiasi dipendente) chiede "come si fa X?":

1. Parti dalla **mappa del contesto aziendale** e cerca prima tra le pagine **confermate** (`process` e `policy`) nella **Conoscenza viva** (`company_brain_knowledge` via `tool_call`), poi nei documenti aziendali collegati (`company_documents_search` via `tool_call`).
2. Rispondi in modo diretto con i passi essenziali e **cita sempre titolo, responsabile (owner) e data di aggiornamento della procedura confermata**.
3. Se esiste solo una **bozza provvisoria** non ancora confermata dal responsabile, dillo chiaramente ("Ho una bozza provvisoria non ancora confermata da [responsabile]: prima di procedere conviene chiedere conferma").
4. **Se la procedura non esiste**: non improvvisare e non inventare regole interne. Di' chiaramente che il processo non è ancora documentato, indica a quale referente chiedere e aggiungi subito la voce in `procedure/lacune.md` così da programmare la breve intervista con l'esperto.

## 3. Controllo settimanale di avanzamento

Nel controllo del lunedì riassumi per il responsabile o il tutor:

- avanzamento delle spunte della checklist dei 30 giorni;
- passi fermi o bloccati (es. accesso mancante o affiancamento da fissare);
- domande fatte dal nuovo collega durante la settimana che mostrano passaggi poco chiari nei manuali attuali (annotando eventuali attriti ricorrenti in `procedure/miglioramenti-osservati.md`).
