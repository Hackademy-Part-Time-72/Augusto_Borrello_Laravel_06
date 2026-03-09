# Progettazione Database – Schemi ER

## Descrizione

Questo progetto contiene la progettazione di tre diversi schemi di database relazionali tramite diagrammi ER (Entity Relationship).

Gli schemi rappresentano tre tipologie di applicazioni web:

* E-Commerce di una libreria
* Social Network
* Sito di annunci

L'obiettivo è comprendere come progettare le relazioni tra entità prima della creazione del database.

---

# 1. Schema Database – E-Commerce Libreria

Il primo schema rappresenta un sistema di vendita online di libri.

## Tabelle

### Utenti

Contiene i dati degli utenti registrati.

Campi principali:

* id (Primary Key)
* nome_completo
* email
* password
* data_nascita
* domicilio
* numero_telefono

### Libri

Contiene le informazioni sui libri disponibili.

Campi principali:

* id
* titolo
* autore
* anno_pubblicazione
* quantita_magazzino

### Ordini

Contiene gli ordini effettuati dagli utenti.

Campi principali:

* utente_id (Foreign Key)
* data_ordine
* stato_pagamento
* indirizzo_spedizione

## Relazioni

* Un utente può effettuare molti ordini (1:N)
* Un ordine può contenere più libri
* Un libro può comparire in più ordini

Questo genera una relazione molti-a-molti tra ordini e libri.

---

# 2. Schema Database – Social Network

Il secondo schema rappresenta la struttura di base di un social network.

## Tabelle

### Utenti

Contiene le informazioni degli utenti registrati.

Campi principali:

* id
* username
* email
* password
* foto_profilo

### Post

Contiene i contenuti pubblicati dagli utenti.

Campi principali:

* id
* utente_id
* contenuto
* data_pubblicazione

### Like

Tabella utilizzata per registrare i like ai post.

Campi principali:

* utente_id
* post_id
* data_like

## Relazioni

* Un utente può pubblicare molti post (1:N)
* Un utente può mettere like a molti post
* Un post può ricevere molti like

Questo crea una relazione molti-a-molti tra utenti e post.

---

# 3. Schema Database – Sito di Annunci

Il terzo schema rappresenta un sito di annunci online.

## Tabelle

### Utenti

Contiene i dati degli utenti che pubblicano annunci.

Campi principali:

* id
* nome_completo
* email
* password
* data_nascita

### Categorie

Rappresenta le categorie degli annunci.

Campi principali:

* id
* nome

Esempi di categorie:

* Auto
* Immobili
* Elettronica

### Annunci

Contiene gli annunci pubblicati dagli utenti.

Campi principali:

* id
* utente_id
* categoria_id
* titolo
* descrizione
* prezzo

## Relazioni

* Un utente può pubblicare molti annunci (1:N)
* Una categoria può contenere molti annunci (1:N)

---

# Conclusione

Questi schemi ER rappresentano la fase di progettazione di un database relazionale.

Attraverso le entità, le chiavi primarie e le relazioni è possibile definire la struttura dei dati prima dell'implementazione tramite SQL o framework come Laravel.
