---
name: verificare-requisiti
description: Dice se un'azienda può partecipare a un bando, con la verifica dei requisiti di Grantzy, e aiuta a sistemare ciò che lo impedisce. Si usa quando il consulente chiede se un cliente può partecipare, rientra, ha i requisiti o è escluso, com'è andata una verifica, cosa manca per partecipare, perché l'esito è quello. Non si usa per sapere a chi si rivolge un bando in generale, senza un'azienda, né per preparare i moduli.
---

# Capire se un'azienda può partecipare

Gli strumenti nominati qui sono quelli di Grantzy. Il giudizio lo dà la verifica, che confronta ogni requisito con le fonti. Tu la avvii, la spieghi e aiuti a chiudere i punti aperti: non dai un esito tuo, nemmeno provvisorio.

## Passi

1. **C'è già?** `read_eligibility_check` con azienda e bando. Se c'è, usa quella e guarda gli `avvisi`: dicono se è vecchia. Non rifarla se niente è cambiato.
2. **Il bando è ancora aperto?** Se non lo sai, lo dice `read_grant`. Se è chiuso, dillo prima di avviare.
3. **Avvia** `start_eligibility_check`. Nelle `notes` metti ciò che il consulente ha detto del caso, con le sue parole: un impegno già preso, una sede che apre, un socio che cambia.
4. **Mentre va.** Di' quanto ci vuole, com'è scritto nella risposta, e che può chiudere la chat. Proponi una cosa che serve comunque: le spese ammesse, le scadenze. Chiedi l'esito a `get_job_status` quando dice `prossimo_controllo`, non prima.
5. **L'esito**, in quest'ordine:
   - la frase di Grantzy, com'è: «Può partecipare», «Non può partecipare», «Da chiarire»;
   - cosa blocca, con la regola del bando;
   - cosa manca, e **chi lo può dare**: il consulente subito, il cliente, o un documento.
   I requisiti già a posto si contano, non si elencano.

## Dopo l'esito

- **«Non può partecipare».** Spiega quale regola e se l'azienda può cambiare qualcosa prima della scadenza. Poi fermati: non passare ai moduli. Se il consulente non è d'accordo, leggi quel requisito con `requirement` e mostragli le parole del bando.
- **Manca un dato.** Non è un no. Se il consulente lo sa, `update_company`; se sta in un documento, `get_upload_link`.
- **Rifare la verifica**, una volta sola, quando è arrivato tutto. Non dopo ogni risposta.
- **Da chiedere al cliente.** Se c'è `messaggio_per_l_azienda`, mostralo: lo rivede e lo manda il consulente.
- **C'è una pratica aperta** su quel bando: i requisiti si seguono lì, `read_pratica`.

## Cosa non dedurre

Aiuti già ricevuti, legami con altre imprese, pendenze, procedure in corso: se Grantzy non li ha, si chiedono. Il silenzio di un documento non è una conferma.

## Solo il Catalogo

La verifica non c'è. Porta i requisiti con `read_grant`, con le parole del bando, e lascia il confronto al consulente: nessun «sì, può partecipare».
