# Pusselmagi

Pussel för barn där bitarna dras på plats med fingret. Fyra teman – djur, rymden, natur och sagor – och bilderna ritas i webbläsaren, så inget hämtas utifrån. Fungerar utan konto och utan nät.

![Pusselmagi](public/kort.png)

**Spela:** https://pusselmagi.skolappar.org · **På Skolappar:** [skolappar.org/app/pusselmagi](https://www.skolappar.org/app/pusselmagi) · öppen källkod (MIT)

## Läroplanen

Pusselmagi är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

## Om Skolappar

Pusselmagi är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Pusselmagi körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Fyra teman**: Djur, Rymden, Natur och Sagor.
- **En ny bild varje gång**: en tecknad bild ritas fram i webbläsaren för valt tema.
- **Åtta svårighetsnivåer**, från Lätt (2×2) till Legend (6×6). Nästa nivå låses upp när du
  klarar den högsta du har.
- **Hoppa fram** genom att lösa ett gångertal – då låses en senare nivå upp direkt.
- Bitarna **snäpper fast** när de ligger rätt.
- **Stjärnor och poäng** efter tid; beröm när pusslet är klart.
- Ljudeffekter skapas i webbläsaren (Web Audio) och kan stängas av.

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver på port 3000
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t pusselmagi .
docker run --rm -p 8080:8080 pusselmagi
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen inloggning, inga kakor, ingen analys, inga AI-tjänster.
- Inga anrop till externa servrar. Bilderna ritas som SVG i webbläsaren och typsnittet Fredoka
  ligger i `public/fonts/`.
- Poäng, stjärnor, antal pussel och upplåst nivå sparas i `localStorage` under
  `pusselMagiStats`.

## Struktur

```
App.tsx                    menyer, nivåer, spelplan, poäng, ljud
lib/artwork.ts             ritar pusselbilder och skapar beröm lokalt
services/praiseService.ts  kopplar beröm och teman
components/PuzzlePiece.tsx en pusselbit
components/Confetti.tsx    konfetti
deploy/nginx.conf          nginx-konfiguration
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
