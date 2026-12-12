# Fyndlådan – vad berättar fyndet om livet förr?

Fyndlådan – vad berättar fyndet om livet förr? is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://fyndladan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/fyndladan

> Gräv fram ett fynd och läs det som en historisk källa: vad är det, vilken tid kommer det från och vad berättar det om livet i Norden 800–1500? 15 fynd i tre nivåer, stjärna för rätt på första försöket, fel kostar ingenting.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Gräv fram ett fynd och läs det som en historisk källa: vad är det, vilken tid kommer det från och vad berättar det om livet i Norden 800–1500? 15 fynd i tre nivåer, stjärna för rätt på första försöket, fel kostar ingenting.

![Fyndlådan – vad berättar fyndet om livet förr?](public/kort.png)

**Spela:** https://fyndladan.skolappar.org · **På Skolappar:** [skolappar.org/app/fyndladan](https://www.skolappar.org/app/fyndladan) · öppen källkod (MIT)

## Om appen

Fyndlådan tränar historisk källanvändning i historia åk 4–6. Ett arkeologiskt fynd ritas i mitten av skärmen och barnet väljer bland tre kort. Nivå 1 – Fyndet: runsten, arabiska silvermynt, kogg, kloster och en våg med vikter; vad har arkeologerna egentligen grävt fram? Nivå 2 – Tiden: fyndet ska placeras i vikingatid 800–1050, tidig medeltid 1050–1300 eller sen medeltid 1300–1500. Nivå 3 – Berättelsen: vad säger fyndet om kristnandet, kungamakten, Hansan och pilgrimsfärderna? Varje svar får en förklaring som också läses upp som förinspelad röst. Fel svar kostar ingenting: en ledtråd, och efter två fel pulserar rätt kort. Ingen klocka, inget som tar slut, 15 stjärnor. Alla bilder är ritade i kod, appen har inga länkar ut och sparar inga uppgifter om barn. Källor: Historiska museet och Skolverkets kursplan i historia, angivna i appens vuxenruta tillsammans med de ordagranna Lgr22-punkterna.

## Läroplanen

Fyndlådan följer Lgr22 och tränar det här centrala innehållet:

- **Historia, åk 4–6 – Kulturmöten och statsbildning i Norden, cirka 800–1500:** Nordens kulturmöten med andra delar av världen genom vikingars resor och medeltidens handelssystem. (HI.4-6.1.1)
- **Historia, åk 4–6 – Kulturmöten och statsbildning i Norden, cirka 800–1500:** Statsbildning och kristendomens etablerande i Norden samt konsekvenser av dessa förändringar. (HI.4-6.1.2)
- **Historia, åk 4–6 – Kulturmöten och statsbildning i Norden, cirka 800–1500:** Vad historiska källor är, till exempel arkeologiska fynd, texter, muntliga berättelser och digitalt material, och hur de kan användas för att ge kunskaper om det förflutna. (HI.4-6.1.4)

## Om Skolappar

Fyndlådan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Fyndlådan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Varför den finns

Katalogen hade ingen app i historia för åk 4–6, trots att ämnet har ett tydligt
centralt innehåll om Nordens kulturmöten, kristnandet och historiska källor.
Fyndlådan tränar just källanvändning: barnet möter ett fynd, tidsbestämmer det
och läser vad det berättar.

## Nivåer

1. **Fyndet** – runsten, arabiska silvermynt, kogg, kloster, våg med vikter.
2. **Tiden** – vikingatid 800–1050, tidig medeltid 1050–1300, sen medeltid 1300–1500.
3. **Berättelsen** – vad fyndet säger om kristnande, kungamakt, Hansan och pilgrimsfärder.

## Källor

Fakta är hämtade från Historiska museet och Skolverkets kursplan i historia för åk 4–6.
Röst: OmniVoice (CC BY-NC), förinspelad som mp3 i `public/ljud/`.

## Verktyg

- `verify.cjs` – kontrollerar uppgifter, mp3-täckning och att Lgr22-citaten är ordagranna.
- `mp3.py` – genererar rösten (kräver `SHIPHOLM_API_KEY`).
- `gor_ikon.py` – ikoner och og-bild.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
