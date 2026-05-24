# Analisi tecnica — SplitNest

## 1. Obiettivo tecnico

Realizzare un'app mobile cross-platform per Android e iOS con backend separato, capace di gestire:

- autenticazione;
- gruppi casa;
- spese condivise;
- calcolo saldi;
- upload immagini;
- pagamenti ricorrenti;
- notifiche;
- monetizzazione tramite ads e paywall.

---

## 2. Stack consigliato

## 2.1 Frontend mobile

### Tecnologia consigliata

```text
Expo + React Native + TypeScript
```

### Motivazione

Questa scelta è consigliata perché:

- il progetto sfrutta competenze già presenti su React e TypeScript;
- permette di sviluppare per Android e iOS con un unico codebase;
- Expo semplifica build, preview, permessi, notifiche e pubblicazione;
- riduce la curva di apprendimento rispetto a Swift/Kotlin nativi;
- consente integrazione con librerie per auth, ads, paywall, storage e notifiche.

### Librerie consigliate

| Area | Libreria |
|---|---|
| Routing | Expo Router |
| UI | NativeWind oppure Tamagui |
| State server | TanStack Query |
| State locale | Zustand |
| Form | React Hook Form |
| Validazione | Zod |
| Date | date-fns |
| Storage locale | Expo SecureStore / AsyncStorage |
| Immagini | Expo Image Picker |
| Notifiche | Expo Notifications |
| Paywall | RevenueCat |
| Ads | Google AdMob |

---

## 2.2 Backend

### Tecnologia scelta

```text
Django + Django REST Framework + PostgreSQL
```

### Motivazione

Django è la scelta adottata perché:

- fornisce ORM maturo, admin panel, sistema permessi e migration integrate;
- Django REST Framework offre serializer, viewset e autenticazione pronti;
- ecosistema stabile e ben documentato per progetti strutturati;
- facilmente dockerizzabile per ambienti coerenti tra local, staging e production.

### Containerizzazione

Il backend è dockerizzato con Docker Compose:

```text
servizi:
- api (Django + Gunicorn)
- db (PostgreSQL)
- redis (per Celery)
- worker (Celery)
- nginx (reverse proxy)
```

---

## 2.3 Database

### Tecnologia consigliata

```text
PostgreSQL
```

### Motivazione

PostgreSQL è adatto perché l'app ha dati fortemente relazionali:

- utenti;
- case;
- membri;
- spese;
- quote;
- rimborsi;
- allegati;
- ricorrenze;
- task.

---

## 2.4 Storage immagini

### Tecnologia scelta

```text
DigitalOcean Spaces
```

### Uso

Lo storage verrà usato per:

- scontrini;
- bollette;
- ricevute;
- immagini collegate alle spese;
- avatar utente.

---

## 2.5 Push notification

### Tecnologia consigliata

```text
Expo Notifications
```

### Eventi notificabili

- nuova spesa;
- spesa modificata;
- rimborso segnato come pagato;
- pagamento ricorrente in scadenza;
- nuovo commento;
- task assegnato;
- invito a una casa.

---

## 2.6 Monetizzazione

### Paywall

Tecnologia consigliata:

```text
RevenueCat
```

RevenueCat permette di centralizzare:

- abbonamenti iOS;
- abbonamenti Android;
- stato premium dell'utente;
- piani mensili/annuali;
- gestione entitlement;
- restore purchase.

### Ads

Tecnologia consigliata:

```text
Google AdMob
```

Formati iniziali:

- banner;
- interstitial molto limitati;
- rewarded ads in futuro.

---

# 3. Architettura generale

## 3.1 Architettura logica

```text
Mobile App
Expo + React Native + TypeScript
        |
        | HTTPS REST API
        |
Backend API
Django + DRF (Docker)
        |
        | ORM (Django ORM)
        |
PostgreSQL (DigitalOcean Managed)
        |
        | File URL / signed upload
        |
DigitalOcean Spaces
```

## 3.2 Servizi esterni

