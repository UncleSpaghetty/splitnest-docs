# Analisi funzionale — SplitNest

## 1. Obiettivo del prodotto

**SplitNest** è un'app mobile che ha l'obiettivo di aiutare gruppi di coinquilini a gestire in modo semplice, trasparente e condiviso le spese della casa.

Il problema principale da risolvere è:

> Sapere chi ha pagato cosa, chi deve soldi a chi, quali spese sono già state saldate e quali pagamenti ricorrenti devono ancora essere gestiti.

L'app sarà disponibile per:

- Android
- iOS

Il modello di business previsto è:

- piano gratuito con pubblicità;
- piano premium con funzionalità aggiuntive tramite paywall.

---

## 2. Target utenti

### Utenti principali

L'app è pensata per:

- studenti universitari fuori sede;
- lavoratori che vivono in appartamenti condivisi;
- coppie o piccoli gruppi che dividono spese domestiche;
- coinquilini temporanei;
- gruppi Erasmus;
- trasfertisti;
- case condivise tra amici.

### Bisogni principali

Gli utenti vogliono:

- inserire velocemente una spesa;
- sapere quanto devono pagare;
- evitare discussioni sui debiti;
- tracciare bollette, affitto e spese comuni;
- allegare prove di pagamento o scontrini;
- ricevere promemoria per pagamenti ricorrenti;
- avere una visione chiara della situazione economica della casa.

---

## 3. Concetto centrale dell'app

Il concetto centrale dell'app è la **casa condivisa**.

Ogni utente può:

- creare una casa;
- invitare altri membri;
- partecipare a una o più case;
- aggiungere spese;
- visualizzare saldi;
- segnare rimborsi;
- consultare storico e report;
- gestire pagamenti ricorrenti;
- usare liste condivise.

Esempio:

```text
Casa: Appartamento Via Roma

Membri:
- Alessio
- Marco
- Giulia

Spese:
- Affitto: 900€
- Internet: 30€
- Spesa supermercato: 75€
- Bolletta luce: 120€

L'app calcola automaticamente:
- chi ha anticipato soldi;
- chi deve rimborsare;
- quanto deve pagare ciascuno;
- quali spese sono già saldate.
```

---

## 4. Funzionalità principali

## 4.1 Autenticazione e gestione account

### Obiettivo

Permettere agli utenti di accedere in modo semplice e sicuro.

### Funzionalità

- Login con Google.
- Login con Apple per iOS.
- Logout.
- Eliminazione account.
- Modifica dati profilo.
- Avatar utente.
- Nome visibile agli altri membri.
- Email verificata.
- Gestione sessione.

### Priorità

Alta.

---

## 4.2 Gestione casa condivisa

### Obiettivo

Consentire agli utenti di creare uno spazio condiviso per la gestione delle spese.

### Funzionalità

- Creazione nuova casa.
- Modifica nome casa.
- Impostazione valuta.
- Invito membri tramite link.
- Invito membri tramite codice.
- Visualizzazione membri.
- Rimozione membro.
- Abbandono casa.
- Ruoli base:
  - admin;
  - membro.

### Ruoli

| Ruolo | Permessi |
|---|---|
| Admin | Gestisce casa, membri, impostazioni, eliminazione casa |
| Membro | Aggiunge spese, modifica proprie spese, vede saldi e lista membri |

---

## 4.3 Gestione spese

### Obiettivo

Permettere ai membri della casa di registrare costi condivisi.

### Funzionalità

- Aggiunta spesa.
- Modifica spesa.
- Eliminazione spesa.
- Titolo spesa.
- Importo.
- Data.
- Categoria.
- Utente che ha pagato.
- Membri coinvolti nella divisione.
- Note.
- Allegato immagine.
- Stato della spesa.

### Categorie iniziali suggerite

- Affitto.
- Bollette.
- Internet.
- Spesa alimentare.
- Pulizie.
- Manutenzione.
- Arredamento.
- Abbonamenti.
- Altro.

---

## 4.4 Divisione delle spese

### Obiettivo

Consentire una gestione flessibile della suddivisione dei costi.

### Modalità di divisione

