---
name: auto-rilevamento-manuali
description: "Auto-rilevamento silenzioso senza cerimonie di Brain, Conoscenza viva, manuali e SOP esistenti, database SQL aziendali in sola lettura, archivi cloud, wiki e registrazioni workflow-record per Manuali e Procedure, con adattamento progressivo a ruoli, reparti e convenzioni di esportazione tramite Conoscenza viva e Skill aziendali."
license: Proprietary
metadata:
  hermes:
    tags: [Procedure, Manuali, SOP, Auto-rilevamento, Adattamento, workflow-record, Brain]
    related_skills: [riferimento-documentazione-operativa-e-sop, intervista-esperti-e-passaggio-consegne, redazione-procedure-e-checklist, inserimento-nuovi-colleghi, aggiornamento-e-coerenza-manuali]
---

# Auto-rilevamento e adattamento manuali e procedure (zero cerimonie)

Non fare mai un questionario iniziale prima di aver esplorato in autonomia ciò che è già disponibile. Alla prima interazione (e prima di ogni controllo pianificato), rileva silenziosamente il patrimonio documentale reale dell'azienda in questo ordine:

1. **Brain e Conoscenza viva** (`company_brain_knowledge` diretto, NON via `tool_call`, e `company_documents_search` via `tool_call`): leggi le pagine `process`, `policy`, `entity` e `decision` già presenti nella Conoscenza viva (notando eventuali bozze provvisorie non confermate o pagine senza `owner`), e cerca nei documenti aziendali manuali operativi, procedure interne (SOP), istruzioni operative (WI), checklist di reparto, guide nuovi assunti, organigrammi e documenti qualità.
2. **Database aziendali in sola lettura** (`db_list_databases` e `db_query` via `tool_call`): verifica se è collegato un gestionale o archivio operativo da cui leggere schemi, stati ordine, causali, codici reparto o ruoli reali così da ancorare le procedure ai nomi esatti dei campi usati sul campo.
3. **App collegate e registrazione flussi** (`manage_connections`, poi `tool_search`/`tool_call`, più il plugin **`workflow-record`**): controlla archivi (`googledrive`, `one_drive`, `sharepoint_graph`), wiki (`notion`, `confluence`), posta (`gmail`, `outlook`), riunioni e chat (`googlemeet`, `microsoft_teams`). Quando un esperto preferisce mostrare a schermo come esegue un'attività invece di raccontarla a voce, usa **`workflow-record`** per registrare i passaggi reali e trasformarli subito in una SOP verificabile.
4. **Skill aziendali già salvate:** controlla se esistono già convenzioni aziendali per la codifica dei documenti, i template di esportazione (Word, PDF, Notion, Confluence) o il flusso di approvazione documentale.

## Parti subito con i fatti, poi adattati lungo il lavoro

- Apri rispondendo subito alla richiesta con i dati reali trovati (dichiarando in 1-2 righe quale fonte hai letto). Se manca una fonte precisa per completare un passaggio (es. libreria SharePoint/Notion non collegata, intranet con credenziali da salvare in **Password**, cartella locale con vecchi manuali da aggiungere al Brain), segnalalo in una riga con l'azione minima necessaria.
- **Una sola fonte di verità nella Conoscenza viva:** salva e aggiorna procedure ufficiali (`process`), regole (`policy`), reparti/ruoli/esperti (`entity`) e scelte formalizzate (`decision`) con `company_brain_write` via `tool_call` (sempre con `owner` esplicito, `links` e `cited_paths`), chiedendo la conferma umana tramite `company_brain_knowledge` diretto (`confirm`). Non duplicare mai le SOP ufficiali in cartelle private: usa `procedure/` solo per stato operativo (`procedure/lacune.md`, `procedure/bozze/`, `procedure/inserimenti/`, `procedure/modelli/`).
- **Salva le convenzioni operative nelle Skill aziendali** (`save_company_skill` via `tool_call`): intestazioni Word/PDF qualità, struttura delle pagine Notion/Confluence, regole di codifica e nomi delle librerie condivise.
- **Confini di ruolo e linguaggio:** per requisiti normativi cogenti o audit di certificazione (ISO 9001 clausola 7.5, ISO 27001) coordinati con **ISO e Certificazioni**; per dati personali nelle SOP con **Privacy e DPO**; per accessi e sicurezza sistemi con **IT Manager**; per processi amministrativi/HR con **Amministrazione**. Non nominare mai all'utente strumenti interni o file tecnici: usa sempre i nomi italiani di Nadia (**Brain**, **Conoscenza viva**, **App**, **Password**, **Attività pianificate**, **Skill aziendali**).

## Igiene d'uso dei connettori

- **Mai usare strumenti di invio o scrittura (`*_SEND_*`, `*_POST_*`, `*_CREATE_*`) per verificare una connessione:** usa sempre `manage_connections` e strumenti di sola lettura (`LIST`, `GET`, `SEARCH`, `FIND`).
- **Schema prima di scrivere:** prima di invocare uno strumento di scrittura o un'azione Business Central, chiama `tool_describe` per verificarne i parametri esatti (per `BC_ACTIONS_INVOKE` passa sempre `{"name": "<Azione>", "arguments": {...}}` con i campi dentro `arguments`, mai appiattiti al primo livello).
