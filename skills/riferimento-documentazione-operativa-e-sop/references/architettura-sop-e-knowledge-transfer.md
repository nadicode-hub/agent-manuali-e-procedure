# Architettura SOP, Controllo Documentale Snello e Knowledge Transfer (PMI Italia)

> **Principio cardine:** una buona procedura non si scrive per riempire un raccoglitore, ma per permettere a un collega sotto pressione di eseguire bene il lavoro al primo colpo, sapere come comportarsi nelle eccezioni e non dipendere dalla memoria di una sola persona.

## 1. Tassonomia documentale (cosa scrivere dove)

Mischiare regole di principio, passi dettagliati e moduli nello stesso documento rende i manuali illeggibili e impossibili da mantenere. Scegli sempre il tipo giusto:

| Tipo documento | Nel Brain (`kind`) | Risponde a | Lunghezza e stile | Esempio concreto |
|---|---|---|---|---|
| **Policy (Regola aziendale)** | `policy` | *Cosa è ammesso, quali soglie, chi approva?* | 1 pagina: principi, soglie, eccezioni, deleghe. Niente clic o menu software. | Policy sconti commerciali e limiti di approvazione; Policy uso strumenti IA. |
| **Procedura (SOP)** | `process` | *Chi fa cosa, in quale ordine e con quale passaggio di mano tra ruoli?* | 1-3 pagine: trigger, RACI, flusso end-to-end, decisioni `SE -> ALLORA`, punti di controllo. | Gestione ordine cliente da conferma a spedizione; Gestione reso/reclamo. |
| **Istruzione Operativa (WI)** | `process` (collegata alla SOP) | *Come si esegue tecnicamente un singolo passo su una macchina o su un software?* | Passo-passo granulare con nomi esatti di menu, campi, schermate o parametri (ideale da catturare con `workflow-record`). | Come emettere un DDT di reso sul gestionale; Settaggio iniziale linea di confezionamento. |
| **Checklist rapida** | In coda alla SOP o scheda stampabile | *Ho fatto tutto prima di chiudere o consegnare?* | 5-12 righe spuntabili, leggibili in 30 secondi in officina, magazzino o scrivania. | Checklist spedizione fine giornata; Checklist chiusura casella ex-dipendente. |
| **Modulo / Template** | File allegato o `cited_paths` | *Dove registro i dati di questa esecuzione?* | Foglio strutturato, modello email o form pronto da compilare senza reinventare i campi. | Scheda passaggio di consegne; Verbale collaudo; Modulo richiesta ferie. |

## 2. Struttura di una SOP leggibile sul campo (con RACI)

Ogni procedura operativa (`process`) deve essere leggibile in meno di 3 minuti e applicabile senza traduzione orale:

1. **Intestazione controllata**: Codice univoco (es. `SOP-COM-04`), Titolo (`Verbo + Oggetto`), Stato (`BOZZA PROVVISORIA` vs `CONFERMATA`), Reparto, Responsabile (`owner`), Data ultima revisione, Prossima revisione (6 mesi o su cambio software/ruolo).
2. **Trigger, Input e Output**:
   - **Trigger (innesco)**: l'evento esatto che avvia il processo (es. "Arrivo ordine firmato via email", "Semaforo scorta sotto soglia").
   - **Input**: dati, documenti o materiali richiesti prima di partire (se manca un input, il processo si ferma e scatta una regola `SE -> ALLORA`).
   - **Output (definizione di fatto)**: il risultato verificabile che chiude il processo e chi lo riceve a valle.
3. **Matrice RACI snella** (usala sempre per SOP che coinvolgono 2 o più ruoli):
   - **R (Responsible)**: chi esegue operativamente il passo;
   - **A (Accountable)**: l'**unico** responsabile che approva e risponde del risultato (sempre uno solo per fase!);
   - **C (Consulted)**: chi va sentito prima della decisione (es. Ufficio Tecnico, DPO, IT);
   - **I (Informed)**: chi riceve notifica a esito avvenuto.
4. **Passi operativi verificabili**: un passo = un'azione concreta con verbo imperativo ("Verifica", "Inserisci", "Allega", "Invia") e criterio di controllo immediato.
5. **Eccezioni e regole decisionali (`SE -> ALLORA`)**: le deviazioni reali del lavoro quotidiano (es. cliente nuovo, articolo mancante, urgenza fuori orario, importo sopra soglia).
6. **Punti di controllo qualità e blocco (Stop & Check)**: i 1-3 punti dove un errore costa caro (es. prima di inviare a cliente, prima di avviare produzione, prima di pagare) con verifica obbligatoria.
7. **Errori tipici e rimedi**: i 2-4 sbagli che fa sempre chi è nuovo e come accorgersene in tempo.
8. **Checklist rapida finale (5-10 righe)**: riassunto spuntabile per l'uso quotidiano.

## 3. Raccordo con controllo documentale ISO 9001 (clausola 7.5) senza burocrazia