```text
Google OAuth
Apple Login
RevenueCat
AdMob
Push Notification Service
Object Storage
Analytics
Crash Reporting
```

---

# 4. Struttura frontend

```text
/src
  /features
    /auth
    /households
    /members
    /expenses
    /balances
    /settlements
    /recurring-payments
    /attachments
    /todos
    /comments
    /subscriptions
    /notifications
  /components
  /api
  /hooks
  /store
  /utils
  /types
```

## 4.1 Navigazione proposta

```text
/app
  /(auth)
    login.tsx
  /(tabs)
    index.tsx
    expenses.tsx
    add-expense.tsx
    balances.tsx
    lists.tsx
    settings.tsx
  /expense
    [id].tsx
  /household
    members.tsx
    invites.tsx
  /premium
    paywall.tsx
```

---

# 5. Struttura backend

```text
/app
  /auth
  /users
  /households
  /members
  /expenses
  /expense_shares
  /balances
  /settlements
  /recurring_payments
  /attachments
  /todos
  /comments
  /subscriptions
  /notifications
  /common
```

---

# 6. Modello dati iniziale

## 6.1 User

```text
User
- id
- email
- full_name
- avatar_url
- auth_provider
- provider_id
- created_at
- updated_at
- deleted_at
```

## 6.2 Household

```text
Household
- id
- name
- currency
- created_by_user_id
- created_at
- updated_at
- deleted_at
```

## 6.3 HouseholdMember

```text
HouseholdMember
- id
- household_id
- user_id
- role
- status
- joined_at
- created_at
- updated_at
```

Possibili status:

```text
pending
active
removed
left
```

## 6.4 Expense

```text
Expense
- id
- household_id
- paid_by_user_id
- title
- description
- amount
- category
- expense_date
- split_type
- status
- created_by_user_id
- recurring_payment_id
- created_at
- updated_at
- deleted_at
```

Possibili split type:

```text
equal
custom_amount
percentage
weighted
```

## 6.5 ExpenseShare

```text
ExpenseShare
- id
- expense_id
- user_id
- amount_due
- percentage
- weight
- is_settled
- created_at
- updated_at
```

## 6.6 Settlement

```text
Settlement
- id
- household_id
- from_user_id
- to_user_id
- amount
- status
- settled_at
- created_at
- updated_at
```

Status:

```text
pending
paid
cancelled
```

## 6.7 RecurringPayment

```text
RecurringPayment
- id
- household_id
- title
- amount
- category
- frequency
- next_run_at
- paid_by_user_id
- split_type
- is_active
- created_at
- updated_at
```

## 6.8 Attachment

```text
Attachment
- id
- expense_id
- uploaded_by_user_id
- file_url
- file_name
- file_type
- file_size
- created_at
```

## 6.9 TodoItem

```text
TodoItem
- id
- household_id
- title
- description
- assigned_to_user_id
- status
- due_date
- created_by_user_id
- created_at
- updated_at
```

## 6.10 Comment

```text
Comment
- id
- expense_id
- user_id
- content
- created_at
- updated_at
- deleted_at
```

## 6.11 Subscription

```text
Subscription
- id
- user_id
- provider
- provider_customer_id
- entitlement
- status
- current_period_start
- current_period_end
- created_at
- updated_at
```

---

# 7. API principali

## 7.1 Auth

```http
POST /auth/google
POST /auth/apple
POST /auth/logout
GET /auth/me
DELETE /auth/me
```

## 7.2 Households

```http
GET /households
POST /households
GET /households/{household_id}
PATCH /households/{household_id}
DELETE /households/{household_id}
```

## 7.3 Members

```http
GET /households/{household_id}/members
POST /households/{household_id}/invites
POST /households/join
PATCH /households/{household_id}/members/{member_id}
DELETE /households/{household_id}/members/{member_id}
```

## 7.4 Expenses

```http
GET /households/{household_id}/expenses
POST /households/{household_id}/expenses
GET /households/{household_id}/expenses/{expense_id}
PATCH /households/{household_id}/expenses/{expense_id}
DELETE /households/{household_id}/expenses/{expense_id}
```