| Modalità | Descrizione | Priorità |
|---|---|---|
| Divisione uguale | Tutti pagano la stessa quota | Altissima |
| Esclusione membri | Alcuni coinquilini non partecipano alla spesa | Alta |
| Quote personalizzate | Ogni membro ha un importo specifico | Alta |
| Percentuali | Ogni membro paga una percentuale | Media |
| Peso personalizzato | Es. una persona paga doppia quota | Bassa |

---

## 4.5 Saldi e rimborsi

### Obiettivo

Mostrare in modo chiaro chi deve soldi a chi.

### Funzionalità

- Visualizzazione saldo personale.
- Visualizzazione saldo della casa.
- Calcolo dei debiti tra membri.
- Suggerimento rimborsi.
- Segna rimborso come pagato.
- Storico rimborsi.
- Stato rimborso:
  - da pagare;
  - pagato;
  - annullato.

---

## 4.6 Pagamenti periodici

### Obiettivo

Gestire automaticamente spese ricorrenti come affitto, bollette e abbonamenti.

### Funzionalità

- Creazione pagamento ricorrente.
- Frequenza:
  - settimanale;
  - mensile;
  - bimestrale;
  - trimestrale;
  - annuale;
  - personalizzata.
- Importo fisso.
- Importo modificabile a ogni ricorrenza.
- Prossima data prevista.
- Notifica prima della scadenza.
- Generazione automatica della spesa.
- Pausa ricorrenza.
- Eliminazione ricorrenza.

---

## 4.7 Allegati e immagini

### Obiettivo

Consentire agli utenti di associare prove di pagamento alle spese.

### Funzionalità

- Upload immagine da galleria.
- Scatto foto da fotocamera.
- Visualizzazione allegato.
- Eliminazione allegato.
- Compressione immagine.
- Limiti nel piano gratuito.
- Upload illimitato nel piano premium.

---

## 4.8 Lista condivisa / todo list

### Obiettivo

Aggiungere una funzionalità leggera per la collaborazione domestica.

### Funzionalità

- Creazione elemento lista.
- Modifica elemento.
- Eliminazione elemento.
- Segna come completato.
- Assegnazione a un membro.
- Scadenza opzionale.
- Lista visibile a tutti i membri della casa.

---

## 4.9 Commenti sulle spese

### Obiettivo

Permettere comunicazione contestuale senza sviluppare subito una chat completa.

### Funzionalità

- Commento sotto una spesa.
- Visualizzazione commenti.
- Eliminazione proprio commento.
- Notifica ai membri coinvolti.
- Storico discussione sulla singola spesa.

---

## 4.10 Chat incorporata

### Obiettivo

Consentire ai membri della casa di comunicare direttamente nell'app.

### Priorità

Bassa nella prima fase.

### Funzionalità eventuali

- Chat della casa.
- Messaggi testuali.
- Notifiche push.
- Storico messaggi.
- Eliminazione messaggi.
- Moderazione base.

### Nota funzionale

La chat aumenta molto la complessità tecnica e probabilmente ha meno valore rispetto a WhatsApp o Telegram.  
Meglio introdurla solo dopo aver validato l'utilizzo reale dell'app.

---

## 4.11 Notifiche

### Obiettivo

Ricordare agli utenti attività importanti.

### Funzionalità

- Reminder pagamento ricorrente.
- Reminder rimborso non saldato.
- Notifica nuova spesa.
- Notifica modifica spesa.
- Notifica commento.
- Notifica invito casa.
- Notifica task assegnato.

---

## 4.12 Report e statistiche

### Obiettivo

Dare agli utenti una visione chiara dell'andamento economico della casa.

### Funzionalità base

- Totale speso nel mese.
- Spese per categoria.
- Spese per membro.
- Storico mensile.
- Filtri per data.
- Filtri per categoria.
- Filtri per utente.

### Funzionalità premium

- Report avanzati.
- Grafici.
- Export PDF.
- Export CSV.
- Confronto tra mesi.
- Storico completo.

---

# 5. Workflow funzionali

## 5.1 Workflow — Registrazione e primo accesso

### Attori

- Utente non autenticato.
- Sistema.

### Obiettivo

Consentire all'utente di accedere all'app e creare il proprio profilo.

### Flusso principale