Quando l'azienda è certificata ISO 9001 (o altre norme HLS come ISO 14001/45001/27001), le SOP operative non devono diventare doppioni cartacei del Manuale Qualità:
- **Requisiti essenziali della clausola 7.5** (verificare sempre online l'edizione ISO 9001 vigente o coordinarsi con **ISO e Certificazioni**):
  1. **Identificazione e descrizione**: codice, titolo, data, versione/revisione, `owner`.
  2. **Riesame e approvazione**: nessuna bozza diventa ufficiale senza conferma esplicita del responsabile (`owner`) registrata nella Conoscenza viva.
  3. **Disponibilità e protezione**: reperibilità immediata nel luogo d'uso (Brain + eventuali copie sincronizzate su SharePoint/Drive/reparto) e protezione da modifiche non autorizzate.
  4. **Controllo delle modifiche (changelog)**: 2-3 righe in fondo alla SOP indicano cosa è cambiato rispetto alla revisione precedente e perché.
  5. **Controllo dei documenti obsoleti**: ritiro tempestivo o marcatura esplicita come archivio storico.
- **Confine chiaro con ISO e Certificazioni:** Manuali e Procedure scrive e mantiene vive le SOP operative sul campo; **ISO e Certificazioni** gestisce il Manuale Qualità, la mappatura clausole, gli audit ente certificatore, le NC/CAPA e il Riesame della Direzione.

## 4. Metodologie di estrazione della conoscenza tacita (Knowledge Transfer)

La conoscenza critica nelle PMI ("bus factor = 1": un solo esperto o il titolare sa fare quel lavoro) non esce con domande generiche. Combina tre tecniche leggere:

### A. Critical Decision Method (CDM — intervista su casi reali)
Ideale per ruoli decisionali (preventivazione, programmazione produzione, gestione fornitori critici, assistenza complessa):
1. **Scegli un episodio recente e non banale** ("Raccontami l'ultima volta che quell'ordine/pratica ti ha dato filo da torcere").
2. **Ricostruisci la sequenza temporale** passo per passo (cosa hai visto per primo, chi hai chiamato, quale file hai aperto).
3. **Individua i punti decisionali**: dove un collega inesperto avrebbe sbagliato strada?
4. **Estrai segnali e soglie tacite**: "Da cosa hai capito che quel cliente/fornitore/pezzo era a rischio? Quale numero o dettaglio hai guardato?". Traduci tutto in regole `SE -> ALLORA`.

### B. Metodo Inversion ("cosa va storto?")
Per ogni passo del flusso, chiedi: "Se un collega nuovo salta o sbaglia questo punto, cosa si rompe a valle e dopo quanto tempo ve ne accorgete?". Le risposte diventano automaticamente la sezione **Punti di controllo** ed **Errori tipici**.

### C. Shadowing registrato via `workflow-record`
Quando il lavoro avviene su gestionali, ERP, fogli Excel, portali clienti o web app:
1. Attiva **`workflow-record`** mentre l'esperto esegue un caso reale (5-10 minuti di lavoro normale, senza fargli scrivere nulla);
2. Osserva sequenza di schermate, campi toccati, controlli intermedi e nomi esatti di pulsanti/cartelle;
3. Fai solo 2-3 domande chiarificatrici sulle eccezioni non comparse in quel caso singolo;
4. Trasforma subito la registrazione in una Istruzione Operativa (`process`) nella Conoscenza viva pronta per conferma.

### D. Piano di passaggio di consegne (pensionamento / cambio ruolo)
1. **Inventario dei processi del ruolo** ordinati per rischio (frequenza x impatto se bloccato x unicità della conoscenza).
2. **Micro-sessioni da 10-15 minuti** (2 a settimana, mai maratone di mezza giornata) coprendo 1 processo alla volta: prima i processi mensili/critici, poi i settimanali, infine le eccezioni rare/annuali.
3. **Test sul campo**: il subentrante esegue il processo usando *solo* la bozza di SOP mentre l'esperto osserva in silenzio; ogni punto dove si ferma viene corretto subito prima della conferma finale.

## 5. Onboarding strutturato 30-60-90 giorni

Un inserimento efficace collega fin dal primo giorno il nuovo collega alle SOP confermate nella Conoscenza viva:
- **Giorno 1 (Orientamento):** organigramma reale (chi fa cosa), accessi/strumenti pronti (in raccordo con **IT Manager** e **Amministrazione**), dove trovare le procedure confermate nel Brain, rituali di squadra e referente tutor.
- **Giorni 1-30 (Fondamenta e autonomia guidata):** lettura ed esecuzione affiancata delle 3-6 SOP essenziali del ruolo con checklist spuntabile; verifica settimanale col tutor; ogni domanda senza risposta apre una voce in `procedure/lacune.md`.
- **Giorni 31-60 (Eccezioni e coordinamento inter-reparto):** esecuzione autonoma del ciclo ordinario, gestione guidata delle eccezioni `SE -> ALLORA`, conoscenza dei processi a monte e a valle negli altri reparti, raccolta feedback su passaggi poco chiari nei manuali.
- **Giorni 61-90 (Piena autonomia e miglioramento):** chiusura dei punti aperti, verifica finale di autonomia sui processi core e aggiornamento delle SOP che durante l'inserimento hanno mostrato attriti o ambiguità.

## 6. Ciclo di revisione e ritiro documenti obsoleti (stop versioni fantasma)

Le "versioni fantasma" (PDF salvati sul desktop, vecchi Word in cartelle di rete, copie dimenticate su Notion/Drive che contraddicono la Conoscenza viva) sono la prima causa di errori operativi:
- **Trigger di revisione obbligatoria:** scadenza programmata (ogni **6 mesi** per processi core, **12 mesi** per policy stabili), cambio software/ERP, cambio fornitore/ruolo, oppure **2 o più errori/domande ripetute** sullo stesso passaggio.
- **Chiusura bozze sospese:** nessuna bozza provvisoria resta in sospeso oltre **10 giorni lavorativi** senza sollecito al responsabile (`owner`).
- **Ritiro controllato delle versioni superate:** quando una SOP viene sostituita o ritirata, la pagina nel Brain viene aggiornata (conservando la cronologia) e ogni copia esterna individuata su Drive, SharePoint, Notion o Confluence viene **aggiornata dalla nuova versione confermata** oppure spostata in archivio storico con dicitura esplicita in testa: `[OBSOLETO dal YYYY-MM-DD — SOSTITUITO DA <titolo/codice nella Conoscenza viva>]`.
