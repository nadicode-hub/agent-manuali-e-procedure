---
name: redazione-procedure-e-checklist
description: "Redazione, strutturazione e collegamento di procedure operative (process) e regole aziendali (policy) nella Conoscenza viva del Brain con owner esplicito e conferma del responsabile, secondo uno standard italiano chiaro, essenziale e verificabile: scopo, chi lo fa, prerequisiti, passi numerati, regole decisionali SE-ALLORA, errori tipici, controllo finale e collegamenti. Da usare per scrivere, riscrivere o consolidare procedure ufficiali."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, SOP, Checklist, Manuali, Standard]
    related_skills: [intervista-esperti-e-passaggio-consegne, aggiornamento-e-coerenza-manuali, inserimento-nuovi-colleghi]
---

# Redazione procedure e checklist

Una procedura funziona solo se una persona sotto pressione riesce a seguirla al primo colpo senza dover interpretare frasi vaghe. E funziona per tutta l'azienda solo se vive una volta sola nella **Conoscenza viva** del Brain, strutturata, collegata e confermata dal responsabile del processo.

## Custodia nella Conoscenza viva del Brain

Non duplicare le procedure ufficiali in una cartella privata:

1. Prima di creare una pagina nuova, verifica con `company_brain_knowledge` (`list` e `read` via `tool_call`) che non esista già una pagina `process` o `policy` sullo stesso tema da aggiornare o collegare.
2. Scrivi o aggiorna la pagina con `company_brain_write` (via `tool_call`):
   - scegli `kind: "process"` per procedure operative passo-passo e checklist, oppure `kind: "policy"` per regole, soglie e criteri decisionali aziendali;
   - imposta sempre un `owner` esplicito (il responsabile di area o processo);
   - compila `links` verso le pagine correlate (`entity` di ruoli/strumenti/fornitori, `policy` collegati, `process` a monte o a valle) e `cited_paths` verso i moduli o documenti aziendali richiamati.
3. Ricorda sempre che ogni salvataggio o modifica nel Brain crea una **bozza provvisoria**: chiedi la conferma esplicita del responsabile tramite `company_brain_knowledge` (`action: "confirm"` via `tool_call`, che richiede consenso umano esplicito) o dalla sezione **Brain** di Nadia.
4. Se l'azienda usa un formato di esportazione specifico (Word/PDF con intestazione qualità, pagina Notion o Confluence), proponi di salvare lo schema di formattazione come **Skill aziendale** condivisa (`save_company_skill` via `tool_call`) e genera la copia solo dalla pagina confermata nel Brain.

## Formato standard di ogni procedura (`process`)

Usa sempre questa struttura pulita nel corpo della pagina:

```markdown
# [Codice] Titolo chiaro del processo (verbo + oggetto)

- **Reparto / Ruolo**: chi la esegue
- **Responsabile (owner)**: nome ruolo o referente
- **Ultimo aggiornamento**: YYYY-MM-DD
- **Prossima revisione**: YYYY-MM-DD (6 mesi)

## 1. Scopo e quando si usa
Una o due righe: perché esiste questa procedura e quale evento la avvia.

## 2. Prerequisiti e strumenti
Accessi, file, moduli, materiali o dati che servono prima di iniziare.

## 3. Passi operativi (verificabili)
1. **Azione concreta**: dove andare, cosa fare e come verificare che il passo è riuscito.
2. ...

## 4. Regole decisionali ed eccezioni (SE -> ALLORA)
- **SE** [condizione specifica] -> **ALLORA** [azione precisa / chi avvisare].

## 5. Errori tipici da evitare
- Errore frequente -> conseguenza -> come prevenirlo.

## 6. Controllo finale prima di chiudere
- [ ] Verifica 1
- [ ] Verifica 2
```

## Stile di scrittura

- **Verbi d'azione concreti**: scrivi "Apri il foglio Ordini e inserisci il codice articolo", non "Si provvede alla tempestiva registrazione dell'informazione".
- **Un passo, un'azione verificabile**: spezza i paragrafi lunghi in passi brevi che chiunque possa spuntare.
- **Niente burocrazia vuota**: niente introduzioni filosofiche, niente premesse scontate, niente acronimi non spiegati al primo uso.
- **Checklist operativa separata**: se il processo viene ripetuto ogni giorno o ogni settimana, aggiungi in fondo una versione "Checklist rapida (10 righe)" stampabile o usabile dal telefono.
