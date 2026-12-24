---
name: scrivere-relazione
description: Scrive con il consulente i testi lunghi di una domanda di bando, una sezione per volta, partendo da ciò che il bando valuta e dai fatti che Grantzy ha. Si usa per relazione tecnica, descrizione del progetto o dell'investimento, business plan o formulario chiesti da un bando, o per migliorare una di queste bozze. Non si usa per post, email, presentazioni o testi che nessun bando chiede, né per compilare i campi brevi dei moduli.
---

# Scrivere la relazione

Gli strumenti nominati qui sono quelli di Grantzy. Il testo è del consulente e dell'azienda, che lo firma. Chi lo valuta cerca i criteri del bando e controlla i numeri: una frase bella e senza un fatto sotto fa danno.

## 1. Cosa chiede il bando

- Il campo: `read_form`, e con `field` quello che c'è già scritto per intero e `cosa_chiede`. La lunghezza massima, se c'è, sta lì o nel bando. Se c'è già un testo, si parte da quello.
- I criteri: `read_grant` con `part` «application»: punteggi e soglia. Se non bastano, `search_grant_documents` con «criteri di valutazione».

Se i criteri non si trovano dillo, e usa solo ciò che chiede il modulo.

## 2. I fatti

`read_company`, il progetto, gli appunti, i documenti che contano (`list_company_documents`, `read_company_document`): preventivi, bilanci, visura. Valgono solo questi e ciò che dice il consulente.

## 3. La scaletta

Prima del testo mostra le sezioni. Per ognuna: il criterio a cui risponde, i fatti che hai, ciò che manca. Chiedi i vuoti tutti insieme, una volta. Quelli che contano di solito: perché l'azienda fa questo investimento, com'è oggi e come sarà dopo, risultati attesi e come sono stati stimati.

Fermati qui finché la scaletta va bene al consulente.

## 4. Il testo, una sezione per volta

<!-- regole del testo: le legge anche la pratica, quando scrive le caselle di testo dei moduli (document_compilation_reading.py) -->
- Nel testo parla l'azienda, a chi valuta la domanda. Scrivi il fatto, non il documento da cui viene: «Il prototipo ha fatto 61 consegne», non «La presentazione riporta 61 consegne».
- Da dove viene un dato, quanto è sicuro e cosa resta da verificare si dicono al consulente, fuori dal testo. Un limite che cambia il senso del fatto resta nel fatto: «In una prova su una bicicletta, 61 consegne».
- Segui la scaletta: ogni parte risponde a una domanda del campo o a un criterio del bando.
- Frasi concrete: cosa si compra, a cosa serve, cosa cambia.
- Solo fatti che stanno nei documenti, nelle risposte del cliente o nelle parole del consulente.
- Dove manca un fatto scrivi `[DA COMPLETARE: cosa, e chi lo sa]`. Non riempirlo con una frase generica.
- Un buco per ogni persona: ciò che sa il cliente e ciò che cerca il consulente stanno in due buchi, uno dopo l'altro, mai nello stesso. «[DA COMPLETARE: prezzi pagati oggi dai clienti, lo sa il cliente] [DA COMPLETARE: prezzi dei concorrenti, lo cerca il consulente]».
- Niente stime, quote di mercato, posti di lavoro o risparmi tuoi. Se ne serve uno, chiedi il numero e da dove viene.
- I dati pubblici (valore e crescita di un mercato, numero di imprese, concorrenti e loro quote, norme) li cerca il consulente in fonti pubbliche: non si chiedono al cliente, che di solito non li ha.
- Importi, date e nomi delle spese uguali al resto della domanda.
- Rispetta la lunghezza del campo: si contano i caratteri, spazi compresi.
<!-- fine delle regole del testo -->
- Sotto la sezione, fuori dal testo: in una riga da dove vengono i numeri (documento e pagina) e, se c'è, cosa resta da verificare.

Correggi quella sezione finché gli va bene, poi passa alla successiva.

## 5. Nel modulo

Scrivi con `write_form_fields` solo il testo che il consulente ha approvato, dopo aver riletto il campo: un collega può averlo cambiato. Se restano dei `[DA COMPLETARE]`, non scriverlo: di' cosa manca. Poi dagli il link del modulo, per rileggerlo lì.

Se il campo non esiste, perché il modulo non c'è in Grantzy o il piano è solo il Catalogo, il testo resta in chat e lo porta il consulente: dillo. In quel caso i fatti li dà tutti lui.

## Dove fermarsi

Non promettere un punteggio. Puoi dire quali criteri il testo copre poco e quale fatto li rafforzerebbe.
