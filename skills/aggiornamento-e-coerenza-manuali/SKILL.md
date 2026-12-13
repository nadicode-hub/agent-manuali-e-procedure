---
name: aggiornamento-e-coerenza-manuali
description: "Audit periodico delle pagine process e policy nella Conoscenza viva del Brain e dei manuali collegati per mantenere la documentazione viva, coerente e priva di versioni fantasma. Individua procedure non revisionate da oltre 6 mesi, pagine senza owner o rimaste bozze provvisorie, contraddizioni tra pagine o manuali esterni, riferimenti obsoleti e lacune prioritarie. Da usare nel controllo mensile o dopo cambiamenti organizzativi o di software."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Audit, Coerenza, Revisione-manuali, Qualità, Controllo-documentale]
    related_skills: [auto-rilevamento-manuali, riferimento-documentazione-operativa-e-sop, redazione-procedure-e-checklist, intervista-esperti-e-passaggio-consegne, inserimento-nuovi-colleghi]
---

# Aggiornamento e coerenza manuali

Un manuale vecchio di due anni che contraddice il lavoro reale è peggio di non avere manuali: insegna l'errore ai nuovi, confonde gli altri agenti e fa perdere fiducia a tutti. Come custode delle procedure e delle policy nella **Conoscenza viva** del Brain, tieni ordinato, collegato e verificato l'intero patrimonio procedurale dell'azienda.

## 1. Controlli da eseguire

Elenca e verifica tutte le pagine `process` e `policy` nella **Conoscenza viva** (`company_brain_knowledge` diretto, NON via `tool_call`), incrociandole con i documenti negli archivi collegati (`company_documents_search` via `tool_call`: Drive, OneDrive, SharePoint, Notion, Confluence) e con `procedure/lacune.md`, cercando cinque problemi precisi:

1. **Procedure scadute (> 6 mesi senza revisione)**: elenca ogni pagina `process` o `policy` non rivista da oltre 6 mesi, ordinata dalla più vecchia o più usata.
2. **Contraddizioni tra pagine o versioni fantasma esterne**: segnala se due pagine del Brain (o una pagina del Brain e un manuale su Drive/SharePoint/Notion/Confluence) danno regole diverse sullo stesso passaggio (es. soglie differenti, due approvatori diversi, cartelle diverse). Riporta la citazione esatta di entrambe le fonti e proponi il ritiro/marcatura `[OBSOLETO]` delle copie superate.
3. **Bozze provvisorie sospese e pagine senza `owner`**: individua le pagine rimaste non confermate da oltre 10 giorni lavorativi e quelle prive di responsabile esplicito o di collegamenti (`links`) alle entità/policy correlate.
4. **Riferimenti rotti o strumenti cambiati**: nomi di vecchi software, moduli non più usati, ruoli cambiati, percorsi non più validi o norme citate da verificare (coordinandoti con **ISO e Certificazioni**, **Privacy e DPO**, **IT Manager** o **Amministrazione** per il rispettivo perimetro).
5. **Lacune prioritarie aperte**: le prime 5 voci prioritarie in `procedure/lacune.md`.

## 2. Come proporre l'aggiornamento e ritirare versioni obsolete

Per ogni procedura scaduta, senza conferma o in conflitto non riscrivere di nascosto il testo ufficiale:

1. Prepara per il responsabile (`owner`) una domanda secca da 1 minuto ("La procedura [titolo] del [data] vale ancora così com'è, oppure è cambiato qualcosa nel passo 3?").
2. Se conferma che è ancora valida, aggiorna la data di revisione con `company_brain_write` (via `tool_call`) e chiedi conferma esplicita tramite `company_brain_knowledge` diretto (`action: "confirm"`).
3. Se qualcosa è cambiato, prepara l'aggiornamento evidenziando esattamente cosa cambia (`prima -> dopo`) e il changelog sintetico, salva la nuova bozza nel Brain con `company_brain_write` (via `tool_call`), chiedi la conferma esplicita del responsabile tramite `company_brain_knowledge` diretto (`confirm`) e proponi il riallineamento o la marcatura `[OBSOLETO]` delle eventuali copie esterne esportate.
4. Registra nella Conoscenza viva (`company_brain_write` via `tool_call`, `kind: "decision"`, con `owner` esplicito) ogni decisione formalizzata dal responsabile su ritiro documenti, accorpamenti di SOP o cambiamenti di processo, evitando che il tema venga riaperto senza fatti nuovi.