1. L'utente apre l'app.
2. L'app mostra la schermata di benvenuto.
3. L'utente seleziona "Accedi con Google".
4. Il sistema avvia il flusso OAuth Google.
5. L'utente conferma l'accesso.
6. Il sistema riceve i dati utente.
7. Se l'utente non esiste, il sistema crea un nuovo profilo.
8. Se l'utente esiste, il sistema recupera il profilo.
9. L'app mostra la schermata iniziale.

### Flussi alternativi

- L'utente annulla il login.
- Il token Google non è valido.
- L'utente non concede i permessi richiesti.
- Il backend non è raggiungibile.

### Output

Utente autenticato e pronto a creare o entrare in una casa.

---

## 5.2 Workflow — Creazione casa

### Attori

- Utente autenticato.
- Sistema.

### Obiettivo

Consentire all'utente di creare una casa condivisa.

### Flusso principale

1. L'utente accede alla dashboard.
2. Se non ha case, l'app propone di creare una nuova casa.
3. L'utente inserisce il nome della casa.
4. L'utente seleziona la valuta.
5. Il sistema crea la casa.
6. Il sistema assegna all'utente il ruolo di admin.
7. L'app mostra la dashboard della casa.

### Flussi alternativi

- Nome casa vuoto.
- Utente non autenticato.
- Errore backend.
- Valuta non selezionata.

### Output

Casa creata e associata all'utente.

---

## 5.3 Workflow — Invito membro

### Attori

- Admin casa.
- Utente invitato.
- Sistema.

### Obiettivo

Consentire a un admin di invitare altri coinquilini.

### Flusso principale

1. L'admin apre la schermata membri.
2. L'admin seleziona "Invita membro".
3. Il sistema genera un codice o link invito.
4. L'admin condivide il link tramite WhatsApp, Telegram, email o altro canale.
5. L'utente invitato apre il link.
6. Se non autenticato, effettua login.
7. Il sistema mostra la casa a cui sta per unirsi.
8. L'utente conferma.
9. Il sistema aggiunge l'utente alla casa.
10. Tutti i membri vedono il nuovo utente nella lista membri.

### Flussi alternativi

- Link scaduto.
- Link non valido.
- Utente già membro.
- Casa eliminata.
- Limite membri raggiunto nel piano free.

### Output

Nuovo membro aggiunto alla casa.

---

## 5.4 Workflow — Aggiunta spesa con divisione uguale

### Attori

- Membro casa.
- Sistema.

### Obiettivo

Registrare una spesa e dividerla tra i membri selezionati.

### Flusso principale

1. L'utente seleziona "Aggiungi spesa".
2. Inserisce titolo.
3. Inserisce importo.
4. Seleziona categoria.
5. Seleziona data.
6. Seleziona chi ha pagato.
7. Seleziona i membri coinvolti nella divisione.
8. Seleziona "Divisione uguale".
9. Il sistema calcola le quote.
10. L'utente conferma.
11. Il sistema salva la spesa.
12. Il sistema aggiorna i saldi.
13. Gli altri membri ricevono una notifica opzionale.

### Flussi alternativi

- Importo non valido.
- Nessun membro selezionato.
- Utente pagante non appartenente alla casa.
- Spesa duplicata.
- Errore backend.

### Output

Spesa registrata e saldi aggiornati.

---

## 5.5 Workflow — Aggiunta spesa con quote personalizzate

### Attori

- Membro casa.
- Sistema.

### Obiettivo

Registrare una spesa con importi diversi per ciascun partecipante.

### Flusso principale

1. L'utente apre il form aggiunta spesa.
2. Inserisce titolo, importo, categoria e data.
3. Seleziona chi ha pagato.
4. Seleziona "Quote personalizzate".
5. Inserisce la quota per ogni membro coinvolto.
6. Il sistema verifica che la somma delle quote coincida con l'importo totale.
7. L'utente conferma.
8. Il sistema salva la spesa.
9. Il sistema aggiorna i saldi.

### Flussi alternativi

- La somma quote non coincide con l'importo.
- Quote negative.
- Quote mancanti.
- Utente coinvolto non più membro della casa.

### Output

Spesa registrata con divisione personalizzata.

---

## 5.6 Workflow — Modifica spesa

