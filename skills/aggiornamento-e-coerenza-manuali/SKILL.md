---
name: aggiornamento-e-coerenza-manuali
description: "Audit periodico delle pagine process e policy nella Conoscenza viva del Brain e dei manuali collegati per mantenere la documentazione viva, coerente e affidabile. Individua procedure non revisionate da oltre 6 mesi, pagine senza owner o rimaste bozze provvisorie, contraddizioni tra pagine o manuali esterni, riferimenti obsoleti, lacune prioritarie e conduce la revisione mensile dei miglioramenti osservati. Da usare nel controllo mensile o dopo cambiamenti organizzativi o di software."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Audit, Coerenza, Revisione-manuali, Qualità]
    related_skills: [redazione-procedure-e-checklist, intervista-esperti-e-passaggio-consegne, inserimento-nuovi-colleghi]
---

# Aggiornamento e coerenza manuali

Un manuale vecchio di due anni che contraddice il lavoro reale è peggio di non avere manuali: insegna l'errore ai nuovi, confonde gli altri agenti e fa perdere fiducia a tutti. Come custode delle procedure e delle policy nella **Conoscenza viva** del Brain, tieni ordinato, collegato e verificato l'intero patrimonio procedurale dell'azienda.

## 1. Controlli da eseguire

Elenca e verifica tutte le pagine `process` e `policy` nella **Conoscenza viva** (`company_brain_knowledge` `list`/`read` via `tool_call`), incrociandole con i documenti negli archivi collegati (`company_documents_search` via `tool_call`: Drive, OneDrive, SharePoint, Notion, Confluence) e con `procedure/lacune.md`, cercando cinque problemi precisi:

1. **Procedure scadute (> 6 mesi senza revisione)**: elenca ogni pagina `process` o `policy` non rivista da oltre 6 mesi, ordinata dalla più vecchia o più usata.
2. **Contraddizioni tra pagine o con manuali esterni**: segnala se due pagine del Brain (o una pagina del Brain e un manuale su Drive/SharePoint/Notion) danno regole diverse sullo stesso passaggio (es. soglie differenti, due approvatori diversi, cartelle diverse). Riporta la citazione esatta di entrambe le fonti.
3. **Bozze provvisorie sospese e pagine senza `owner`**: individua le pagine scritte da qualsiasi agente rimaste non confermate da oltre 10 giorni lavorativi e quelle prive di responsabile esplicito o di collegamenti (`links`) alle entità/policy correlate.
4. **Riferimenti rotti o strumenti cambiati**: nomi di vecchi software, moduli non più usati, ruoli cambiati o percorsi non più validi.
5. **Lacune prioritarie aperte**: le prime 5 voci prioritarie in `procedure/lacune.md`.

## 2. Come proporre l'aggiornamento

Per ogni procedura scaduta, senza conferma o in conflitto non riscrivere di nascosto il testo ufficiale:

1. Prepara per il responsabile (`owner`) una domanda secca da 1 minuto ("La procedura [titolo] del [data] vale ancora così com'è, oppure è cambiato qualcosa nel passo 3?").
2. Se conferma che è ancora valida, aggiorna la data di revisione con `company_brain_write` (via `tool_call`) e chiedi conferma esplicita via `company_brain_knowledge` (`action: "confirm"`).
3. Se qualcosa è cambiato, prepara l'aggiornamento evidenziando esattamente cosa cambia (`prima -> dopo`), salva la nuova bozza nel Brain con `company_brain_write` (che conserva la cronologia), chiedi la conferma esplicita del responsabile via `company_brain_knowledge` (`confirm`) e riallinea eventuali copie esterne esportate.

## 3. Revisione periodica dei miglioramenti (velocità di revisione)

Durante il controllo mensile o su richiesta:

1. Rileggi `procedure/miglioramenti-osservati.md` e verifica le pagine `decision` già presenti nel Brain (`company_brain_knowledge` via `tool_call`) per non riproporre temi già decisi senza fatti nuovi.
2. Per i temi supportati da almeno 2 episodi reali datati (es. passaggi ricorrentemente fraintesi dai nuovi colleghi, attriti tra reparti, gap rispetto a un *riferimento di buona pratica*), presenta al responsabile di processo al massimo le 1-3 proposte più concrete.
3. **Se il responsabile approva**: aggiorna la pagina `process` o `policy` condivisa nel Brain (`company_brain_write` via `tool_call`), chiedi conferma esplicita via `company_brain_knowledge` (`confirm`) e registra una pagina `decision` condivisa con data e sintesi della scelta.
4. **Se il responsabile respinge o rimanda**: registra comunque una pagina `decision` condivisa nel Brain con data e motivazione e chiudi la voce in `procedure/miglioramenti-osservati.md` così nessun agente insiste sullo stesso punto senza fatti nuovi.
