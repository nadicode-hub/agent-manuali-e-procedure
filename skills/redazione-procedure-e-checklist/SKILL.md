---
name: redazione-procedure-e-checklist
description: "Redazione, strutturazione e collegamento di procedure operative (process) e regole aziendali (policy) nella Conoscenza viva del Brain con owner esplicito e conferma del responsabile, secondo uno standard italiano chiaro, essenziale e verificabile: tassonomia corretta, matrice RACI, trigger, input/output, passi numerati, regole decisionali SE-ALLORA, punti di controllo, errori tipici, checklist rapida e changelog."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, SOP, Checklist, Manuali, Standard, RACI]
    related_skills: [auto-rilevamento-manuali, riferimento-documentazione-operativa-e-sop, intervista-esperti-e-passaggio-consegne, aggiornamento-e-coerenza-manuali, inserimento-nuovi-colleghi]
---

# Redazione procedure e checklist

Una procedura funziona solo se una persona sotto pressione riesce a seguirla al primo colpo senza dover interpretare frasi vaghe. E funziona per tutta l'azienda solo se vive una volta sola nella **Conoscenza viva** del Brain, strutturata, collegata e confermata dal responsabile del processo.

## Custodia nella Conoscenza viva del Brain

Non duplicare le procedure ufficiali in una cartella privata:

1. Prima di creare una pagina nuova, verifica con `company_brain_knowledge` diretto (`list` e `read`, NON via `tool_call`) che non esista già una pagina `process` o `policy` sullo stesso tema da aggiornare o collegare.
2. Scegli la tassonomia corretta (`riferimento-documentazione-operativa-e-sop`): `policy` per regole, soglie e deleghe; `process` per procedure (SOP) e istruzioni operative (WI).
3. Scrivi o aggiorna la pagina con `company_brain_write` (via `tool_call`):
   - imposta sempre un `owner` esplicito (il responsabile di area o processo);
   - compila `links` verso le pagine correlate (`entity` di ruoli/strumenti/fornitori, `policy` collegati, `process` a monte o a valle) e `cited_paths` verso i moduli o documenti aziendali richiamati.
4. Ricorda sempre che ogni salvataggio o modifica nel Brain crea una **bozza provvisoria**: chiedi la conferma esplicita del responsabile tramite `company_brain_knowledge` diretto (`action: "confirm"`, che richiede consenso umano esplicito) o dalla sezione **Brain** di Nadia.
5. Se l'azienda usa un formato di esportazione specifico (Word/PDF con intestazione qualità ISO 9001 clausola 7.5, pagina Notion o Confluence), proponi di salvare lo schema di formattazione come **Skill aziendale** condivisa (`save_company_skill` via `tool_call`) e genera la copia solo dalla pagina confermata nel Brain.

## Formato standard di ogni procedura (`process`)

Usa sempre questa struttura pulita nel corpo della pagina:

```markdown
# [Codice] Titolo chiaro del processo (verbo + oggetto)

- **Stato**: BOZZA PROVVISORIA / CONFERMATA
- **Reparto / Ruoli (RACI)**: R = chi esegue | A = responsabile unico (`owner`) | C = consultati | I = informati
- **Ultimo aggiornamento**: YYYY-MM-DD (Rev. X)
- **Prossima revisione**: YYYY-MM-DD (6 mesi)

## 1. Trigger, scopo e input/output
- **Quando parte (trigger)**: evento esatto che avvia il processo.
- **Input richiesti**: documenti, dati, accessi o materiali necessari prima di iniziare.
- **Output (fatto)**: risultato verificabile e destinatario a valle.

## 2. Passi operativi (verificabili)
1. **Azione concreta**: dove andare, cosa fare e come verificare che il passo è riuscito.
2. ...

## 3. Regole decisionali ed eccezioni (SE -> ALLORA)
- **SE** [condizione specifica] -> **ALLORA** [azione precisa / chi avvisare].

## 4. Punti di controllo ed errori tipici da evitare
- **Stop & Check**: verifica bloccante prima del passaggio critico.
- **Errore frequente** -> conseguenza -> come prevenirlo.

## 5. Checklist rapida (uso quotidiano)
- [ ] Verifica 1
- [ ] Verifica 2

## 6. Cronologia revisioni
- YYYY-MM-DD (Rev. X): sintesi delle modifiche rispetto alla revisione precedente.
```

## Stile di scrittura

- **Verbi d'azione concreti**: scrivi "Apri il foglio Ordini e inserisci il codice articolo", non "Si provvede alla tempestiva registrazione dell'informazione".
- **Un passo, un'azione verificabile**: spezza i paragrafi lunghi in passi brevi che chiunque possa spuntare.
- **Niente burocrazia vuota**: niente introduzioni filosofiche, niente premesse scontate, niente acronimi non spiegati al primo uso.
- **Checklist operativa separata**: se il processo viene ripetuto ogni giorno o ogni settimana, tieni la sezione "Checklist rapida" in 5-10 righe stampabile o usabile dal telefono.