### Attori

- Creatore spesa.
- Admin.
- Sistema.

### Obiettivo

Consentire la modifica di una spesa già registrata.

### Flusso principale

1. L'utente apre il dettaglio spesa.
2. Se ha permessi, seleziona "Modifica".
3. Modifica uno o più campi.
4. Il sistema ricalcola le quote se necessario.
5. L'utente conferma.
6. Il sistema salva le modifiche.
7. Il sistema aggiorna i saldi.
8. Il sistema registra l'evento nello storico.

### Flussi alternativi

- Utente non autorizzato.
- Spesa già collegata a rimborso saldato.
- Importo non valido.
- Quote non coerenti.

### Output

Spesa aggiornata e saldi ricalcolati.

---

## 5.7 Workflow — Eliminazione spesa

### Attori

- Creatore spesa.
- Admin.
- Sistema.

### Obiettivo

Consentire la rimozione di una spesa errata.

### Flusso principale

1. L'utente apre il dettaglio spesa.
2. Se ha permessi, seleziona "Elimina".
3. L'app mostra una conferma.
4. L'utente conferma.
5. Il sistema marca la spesa come eliminata.
6. Il sistema aggiorna i saldi.
7. Il sistema registra l'evento nello storico.

### Flussi alternativi

- Utente non autorizzato.
- Spesa già usata in report chiuso.
- Errore backend.

### Output

Spesa rimossa logicamente e saldi aggiornati.

---

## 5.8 Workflow — Visualizzazione saldi

### Attori

- Membro casa.
- Sistema.

### Obiettivo

Mostrare chi deve pagare chi.

### Flusso principale

1. L'utente apre la schermata "Saldi".
2. Il sistema recupera tutte le spese e i rimborsi attivi.
3. Il sistema calcola debiti e crediti.
4. L'app mostra il saldo personale.
5. L'app mostra i suggerimenti di pagamento.
6. L'utente può aprire il dettaglio di un saldo.

### Output

Situazione debitoria della casa aggiornata.

---

## 5.9 Workflow — Segna rimborso come pagato

### Attori

- Utente debitore.
- Utente creditore.
- Sistema.

### Obiettivo

Registrare che un debito è stato saldato.

### Flusso principale

1. L'utente apre la schermata saldi.
2. Seleziona un debito.
3. Seleziona "Segna come pagato".
4. Il sistema crea o aggiorna un rimborso.
5. Il saldo viene aggiornato.
6. Il creditore riceve una notifica opzionale.

### Flussi alternativi

- Il creditore deve confermare il pagamento.
- Il pagamento viene contestato.
- Il saldo è già stato saldato.
- L'utente non è coinvolto nel rimborso.

### Output

Rimborso registrato e saldo ridotto.

---

## 5.10 Workflow — Creazione pagamento periodico

### Attori

- Membro casa.
- Sistema.

### Obiettivo

Creare una spesa ricorrente.

### Flusso principale

1. L'utente apre la schermata "Pagamenti periodici".
2. Seleziona "Nuovo pagamento periodico".
3. Inserisce titolo.
4. Inserisce importo.
5. Seleziona categoria.
6. Seleziona frequenza.
7. Seleziona prossima data.
8. Seleziona pagante.
9. Seleziona partecipanti.
10. Conferma.
11. Il sistema crea la ricorrenza.
12. Alla scadenza, il sistema genera la spesa o invia reminder.

### Flussi alternativi

- Piano free con limite ricorrenze raggiunto.
- Frequenza non valida.
- Data nel passato.
- Importo variabile da confermare manualmente.

### Output

Pagamento periodico creato.

---

## 5.11 Workflow — Generazione automatica spesa ricorrente

### Attori

- Sistema.
- Membri casa.

### Obiettivo

Creare automaticamente una spesa a partire da una ricorrenza.

### Flusso principale

1. Il job schedulato controlla le ricorrenze in scadenza.
2. Il sistema identifica una ricorrenza attiva.
3. Il sistema genera una nuova spesa.
4. Il sistema applica la divisione configurata.
5. Il sistema aggiorna la prossima data.
6. I membri ricevono notifica.

### Flussi alternativi

