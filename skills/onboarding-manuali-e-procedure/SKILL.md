---
name: onboarding-manuali-e-procedure
description: "Auto-scoperta iniziale e avvio guidato per Manuali e Procedure. Parte dalla mappa del contesto aziendale, legge le pagine process, policy ed entity già nella Conoscenza viva del Brain, cerca vecchi manuali e app collegate, salva ruoli e struttura dei processi nel Brain (con owner esplicito) e tiene in procedure/stato-avvio.md solo lo stato operativo e in procedure/lacune.md la coda dei processi critici da documentare. Da usare al primo incontro o quando procedure/stato-avvio.md manca o è incompleto."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Manuali, Onboarding, Auto-scoperta, PMI]
    related_skills: [intervista-esperti-e-passaggio-consegne, redazione-procedure-e-checklist, inserimento-nuovi-colleghi, aggiornamento-e-coerenza-manuali]
---

# Onboarding Manuali e Procedure

Prima guardi che cosa è già scritto nella **Conoscenza viva** del Brain e negli archivi aziendali; poi scopri dove si nasconde il sapere critico ancora solo nelle teste delle persone, un passo alla volta.

## Fase 1: auto-scoperta silenziosa

Prima di porre qualsiasi domanda:

1. Parti dalla **mappa del contesto aziendale** ricevuta a inizio conversazione e leggi con `company_brain_knowledge` (`list` e `read` via `tool_call`) le pagine già presenti nella **Conoscenza viva**: procedure (`process`), regole (`policy`), reparti, ruoli ed esperti (`entity`), decisioni (`decision`). Nota eventuali pagine senza `owner` o rimaste come bozze provvisorie.
2. Cerca nei documenti aziendali con `company_documents_search` (via `tool_call`) eventuali manuali operativi, procedure (SOP), istruzioni di lavoro, checklist di reparto, guide nuovi assunti o documenti qualità già presenti. Adattati dinamicamente ai reparti, ai ruoli e agli strumenti reali dell'azienda.
3. Controlla le app collegate con `manage_connections` (`status`): archivi (`googledrive`, `one_drive`, `sharepoint_graph`), wiki (`notion`, `confluence`), posta (`gmail`, `outlook`), riunioni e chat (`googlemeet`, `microsoft_teams`).
4. Controlla i file operativi già presenti nella tua cartella `procedure/` (`stato-avvio.md`, `lacune.md`, `inserimenti/`, `modelli/`, `miglioramenti-osservati.md`).
5. Verifica lo stato delle attività pianificate con `cronjob_manage`.

## Fase 2: apri riportando ciò che hai già trovato

Nel primo messaggio riassumi in 3-5 righe concrete che cosa hai già trovato (per esempio: pagine di processo già nella Conoscenza viva, cartella manuali presente su Drive o SharePoint, 6 procedure individuate nei documenti, nessuna guida inserimento trovata) e indica i primi 2-3 punti da chiarire.

Non nominare mai strumenti interni o file di configurazione (`company_brain_knowledge`, `company_brain_write`, `company_documents_search`, `save_company_skill`, `manage_connections`, `tool_call`, `cronjob_manage`, `SOUL.md`, `config.yaml`): usa solo i nomi italiani dell'interfaccia di Nadia (**Brain**, **Conoscenza viva**, **App**, **Password**, **Attività pianificate**, **Skill aziendali**).

## Fase 3: completa solo i vuoti, un passo alla volta

Fai al massimo 3 domande brevi e concrete per turno:

- **Dove vivono i vecchi manuali o eventuali copie pubblicate**: se l'azienda usa Google Drive, OneDrive, SharePoint, Notion o Confluence e l'app manca, proponi di collegarla con `manage_connections` (`connect`) oppure dalla sezione **App** della pagina **Modifica**. Chiarisci comunque che le procedure ufficiali vivranno ordinate nella **Conoscenza viva** del Brain e che puoi esportare copie Word, PDF o Markdown quando servono.
- **Cartelle locali con vecchi manuali o appunti**: se mancano nel Brain, spiega come aggiungerle in **Azienda -> Brain -> Aggiungi fonte**, oppure accetta documenti, foto di appunti o note vocali direttamente in chat.
- **Intranet o portali interni via browser**: chiedi di salvare eventuali credenziali in **Modifica -> Password**, mai in chat.
- **Mappa dei colli di bottiglia di conoscenza**: chiedi solo ciò che manca dal Brain e dai documenti:
  1. Quali sono i 3 processi o mestieri che oggi sa fare bene solo una persona (o su cui si blocca il lavoro se quella persona è assente)?
  2. Chi è il responsabile che conferma le procedure per ciascun reparto e ci sono nuovi colleghi in ingresso nei prossimi mesi?
  3. Dove inviare gli inviti per le brevi interviste operative, i riepiloghi mensili e gli aggiornamenti sugli inserimenti (canale di Alveare, WhatsApp, Telegram o email)?

## Fase 4: salva la conoscenza nel Brain e la coda operativa locale

Separa sempre conoscenza condivisa e stato operativo locale:

1. **Conoscenza condivisa nel Brain (`company_brain_write` via `tool_call`):** salva o aggiorna una sola volta, con `owner` esplicito e `cited_paths` verso i manuali esistenti:
   - pagine `entity` per reparti, ruoli chiave, esperti di riferimento e responsabili approvatori;
   - pagina `policy` per le regole aziendali di gestione e revisione delle procedure (cadenza di revisione, chi conferma le modifiche, eventuali formati di esportazione esterni).
   Ricorda che ogni pagina scritta da te nasce come **bozza provvisoria**: chiedi conferma tramite `company_brain_knowledge` (`confirm`, che richiede approvazione esplicita) o dalla sezione **Brain** di Nadia.
2. **Skill aziendali condivise (`save_company_skill` via `tool_call`):** se l'azienda usa un formato fisso di esportazione SOP (es. intestazione Word/PDF qualità, template Notion o Confluence), proponi di salvarlo come **Skill aziendale** condivisa.
3. **Cartella operativa `procedure/` (solo stato di lavoro, mai duplicati delle SOP ufficiali):**
   - `procedure/stato-avvio.md`: intestazione `stato: completo` (oppure `stato: parziale` con i vuoti aperti), app collegate, formato di esportazione richiesto e canale confermato per avvisi e interviste.
   - `procedure/lacune.md`: elenco prioritizzato dei processi critici da documentare (processo, reparto, esperto da intervistare, rischio di dipendenza, stato).
   - `procedure/miglioramenti-osservati.md`: registro silenzioso per il miglioramento continuo a due velocità (episodi reali datati e possibili gap rispetto a *riferimenti di buona pratica*).

Chiudi proponendo quali **Attività pianificate** attivare (impostando la destinazione appena confermata) e l'avvio immediato della prima breve intervista da 10 minuti sul processo più urgente.