## 7.5 Balances

```http
GET /households/{household_id}/balances
GET /households/{household_id}/balances/me
GET /households/{household_id}/settlement-suggestions
```

## 7.6 Settlements

```http
GET /households/{household_id}/settlements
POST /households/{household_id}/settlements
PATCH /households/{household_id}/settlements/{settlement_id}
DELETE /households/{household_id}/settlements/{settlement_id}
```

## 7.7 Recurring payments

```http
GET /households/{household_id}/recurring-payments
POST /households/{household_id}/recurring-payments
PATCH /households/{household_id}/recurring-payments/{recurring_payment_id}
DELETE /households/{household_id}/recurring-payments/{recurring_payment_id}
```

## 7.8 Attachments

```http
POST /households/{household_id}/expenses/{expense_id}/attachments
GET /households/{household_id}/expenses/{expense_id}/attachments
DELETE /households/{household_id}/expenses/{expense_id}/attachments/{attachment_id}
```

## 7.9 Todo

```http
GET /households/{household_id}/todos
POST /households/{household_id}/todos
PATCH /households/{household_id}/todos/{todo_id}
DELETE /households/{household_id}/todos/{todo_id}
```

## 7.10 Comments

```http
GET /households/{household_id}/expenses/{expense_id}/comments
POST /households/{household_id}/expenses/{expense_id}/comments
DELETE /households/{household_id}/expenses/{expense_id}/comments/{comment_id}
```

## 7.11 Subscription

```http
GET /subscriptions/me
POST /subscriptions/webhook/revenuecat
GET /subscriptions/entitlements
```

---

# 8. Calcolo saldi

## 8.1 Obiettivo

Calcolare in modo corretto il bilancio tra membri della casa.

## 8.2 Logica base

Per ogni spesa:

```text
utente_pagante = chi ha anticipato
partecipanti = utenti coinvolti
quota = importo / numero partecipanti
```

Ogni partecipante deve la propria quota al pagante, escluso il pagante stesso.

## 8.3 Esempio

```text
Spesa: 90€
Pagata da: Alessio
Divisa tra: Alessio, Marco, Giulia

Quote:
- Alessio: 30€
- Marco: 30€
- Giulia: 30€

Debiti:
- Marco deve 30€ ad Alessio
- Giulia deve 30€ ad Alessio
```

## 8.4 Calcolo aggregato

Il backend può calcolare una matrice debiti/crediti:

```text
Marco -> Alessio: 30€
Giulia -> Alessio: 30€
Alessio -> Marco: 10€
```

Poi può semplificare:

```text
Marco -> Alessio: 20€
Giulia -> Alessio: 30€
```

## 8.5 Strategia MVP

Per il primo MVP si consiglia:

```text
Calcolo on demand
```

In una fase successiva si potrà valutare una tabella di saldi materializzati.

---

# 9. Gestione immagini

## 9.1 Flusso consigliato

```text
1. L'utente seleziona/scatta una foto
2. L'app richiede al backend una signed URL
3. L'app carica direttamente il file sullo storage
4. Il backend salva il riferimento al file
5. L'immagine viene mostrata nella spesa
```

## 9.2 Vantaggi

- il backend non gestisce direttamente file pesanti;
- upload più efficiente;
- più scalabile;
- più semplice da integrare con storage S3-compatible.

---

# 10. Autenticazione

## 10.1 Flusso Google Login

```text
1. L'utente fa login con Google dall'app
2. L'app riceve un token Google
3. L'app invia il token al backend
4. Il backend verifica il token con Google
5. Il backend crea o aggiorna l'utente
6. Il backend restituisce un access token interno
7. L'app usa il token interno per chiamare le API
```

## 10.2 Token interni

Possibili strategie:

- JWT access token + refresh token;
- session token persistente;
- access token breve + refresh token lungo.

Per mobile si consiglia:

```text
Access token breve + refresh token sicuro
```

Il refresh token va conservato in storage sicuro sul dispositivo.

---

# 11. Permessi e sicurezza