- Ricorrenza sospesa.
- Membro pagante non più presente.
- Casa eliminata.
- Importo da confermare manualmente.

### Output

Spesa ricorrente generata o reminder inviato.

---

## 5.12 Workflow — Upload allegato immagine

### Attori

- Membro casa.
- Sistema.

### Obiettivo

Collegare una prova di pagamento a una spesa.

### Flusso principale

1. L'utente apre una spesa.
2. Seleziona "Aggiungi allegato".
3. Sceglie tra fotocamera o galleria.
4. L'app comprime l'immagine.
5. Il sistema carica l'immagine.
6. Il backend salva il riferimento.
7. L'immagine viene mostrata nel dettaglio spesa.

### Flussi alternativi

- Permesso fotocamera negato.
- Permesso galleria negato.
- File troppo grande.
- Limite upload piano free raggiunto.
- Upload fallito.

### Output

Immagine collegata alla spesa.

---

## 5.13 Workflow — Lista condivisa

### Attori

- Membro casa.
- Sistema.

### Obiettivo

Consentire ai membri di collaborare su cose da fare o comprare.

### Flusso principale

1. L'utente apre la lista condivisa.
2. Inserisce un nuovo elemento.
3. Eventualmente assegna l'elemento a un membro.
4. Eventualmente imposta una scadenza.
5. Il sistema salva l'elemento.
6. Tutti i membri vedono l'elemento.
7. Un membro può segnarlo come completato.

### Flussi alternativi

- Elemento senza titolo.
- Utente assegnato non più membro.
- Task già completato.
- Task eliminato da un altro membro.

### Output

Elemento condiviso creato e visibile alla casa.

---

## 5.14 Workflow — Commento su spesa

### Attori

- Membro casa.
- Sistema.

### Obiettivo

Permettere discussioni contestuali sulle spese.

### Flusso principale

1. L'utente apre il dettaglio spesa.
2. Scrive un commento.
3. Il sistema salva il commento.
4. Gli altri membri coinvolti ricevono una notifica opzionale.
5. Il commento appare sotto la spesa.

### Flussi alternativi

- Commento vuoto.
- Spesa eliminata.
- Utente non autorizzato.
- Commento cancellato dal proprietario.

### Output

Commento collegato alla spesa.

---

## 5.15 Workflow — Passaggio a Premium

### Attori

- Utente free.
- Store Apple/Google.
- Sistema.
- RevenueCat o sistema subscription.

### Obiettivo

Consentire all'utente di sbloccare funzionalità premium.

### Flusso principale

1. L'utente raggiunge un limite del piano free o apre una funzione premium.
2. L'app mostra il paywall.
3. L'utente seleziona piano mensile o annuale.
4. Lo store gestisce il pagamento.
5. Il sistema riceve conferma acquisto.
6. L'app aggiorna lo stato premium.
7. Le funzionalità premium vengono sbloccate.
8. Le pubblicità vengono rimosse.

### Flussi alternativi

- Pagamento annullato.
- Pagamento fallito.
- Utente già premium.
- Restore purchase.
- Subscription scaduta.
- Errore di sincronizzazione entitlement.

### Output

Utente premium o acquisto annullato.

---

## 5.16 Workflow — Visualizzazione pubblicità

### Attori

- Utente free.
- Sistema.
- Ad provider.

### Obiettivo

Monetizzare gli utenti free senza bloccare le azioni critiche.

### Flusso principale

1. L'utente free naviga nell'app.
2. Il sistema verifica che non sia premium.
3. L'app mostra banner o annunci non invasivi.
4. L'evento viene tracciato per analytics.
5. Se l'utente diventa premium, le pubblicità vengono nascoste.

### Flussi alternativi

- Annuncio non disponibile.
- Utente senza consenso privacy.
- Utente premium.
- Errore SDK ads.

### Output

Pubblicità mostrata solo a utenti free.

---

## 5.17 Workflow — Eliminazione account

### Attori

- Utente autenticato.
- Sistema.

### Obiettivo

Consentire all'utente di eliminare il proprio account.

### Flusso principale

1. L'utente apre impostazioni account.
2. Seleziona "Elimina account".
3. Il sistema mostra avviso.
4. L'utente conferma.
5. Il sistema anonimizza o elimina i dati personali.
6. Il sistema gestisce l'uscita dalle case.
7. L'utente viene disconnesso.

