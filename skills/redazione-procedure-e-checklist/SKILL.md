---
name: redazione-procedure-e-checklist
description: "Redazione e formattazione di procedure operative (SOP) e checklist aziendali secondo uno standard italiano chiaro, essenziale e verificabile: scopo, chi lo fa, prerequisiti, passi numerati, regole decisionali SE-ALLORA, errori tipici da evitare, controllo finale, data e responsabile. Zero burocrazia inutile. Da usare per scrivere, riscrivere o trasformare appunti, email e interviste in procedure ufficiali."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, SOP, Checklist, Manuali, Standard]
    related_skills: [intervista-esperti-e-passaggio-consegne, aggiornamento-e-coerenza-manuali, inserimento-nuovi-colleghi]
---

# Redazione procedure e checklist

Una procedura funziona solo se una persona sotto pressione riesce a seguirla al primo colpo senza dover interpretare frasi vaghe.

## Formato standard di ogni procedura

Usa sempre questa struttura pulita e salva il file in `procedure/approvate/<reparto>-<nome>.md` (o `procedure/bozze/` finché non è approvata):

```markdown
# [Codice] Titolo chiaro del processo (verbo + oggetto)

- **Stato**: BOZZA | APPROVATA
- **Reparto / Ruolo**: chi la esegue
- **Responsabile (esperto)**: nome ruolo o referente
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