## 11.1 Regola principale

Ogni risorsa deve essere accessibile solo se l'utente appartiene alla casa relativa.

Esempio:

```text
Un utente può vedere una spesa solo se è membro della household collegata a quella spesa.
```

## 11.2 Controlli backend necessari

- L'utente è autenticato.
- L'utente appartiene alla casa.
- L'utente ha ruolo sufficiente.
- La spesa appartiene alla casa richiesta.
- L'allegato appartiene alla spesa richiesta.
- Il commento appartiene alla spesa richiesta.
- Il rimborso appartiene alla casa richiesta.

---

# 12. Offline e sincronizzazione

## 12.1 MVP

Nel primo MVP si evita una modalità offline completa.

Gestire solo:

- loading state;
- retry;
- cache temporanea;
- errore di connessione;
- refresh manuale.

## 12.2 Fase successiva

Si può introdurre:

- cache locale;
- creazione spesa offline;
- sincronizzazione quando torna la connessione;
- gestione conflitti.

---

# 13. Notifiche push

## 13.1 Tipi di notifica

```text
NEW_EXPENSE
EXPENSE_UPDATED
SETTLEMENT_REQUEST
SETTLEMENT_PAID
RECURRING_PAYMENT_DUE
TODO_ASSIGNED
COMMENT_CREATED
HOUSEHOLD_INVITE
```

## 13.2 Flusso

```text
1. L'app registra il device token
2. Il backend salva il token associato all'utente
3. Quando avviene un evento, il backend crea una notifica
4. Il backend invia push notification
5. L'app apre la schermata corretta
```

---

# 14. Background job

## 14.1 Necessari per

- generare spese ricorrenti;
- inviare reminder;
- pulizia file orfani;
- aggiornare stato subscription;
- eventuali report periodici.

## 14.2 Tecnologie

```text
Celery + Redis
```

Celery è integrato nel container Docker del backend. Redis è un servizio separato nel Docker Compose. Per l'MVP si può partire con un cron job semplice e introdurre Celery nella fase successiva.

---

# 15. Analytics e crash reporting

## 15.1 Eventi utili

```text
user_signed_up
household_created
member_invited
expense_created
expense_updated
settlement_created
recurring_payment_created
paywall_viewed
subscription_started
ad_displayed
```

## 15.2 Obiettivo

Capire:

- quanti utenti creano davvero una casa;
- quanti aggiungono almeno una spesa;
- quanti invitano altri membri;
- quali feature vengono usate;
- dove gli utenti abbandonano;
- quante conversioni premium ci sono.

---

# 16. Deploy e ambienti

## 16.1 Ambienti consigliati

```text
local
staging
production
```

## 16.2 Backend

Deploy su **DigitalOcean Droplet** con Docker Compose.

```text
DigitalOcean Droplet + Docker Compose
```

Struttura:

- Droplet Ubuntu con Docker e Docker Compose installati;
- Nginx come reverse proxy;
- Certbot per HTTPS;
- deploy via CI/CD con SSH e pull dell'immagine.

## 16.3 Database

```text
DigitalOcean Managed PostgreSQL
```

Database gestito da DigitalOcean per ridurre manutenzione, con backup automatici e alta disponibilità.

## 16.4 Storage

```text
DigitalOcean Spaces
```

Compatibile S3. Usato per allegati, scontrini, avatar e immagini collegate alle spese.

---

# 17. CI/CD

## 17.1 Repository

Struttura adottata con repository principale che centralizza le sotto-repository tramite **Git Submodules**:

```text
splitнest/                  ← repo principale (submodules)
  splitnest-fe/             ← submodule: app mobile Expo + React Native
  splitnest-be/             ← submodule: backend Django dockerizzato
  splitnest-docs/           ← submodule: documentazione
  splitnest-infra/          ← submodule: infrastruttura e deploy
```

Ogni sotto-repository ha il proprio ciclo di vita, pipeline CI/CD e versioning indipendente.

## 17.2 Pipeline mobile

La pipeline mobile può gestire:

