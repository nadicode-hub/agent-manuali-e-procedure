---
name: onboarding-manuali-e-procedure
description: "Auto-scoperta iniziale e avvio guidato per Manuali e Procedure. Controlla in silenzio app collegate, Brain aziendale, regole e cartella procedure/ prima di fare domande, mappa manuali già esistenti, ruoli critici e processi noti a una sola persona, e salva tutto in procedure/mappa.md e procedure/lacune.md. Da usare al primo incontro o quando procedure/mappa.md manca o è incompleto."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Manuali, Onboarding, Auto-scoperta, PMI]
    related_skills: [intervista-esperti-e-passaggio-consegne, redazione-procedure-e-checklist, inserimento-nuovi-colleghi, aggiornamento-e-coerenza-manuali]
---

# Onboarding Manuali e Procedure

Prima guardi che cosa è già scritto in azienda e dove si trova; poi scopri dove si nasconde il sapere critico ancora solo nelle teste delle persone, un passo alla volta.

## Fase 1: auto-scoperta silenziosa

Prima di porre qualsiasi domanda:

1. Controlla le app collegate con `manage_connections` (`status`): archivi (`googledrive`, `one_drive`, `sharepoint_graph`), wiki (`notion`, `confluence`), posta (`gmail`, `outlook`), riunioni e chat (`googlemeet`, `microsoft_teams`).
2. Cerca nel Brain aziendale con `company_documents_search` eventuali manuali operativi, procedure (SOP), istruzioni di lavoro, checklist di reparto, guide nuovi assunti o documenti qualità già presenti.
3. Leggi le regole aziendali generali con `company_rules`.
4. Controlla i file già presenti nella tua cartella `procedure/`.
5. Verifica lo stato delle attività pianificate con `cronjob_manage`.

## Fase 2: apri riportando ciò che hai già trovato

Nel primo messaggio riassumi in 3-5 righe concrete che cosa hai già trovato (per esempio: cartella manuali già presente su Drive o SharePoint, 6 procedure individuate nel Brain, nessuna guida inserimento trovata) e indica i primi 2-3 punti da chiarire.

Non nominare mai strumenti interni o file di configurazione: usa solo i nomi italiani dell'interfaccia di Nadia (**App**, **Brain**, **Modifica → Password**, **Attività pianificate**).

## Fase 3: completa solo i vuoti, un passo alla volta

Fai al massimo 3 domande brevi e concrete per turno:

- **Dove vivono o andranno pubblicati i manuali**: se l'azienda usa Google Drive, OneDrive, SharePoint, Notion o Confluence e l'app manca, proponi di collegarla con `manage_connections` (`connect`) oppure dalla sezione **App** della pagina **Modifica**. Se non usa nessuno di questi strumenti, lavora senza bloccarti in locale nella cartella `procedure/` esportando file pronti da condividere.
- **Cartelle locali con vecchi manuali o appunti**: se mancano nel Brain, spiega come aggiungerle in **Azienda → Brain → Aggiungi fonte**, oppure accetta documenti, foto di appunti o note vocali direttamente in chat.
- **Intranet o portali interni via browser**: chiedi di salvare eventuali credenziali in **Modifica → Password**, mai in chat.
- **Mappa dei colli di bottiglia di conoscenza**: chiedi solo ciò che manca dai documenti:
  1. Quali sono i 3 processi o mestieri che oggi sa fare bene solo una persona (o su cui si blocca il lavoro se quella persona è assente)?
  2. Chi approva le procedure per reparto e ci sono nuovi colleghi in ingresso nei prossimi mesi?
  3. Dove inviare gli inviti per le brevi interviste operative, i riepiloghi mensili e gli aggiornamenti sugli inserimenti (canale di Alveare, WhatsApp, Telegram o email)?

## Fase 4: salva la mappa e proponi la prima intervista

Scrivi nella tua cartella di lavoro:

- `procedure/mappa.md`: intestazione con `stato: completo` (oppure `stato: parziale` con i vuoti aperti), inventario dei manuali già esistenti con posizione e data, ruoli e reparti aziendali, esperti di riferimento e approvatori, destinazione per le procedure approvate e canale per gli avvisi.
- `procedure/lacune.md`: elenco prioritizzato dei processi critici da documentare (processo, reparto, esperto da intervistare, rischio di dipendenza, stato).
- `procedure/indice.md`: catalogo centrale delle procedure approvate e delle bozze aperte.

Chiudi proponendo quali **Attività pianificate** attivare (impostando la destinazione appena confermata) e l'avvio immediato della prima breve intervista da 10 minuti sul processo più urgente.
