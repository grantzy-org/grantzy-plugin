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

- Frasi concrete: cosa si compra, a cosa serve, cosa cambia.
- Dove manca un fatto scrivi `[DA COMPLETARE: cosa, e chi lo sa]`. Non riempirlo con una frase generica.
- Niente stime, quote di mercato, posti di lavoro o risparmi tuoi. Se ne serve uno, chiedi il numero e da dove viene.
- Importi, date e nomi delle spese uguali al resto della domanda.
- Sotto la sezione, in una riga, da dove vengono i numeri: documento e pagina.
- Rispetta la lunghezza del campo.

Correggi quella sezione finché gli va bene, poi passa alla successiva.

## 5. Nel modulo

Scrivi con `write_form_fields` solo il testo che il consulente ha approvato, dopo aver riletto il campo: un collega può averlo cambiato. Se restano dei `[DA COMPLETARE]`, non scriverlo: di' cosa manca. Poi dagli il link del modulo, per rileggerlo lì.

Se il campo non esiste, perché il modulo non c'è in Grantzy o il piano è solo il Catalogo, il testo resta in chat e lo porta il consulente: dillo. In quel caso i fatti li dà tutti lui.

## Dove fermarsi

Non promettere un punteggio. Puoi dire quali criteri il testo copre poco e quale fatto li rafforzerebbe.