- lint;
- typecheck;
- test;
- build preview;
- build production;
- submit agli store.

## 17.3 Pipeline backend

La pipeline backend può gestire:

- lint;
- test;
- build Docker image;
- push image;
- deploy staging;
- deploy production;
- migration database.

---

# 18. Milestone tecniche

## Milestone T1 — Setup progetto mobile

### Obiettivo

Creare la base dell'app mobile.

### Task

- Creare progetto Expo.
- Configurare TypeScript.
- Configurare Expo Router.
- Configurare struttura cartelle.
- Configurare lint e formatting.
- Creare layout base.
- Creare navigazione tab.
- Creare schermate placeholder.

### Deliverable

App mobile navigabile con schermate vuote:

```text
Dashboard
Spese
Aggiungi spesa
Saldi
Impostazioni
```

---

## Milestone T2 — Prototype locale con dati mock

### Obiettivo

Validare il core funzionale senza backend.

### Task

- Creare modello dati TypeScript.
- Creare utenti mock.
- Creare casa mock.
- Creare form aggiunta spesa.
- Creare lista spese.
- Implementare modifica spesa.
- Implementare eliminazione spesa.
- Implementare calcolo saldi locale.
- Implementare schermata saldi.

### Deliverable

Demo locale funzionante.

---

## Milestone T3 — Setup backend

### Obiettivo

Creare backend API di base.

### Task

- Creare progetto backend.
- Configurare database PostgreSQL.
- Configurare ORM.
- Configurare migration.
- Creare modelli principali:
  - User;
  - Household;
  - HouseholdMember;
  - Expense;
  - ExpenseShare.
- Creare API base.
- Configurare Docker.
- Configurare ambiente local.

### Deliverable

Backend funzionante localmente con API CRUD principali.

---

## Milestone T4 — Autenticazione reale

### Obiettivo

Integrare login e sessione utente.

### Task

- Integrare Google Login lato app.
- Verificare token Google lato backend.
- Creare utente se non esiste.
- Generare token interno.
- Salvare token in secure storage.
- Proteggere API backend.
- Implementare `/auth/me`.

### Deliverable

Utente reale autenticato da mobile.

---

## Milestone T5 — Household reale

### Obiettivo

Gestire case e membri reali.

### Task

- Creazione casa.
- Lista case utente.
- Dettaglio casa.
- Invito tramite codice/link.
- Join casa.
- Lista membri.
- Ruoli admin/member.
- Controllo permessi.

### Deliverable

Utenti diversi possono entrare nella stessa casa.

---

## Milestone T6 — Spese reali e saldi backend

### Obiettivo

Spostare il core business sul backend.

### Task

- Creare spesa da app.
- Salvare spesa su backend.
- Creare quote.
- Modificare spesa.
- Eliminare spesa.
- Recuperare lista spese.
- Calcolare saldi backend.
- Visualizzare saldi in app.
- Gestire rimborsi.

### Deliverable

App utilizzabile per gestire spese reali tra coinquilini.

---

## Milestone T7 — Allegati immagini

### Obiettivo

Permettere upload immagini collegate alle spese.

### Task

- Integrare image picker.
- Configurare storage S3-compatible.
- Creare API per signed URL.
- Upload immagine da app.
- Salvataggio record attachment.
- Visualizzazione immagine.
- Eliminazione immagine.
- Limiti piano free.

### Deliverable

Utente può allegare scontrini o bollette alle spese.

---

## Milestone T8 — Pagamenti ricorrenti

### Obiettivo

Gestire spese ripetitive.

### Task

- Modello recurring payment.
- CRUD ricorrenze.
- Job generazione spese.
- Calcolo prossima scadenza.
- Notifiche reminder.
- Schermata ricorrenze.

### Deliverable

L'app può gestire affitto, bollette e abbonamenti periodici.

---

## Milestone T9 — Liste condivise e commenti

### Obiettivo

Aggiungere collaborazione leggera.

### Task

- CRUD todo item.
- Assegnazione membro.
- Stato completato.
- Commenti su spesa.
- Notifiche commenti.
- UI lista condivisa.
- UI commenti.

