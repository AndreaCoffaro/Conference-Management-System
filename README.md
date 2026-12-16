# Sistema di gestione delle conferenze

Progetto universitario di gruppo di Ingegneria del Software,
realizzato presso l'Università degli Studi di Palermo
nell'anno accademico 2024-2025.

## Obiettivo

Progettazione di un sistema per la gestione delle conferenze
scientifiche e dei processi di revisione degli articoli.

## Funzionalità progettate

- Gestione degli account e dei ruoli
- Creazione e gestione delle conferenze
- Sottomissione degli articoli
- Assegnazione dei revisori
- Gestione delle revisioni
- Gestione delle scadenze
- Pubblicazione degli articoli

## Progettazione

Il progetto comprende l'analisi dei requisiti, la definizione
dei casi d'uso, la modellazione UML, la progettazione
architetturale e la progettazione del database relazionale.

## Tecnologie e scelte architetturali

Java, JavaFX, SQLite, JDBC, UML, architettura a tre livelli,
Repository e pattern DAO.

## Documentazione

- [RAD - Requirements Analysis Document](documentation/RAD.pdf)
- [SDD - System Design Document](documentation/SDD.pdf)
- [ODD - Object Design Document](documentation/ODD.pdf)

Il repository contiene la documentazione progettuale.
Non comprende un'implementazione eseguibile del sistema.

## Percorso di lettura

Per un primo inquadramento partire dal documento SDD (31 pagine), quindi consultare RAD (163 pagine) per i requisiti e ODD (15 pagine) per la progettazione a oggetti.

```mermaid
flowchart TD
    A["Interfaccia JavaFX"] --> B["Logica applicativa Java"]
    B --> C["Repository e DAO"]
    C --> D["JDBC"]
    D --> E["SQLite"]
```

Lo schema sintetizza i livelli progettati. I dettagli sono descritti nei PDF collegati sopra.
