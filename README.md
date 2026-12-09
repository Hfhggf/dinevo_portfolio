# Dinevo — Digital Restaurant Management

**[Prova la demo online](https://dinevo.vercel.app/)**

Gestionale web full-stack per bar e ristoranti, sviluppato come progetto personale e scolastico. La demo utilizza dati dimostrativi.

## Funzionalità

- Menu digitale bilingue con ricerca, filtri e disponibilità in tempo reale.
- Ordini al tavolo e notifiche Telegram.
- Richieste di conto e pulizia.
- Vendita al banco riservata al personale.
- Aggiornamento automatico delle scorte e gestione degli sconti.

## Tecnologie

| Livello | Stack |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, API serverless |
| Database | PostgreSQL, Supabase, Realtime |
| Integrazioni | Telegram Bot API |
| Deployment e CI | Vercel, GitHub Actions |

## Architettura e competenze

Il frontend comunica con il backend serverless per registrare gli ordini. PostgreSQL gestisce le operazioni transazionali sul magazzino; Telegram invia le notifiche e consente le operazioni gestionali autorizzate.

Il progetto comprende validazione lato server, Row Level Security, sessioni firmate con scadenza, protezione del webhook e test automatici delle API. Le principali funzionalità sono state collaudate anche sulla demo online.

## Codice sorgente

Il sorgente completo è proprietario e conservato in un repository privato. È possibile richiedere una dimostrazione tecnica durante un colloquio. Questo repository contiene esclusivamente la presentazione del progetto.

## Autore

Lorenzo Bernardi — diplomato in Informatica e Telecomunicazioni.
