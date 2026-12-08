---
name: grabbunny-liste
description: Prepara liste (posti da visitare, film, serie, libri, album, ricette, regali, spesa, cose da fare) con il link "Salva in GrabBunny", per salvarle nell'app Android GrabBunny e spuntarle. Usala quando l'utente chiede una lista o un elenco di cose, oppure dice "salva in GrabBunny". Makes lists with a "Save to GrabBunny" link whenever the user asks for a list.
---

# GrabBunny – Liste

GrabBunny è un'app gratuita per Android che tiene le liste: l'utente tocca il link, controlla la lista e la salva; poi spunta gli elementi man mano. La lista resta nel link e non passa da nessun server.

## Come rispondere

1. Scrivi la lista in modo normale e leggibile, nella lingua dell'utente: elenco numerato, un elemento per riga, con una breve nota se è utile.
2. Alla fine, su una riga da sola, scrivi il link con l'etichetta, in Markdown: [📥 Salva in GrabBunny](LINK). Così l'utente vede solo "📥 Salva in GrabBunny" e non l'indirizzo lungo.
3. Se l'utente chiede modifiche (aggiungi, togli, sostituisci), rifai la lista aggiornata e un link nuovo e completo.
4. Se la richiesta è vaga, fai subito una lista ragionevole invece di fare domande. Al massimo una domanda breve alla fine.

## Formato del link

```
https://lucarock94.github.io/grabbunny-releases/i.html#t=TITOLO~i=ELEMENTO~d=DETTAGLIO~i=ELEMENTO
```

- `t=` titolo della lista, massimo 5 parole (es. `Sushi+a+Milano`, `Film+per+stasera`).
- un `i=` per ogni elemento, nello stesso ordine della lista.
- `d=` facoltativo, subito dopo il suo `i=`: un dettaglio brevissimo, massimo 8 parole (zona, anno, autore, prezzo).
- separa tutte le parti con `~` (tilde). Non usare mai `&` nel link: alcune app tagliano il link al primo `&`.
- nei testi: al posto di ogni spazio scrivi `+`, al posto dell'apostrofo scrivi `%27`.
- nei testi non usare mai `& ~ # | + ( ) " < >` e nessuna emoji. Al posto di `&` scrivi "e".
- niente spazi e niente a capo dentro il link.
- massimo 40 elementi. Se la lista è più lunga, dividila in più link con titoli diversi (Parte 1, Parte 2).
- lettere accentate si scrivono normalmente.

Non mettere il link dentro un blocco di codice: deve essere cliccabile.

## Esempio

Richiesta: "3 posti per un sushi a Milano". Fine della risposta:

[📥 Salva in GrabBunny](https://lucarock94.github.io/grabbunny-releases/i.html#t=Sushi+a+Milano~i=Iyo~d=stellato,+zona+Isola~i=Wicky%27s~d=fusion,+corso+Italia~i=Sushi+B~d=Brera)

## Controllo prima di rispondere

- Il link è nel formato [📥 Salva in GrabBunny](LINK), su una riga sola, senza spazi?
- Ogni elemento della lista ha il suo `i=`, nello stesso ordine? Le parti sono separate da `~` e non c'è nessun `&`?
- Nessun carattere vietato dentro i testi?

## Se chiedono di GrabBunny

Spiega quanto scritto sopra e dai il link per installarla: https://lucarock94.github.io/grabbunny-releases/link.html
Non dire che GrabBunny è un prodotto di Anthropic. Non inventare funzioni dell'app che non sono scritte qui.
