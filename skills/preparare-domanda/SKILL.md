---
name: preparare-domanda
description: Prepara la domanda di un'azienda per un bando, dai requisiti ai moduli alla cartella pronta da firmare. Si usa quando il consulente dice «prepariamo la domanda», chiede di compilare i moduli o gli allegati, di aprire o mandare avanti una pratica, cosa manca per presentare, cosa chiedere al cliente. Vale anche per la rendicontazione e le altre fasi. Non si usa per scegliere il bando né per scrivere da zero un testo lungo.
---

# Preparare la domanda

Gli strumenti nominati qui sono quelli di Grantzy. L'ordine conta: **prima i requisiti, poi i moduli**. Una domanda compilata bene per chi non può partecipare è lavoro buttato.

## 1. Da dove si riparte

Servono azienda e bando; se uno manca, chiedilo. Poi `read_pratica`: se la pratica c'è, si riprende da ciò che dice `adesso`; se non c'è, `read_grant` dice se il bando è ancora aperto. Se è chiuso dillo subito, e vai avanti solo se te lo chiede sapendolo.

Se c'è già una verifica con esito «Non può partecipare», dillo e chiedi se vuole andare avanti lo stesso.

## 2. La strada

**Chiede un modulo solo.** Solo quello. Se `read_pratica` dice che la pratica c'è già, il modulo si fa lì: `prepare_pratica` con l'`item` di quel modulo, così resta nella pratica e usa i documenti del suo progetto. Mai `fill_form` su una pratica aperta: farebbe un modulo suo, fuori dalla pratica. Se la pratica non c'è, `fill_form` e `read_form` per ciò che manca; non aprirla: proponi pratica e verifica in una riga, dopo.

**Chiede la domanda, o la pratica.** `open_pratica`: se l'azienda ha almeno un documento Grantzy parte da solo e fa insieme verifica e moduli; senza documenti parte al primo che arriva. `prepare_pratica` solo dove la pratica offre «Fai partire Grantzy», «Continua» o «Riprova». Mentre va, `read_pratica` mostra già le domande sul caso: falle subito. Finito, rileggi la pratica e riferisci i requisiti prima dei moduli.

**Se Grantzy risponde che in questo studio le pratiche non sono accese.** La stessa domanda si fa a pezzi:
1. `read_eligibility_check`; se non c'è, `start_eligibility_check`, e aspetta l'esito.
2. `fill_form`, un modulo per volta, cominciando dalla domanda. Se chiede quale modulo, scegli con il consulente quelli del suo caso.
3. `read_form` con `show` «empty» per i vuoti.

**Se il bando non ha moduli in Grantzy**, dillo. Dai fasi e documenti da `read_grant` e indica dove si fa la domanda.

Per le attese: di' il tempo che dà la risposta, di' che può chiudere la chat, e non controllare prima di `prossimo_controllo`.

## 3. Le domande

Raccoglile in un messaggio solo, non una alla volta: al massimo otto, prima quelle che decidono quali moduli servono. Dividile in due: ciò che **il consulente sa** e ciò che **va chiesto al cliente**, già scritto per girarglielo. Non chiedere ciò che Grantzy ha già o ciò che dipende da una risposta non ancora data.

Le risposte si scrivono con `answer_pratica`; senza pratica, o per correggere un valore, con `write_form_fields`. I documenti si portano da `get_upload_link`.

## 4. Cosa non inventare

- **Le dichiarazioni** (aiuti già ricevuti, imprese collegate, precedenti penali, antimafia, conflitti): solo da ciò che il consulente dice. Mai «no» perché non risulta niente.
- **Importi e date**: solo da un documento o dal consulente. Lo stesso importo dev'essere uguale in tutti i moduli; se non lo è, segnalalo.
- Un vuoto resta vuoto, con scritto cosa manca.
- Relazioni e descrizioni lunghe si scrivono a parte, sezione per sezione, con il suo sì.

## 5. Cosa resta al consulente

Rileggere, completare in Grantzy i codici fiscali, far firmare, inviare sul portale dell'ente. Quando è pronto, `get_download_link`; se la cartella non è completa di' cosa manca. `mark_pratica_filed` solo quando dice che l'ha presentata.

Chiudi ogni giro con tre righe: cosa è fatto, cosa manca e da chi, entro quando.

**Solo il Catalogo.** Moduli e pratiche non ci sono: prepara da `read_grant` l'elenco di fasi, documenti e scadenze.
