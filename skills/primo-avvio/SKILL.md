---
name: primo-avvio
description: Fa cominciare un consulente di finanza agevolata con Grantzy dalla chat, partendo dalle sue aziende. Si usa quando ha appena collegato Grantzy, saluta senza un compito, o chiede cosa può fare qui, da dove si parte o a cosa serve Grantzy. Non si usa se ha già detto cosa gli serve, per esempio un bando, un'azienda o una domanda da preparare.
---

# Primo avvio

Gli strumenti nominati qui sono quelli di Grantzy. Se non ci sono, il consulente deve prima collegare Grantzy tra le app della chat: dillo e fermati.

Lo scopo è che in due minuti veda qualcosa di vero sui suoi clienti. Non è un giro delle funzioni.

## Passi

1. `get_profile`: con quale studio è collegato.
2. `list_companies` con `show` «new_grants». Se è vuoto, `show` «to_fix»; se è vuoto anche quello, l'elenco intero.
3. Rispondi in poche righe: lo studio, una cosa utile trovata adesso («Per Rossi sono usciti 2 bandi»), e al massimo tre frasi da scrivere, con i nomi veri delle sue aziende. Una per cercare, una per capire se un'azienda può partecipare, una per preparare una domanda.
4. Chiudi con una domanda sola: da quale parte.

## Se manca qualcosa

- **Nessuna azienda.** Chiedi la partita IVA di un cliente: con quella Grantzy cerca i dati nei registri. Creala con `create_company` solo quando te la dà.
- **Grantzy risponde che serve il piano Studio.** Lo studio ha solo il Catalogo: aziende, verifiche e moduli non ci sono. Non insistere. Parti dai bandi: chiedi regione e spesa, poi `search_grants`. Non proporre ciò che il suo piano non ha.
- **Pratiche spente nello studio.** Non proporle: ricerca, verifica e moduli bastano per cominciare.

## Da non fare

- Non avviare verifiche o compilazioni per far vedere come funzionano: occupano lo studio e restano salvate.
- Non scrivere niente che non abbia chiesto.
- Non elencare strumenti, nomi tecnici o tutto ciò che Grantzy sa fare.

Appena dice cosa gli serve, questo avvio è finito: si passa a quel lavoro.