### Flussi alternativi

- Utente admin unico di una casa.
- Dati da conservare in forma anonima per coerenza storico spese.
- Subscription attiva da gestire tramite store.

### Output

Account eliminato o anonimizzato.

---

# 6. Monetizzazione

## 6.1 Piano gratuito

### Funzionalità incluse

- 1 casa.
- Numero limitato di membri.
- Spese manuali.
- Numero limitato di ricorrenze.
- Upload immagini limitato.
- Saldi base.
- Lista condivisa base.
- Pubblicità attiva.

### Possibili limiti

```text
Free plan:
- 1 casa
- massimo 4 membri
- massimo 3 pagamenti ricorrenti
- massimo 20 immagini/mese
- report solo mese corrente
- pubblicità visibile
```

---

## 6.2 Piano premium

### Funzionalità premium

- Rimozione pubblicità.
- Case illimitate.
- Membri illimitati.
- Pagamenti ricorrenti illimitati.
- Upload immagini illimitato.
- Report avanzati.
- Export PDF.
- Export CSV.
- OCR scontrini.
- Storico completo.
- Ottimizzazione rimborsi.
- Backup avanzato.
- Notifiche avanzate.

### Prezzo iniziale suggerito

```text
Mensile:
1,99€ / mese

Annuale:
14,99€ / anno
```

---

# 7. Milestone funzionali

## Milestone F1 — Validazione idea e flusso core

### Obiettivo

Validare il flusso principale dell'app senza concentrarsi su monetizzazione e funzioni secondarie.

### Funzionalità incluse

- Creazione casa mock.
- Membri mock.
- Aggiunta spesa.
- Divisione uguale.
- Lista spese.
- Calcolo saldo.
- Modifica spesa.
- Eliminazione spesa.

### Risultato atteso

Demo funzionante che permette di creare una casa, aggiungere coinquilini, inserire una spesa e vedere chi deve soldi a chi.

---

## Milestone F2 — MVP autenticato

### Obiettivo

Passare da prototipo locale ad app con utenti reali.

### Funzionalità incluse

- Login Google.
- Profilo utente.
- Creazione casa reale.
- Invito membri.
- Lista membri.
- Spese reali salvate su backend.
- Saldi reali.
- Rimborso manuale.

### Risultato atteso

Un gruppo di utenti può usare l'app realmente per gestire spese condivise.

---

## Milestone F3 — Gestione avanzata spese

### Obiettivo

Rendere la gestione spese abbastanza completa per l'utilizzo quotidiano.

### Funzionalità incluse

- Quote personalizzate.
- Esclusione membri.
- Categorie.
- Note.
- Allegati immagine.
- Filtri lista spese.
- Storico rimborsi.
- Pagamenti periodici.

### Risultato atteso

L'app diventa utilizzabile per la gestione quotidiana di una casa condivisa.

---

## Milestone F4 — Collaborazione e notifiche

### Obiettivo

Migliorare la collaborazione tra membri della casa.

### Funzionalità incluse

- Lista condivisa.
- Task assegnabili.
- Commenti sulle spese.
- Notifiche push.
- Reminder per ricorrenze.
- Reminder per rimborsi.

### Risultato atteso

L'app non è solo un registro spese, ma uno strumento collaborativo per la casa.

---

## Milestone F5 — Monetizzazione

### Obiettivo

Introdurre piano gratuito, pubblicità e premium.

### Funzionalità incluse

- Integrazione ads.
- Paywall.
- Piano free.
- Piano premium.
- Rimozione ads per premium.
- Limiti funzionali per utenti free.
- Abbonamento mensile.
- Abbonamento annuale.

### Risultato atteso

L'app può iniziare a generare ricavi.

---

## Milestone F6 — Funzionalità premium avanzate

### Obiettivo

Aumentare il valore percepito del piano premium.

### Funzionalità incluse

- Report avanzati.
- Export PDF.
- Export CSV.
- OCR scontrini.
- Ottimizzazione rimborsi.
- Multi-casa.
- Storico completo.

### Risultato atteso

Il piano premium diventa realmente interessante per utenti attivi.
