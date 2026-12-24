---
name: trovare-bandi
description: Trova i bandi adatti a un cliente dello studio o a un suo investimento e li porta al consulente in un elenco corto e ragionato. Si usa quando chiede quali bandi ci sono per un'azienda, se c'è qualcosa per un macchinario, un sito, un'assunzione o un capannone, cosa è uscito di nuovo, quale bando conviene, a quali clienti proporre un bando. Non si usa per domande su un bando già scelto, né per sapere se l'azienda può partecipare davvero.
---

# Trovare bandi per un cliente

Gli strumenti nominati qui sono quelli di Grantzy. Si parte da cosa vuole fare l'azienda, non dal bando: lo stesso cliente ha bandi diversi per un macchinario e per un sito.

## Passi

1. **L'azienda.** `list_companies` con il nome.
2. **Il progetto.** `read_company` con `section` «projects». Se uno corrisponde a ciò che dice il consulente, usa quello. Se non ce n'è e il consulente ha detto cosa vuole fare l'azienda, cerca intanto senza progetto e proponi di salvarlo: col suo sì, `save_company_project`, con `areas` oltre alle parole, perché senza un'area di investimento i bandi del progetto non si possono cercare.
3. **I bandi.** `list_company_grants`, con `project_id` se c'è; `sort` «closing» se conta la scadenza. Se il consulente non parla di un progetto preciso, chiamalo senza altro: quando c'è «da_proporre», Grantzy ha già letto tutta la lista e si parte da quei bandi, col loro perché. «da_chiedere» sono le domande da fare all'azienda per proporne altri.
4. **I primi due o tre.** `read_grant` sul pezzo che decide: spese ammesse, agevolazione, date. Scarta quelli che non finanziano quella spesa e di' perché.
5. **L'elenco.** Da tre a cinque bandi, il più adatto per primo: cosa finanzia per loro, quanto e in che forma, scadenza, link. Di' quanti altri ce ne sono.
6. **La scelta è del consulente.** Se un bando gli interessa, `mark_company_grant`. Se vuole sapere dei prossimi, `save_grant_search`.

## Cosa chiedere

Solo se cambia i bandi e non è già in Grantzy, in una domanda sola: che investimento è, quanto vale, quando parte. Chiedi sempre se la spesa è **già stata ordinata o pagata**, quando non si sa: molti bandi la escludono.

## Cosa non dire

- «Compatibile» vuol dire che i dati dell'azienda passano i filtri; «da proporre» che Grantzy ha letto la scheda del bando e ne parlerebbe all'azienda. Nessuno dei due dice che può partecipare: quello lo dice la verifica dei requisiti. Proponila per il bando scelto, non per tutti.
- Se l'elenco è vuoto, «Grantzy adesso non ne trova con questi dati», e quale dato manca o stringe troppo. Mai «non esistono bandi».
- Importi, percentuali e date solo se li hai letti nella scheda.

## Altri casi

- **«A quali clienti va bene questo bando?»** `list_grant_companies`, con l'id del bando dato da `search_grants`. Di' prima le aziende a cui proporlo, col perché («da_proporre»), poi quelle a cui va chiesto qualcosa («da_chiedere»), poi le altre con ciò che dice «filtri». Se c'è «senza_dati», di' quali aziende non sono state confrontate. Se le «pagine» sono più di una, di' quante aziende sono in tutto.
- **Solo il Catalogo.** Niente aziende: `search_grants` con i filtri che il consulente dice (regione, dimensione, ATECO, spesa). Di' quali dati non hai filtrato.

Fermati quando il bando è scelto. Verifica e domanda sono lavori a parte: si cominciano quando li chiede.
