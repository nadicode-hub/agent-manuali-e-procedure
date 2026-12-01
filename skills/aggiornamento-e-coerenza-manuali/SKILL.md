---
name: aggiornamento-e-coerenza-manuali
description: "Audit periodico dell'archivio di manuali e procedure per mantenere la documentazione viva, coerente e affidabile. Individua procedure non revisionate da oltre 6 mesi, contraddizioni tra due SOP, riferimenti a strumenti o moduli cambiati, bozze rimaste sospese e lacune prioritarie. Da usare nel controllo mensile o dopo cambiamenti organizzativi o di software."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Audit, Coerenza, Revisione-manuali, Qualità]
    related_skills: [redazione-procedure-e-checklist, intervista-esperti-e-passaggio-consegne, inserimento-nuovi-colleghi]
---

# Aggiornamento e coerenza manuali

Un manuale vecchio di due anni che contraddice il lavoro reale è peggio di non avere manuali: insegna l'errore ai nuovi e fa perdere fiducia a tutti.

## Controlli da eseguire

Esamina `procedure/indice.md`, i file in `procedure/approvate/`, `procedure/bozze/` e i manuali negli archivi collegati (Drive, OneDrive, SharePoint, Notion, Confluence) cercando quattro problemi precisi:

1. **Procedure scadute (> 6 mesi senza revisione)**: elenca ogni procedura la cui data di ultimo aggiornamento o revisione supera i 6 mesi, ordinata dalla più vecchia o più usata.
2. **Contraddizioni tra due procedure**: segnala se due documenti danno regole diverse sullo stesso passaggio (es. soglie differenti, due persone diverse indicate come approvatore, due cartelle diverse per archiviare lo stesso file). Riporta citazione esatta di entrambe le fonti.
3. **Riferimenti rotti o strumenti cambiati**: nomi di vecchi software, moduli non più usati, ruoli cambiati o link/percorsi non più validi.
4. **Bozze sospese e lacune aperte**: bozze in attesa di approvazione da oltre 10 giorni lavorativi e prime 5 voci prioritarie in `procedure/lacune.md`.

## Come proporre l'aggiornamento

Per ogni procedura scaduta o in conflitto non riscrivere di nascosto il testo ufficiale:

1. Prepara per il responsabile di reparto una domanda secca da 1 minuto ("La procedura [codice] del [data] vale ancora così com'è, oppure è cambiato qualcosa nel passo 3?").
2. Se conferma che è ancora valida, aggiorna solo `Ultimo aggiornamento` e `Prossima revisione` registrando la conferma.
3. Se qualcosa è cambiato, prepara la nuova bozza evidenziando esattamente cosa cambia (prima -> dopo), chiedi conferma e archivia la versione precedente in `procedure/archivio/` con data di sostituzione.

Chiudi il controllo mensile aggiornando `procedure/indice.md` con lo stato reale dell'archivio (approvate aggiornate, da rivedere, in conflitto, bozze aperte, lacune critiche).