### Deliverable

I membri possono collaborare oltre alla gestione spese.

---

## Milestone T10 — Notifiche push

### Obiettivo

Inviare notifiche agli utenti.

### Task

- Registrare device token.
- Salvare device token backend.
- Creare sistema notifiche.
- Invio push per eventi principali.
- Deep link verso schermata corretta.
- Preferenze notifiche.

### Deliverable

Gli utenti ricevono notifiche per eventi importanti.

---

## Milestone T11 — Paywall e subscription

### Obiettivo

Introdurre piano premium.

### Task

- Configurare prodotti Apple/Google.
- Integrare RevenueCat.
- Creare schermata paywall.
- Gestire stato premium.
- Sincronizzare entitlement con backend.
- Bloccare/sbloccare feature premium.
- Restore purchase.

### Deliverable

Utente può acquistare premium e sbloccare funzionalità.

---

## Milestone T12 — Ads

### Obiettivo

Monetizzare utenti free.

### Task

- Integrare AdMob.
- Mostrare banner in aree non critiche.
- Nascondere ads per utenti premium.
- Gestire consenso privacy.
- Tracciare visualizzazioni.
- Testare comportamento su Android/iOS.

### Deliverable

Utenti free visualizzano pubblicità, utenti premium no.

---

## Milestone T13 — Report, export e funzioni premium

### Obiettivo

Aumentare valore premium.

### Task

- Report mensile.
- Report per categoria.
- Report per utente.
- Export CSV.
- Export PDF.
- Ottimizzazione rimborsi.
- Storico avanzato.
- Limiti free/premium.

### Deliverable

Premium ha valore concreto oltre alla rimozione ads.

---

## Milestone T14 — Beta release

### Obiettivo

Preparare una versione testabile da utenti reali.

### Task

- Configurare ambiente staging.
- Test end-to-end.
- Test su dispositivi fisici.
- Crash reporting.
- Analytics.
- Privacy policy.
- Terms of service.
- Preparazione store listing.
- TestFlight per iOS.
- Internal testing per Android.

### Deliverable

Versione beta installabile da utenti selezionati.

---

## Milestone T15 — Produzione

### Obiettivo

Pubblicare l'app sugli store.

### Task

- Build production.
- Configurazione store.
- Screenshot.
- Descrizione app.
- Privacy label.
- Review Apple.
- Review Google.
- Monitoraggio errori.
- Monitoraggio analytics.
- Supporto feedback utenti.

### Deliverable

App pubblicata su App Store e Google Play.

---

# 19. Priorità tecnica consigliata

Non partire da:

- paywall;
- ads;
- login;
- chat;
- OCR;
- notifiche;
- infrastruttura complessa.

Partire da:

```text
Aggiunta spesa
Divisione spesa
Calcolo saldi
Lista spese
Modifica/eliminazione spesa
```

Questo è il cuore dell'app.

---

# 20. Roadmap sintetica

```text
Fase 1
Prototype mobile locale

Fase 2
Backend + autenticazione

Fase 3
Spese reali + saldi + household

Fase 4
Allegati + ricorrenze

Fase 5
Notifiche + lista condivisa + commenti

Fase 6
Paywall + ads

Fase 7
Report + export + funzioni premium

Fase 8
Beta

Fase 9
Produzione
```

---

# 21. Obiettivo finale del primo MVP

Il primo MVP deve permettere questo flusso completo:

```text
1. L'utente accede con Google
2. Crea una casa
3. Invita due coinquilini
4. Aggiunge una spesa
5. Sceglie chi ha pagato
6. Sceglie tra chi dividere la spesa
7. L'app calcola i saldi
8. Un membro segna il rimborso come pagato
9. Tutti vedono la situazione aggiornata
```

Tutto il resto viene dopo.

La prima versione pubblicabile dovrebbe essere piccola ma solida:

```text
Login
Casa
Membri
Spese
Divisione
Saldi
Rimborsi
Ricorrenze base
Allegati base
```
