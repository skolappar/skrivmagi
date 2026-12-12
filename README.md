# Skrivmagi

Skriv magiska sagor! Välj kort med karaktär, plats, tid, känsla och problem – Skrivaren hjälper dig att bygga meningarna i inledning, huvuddel och avslutning. Lyssna på sagan med en svensk röst, få tips och spara den på enheten. Gratis, utan konto och utan nät.

![Skrivmagi](public/kort.png)

**Spela:** https://skrivmagi.skolappar.org · **På Skolappar:** [skolappar.org/app/skrivmagi](https://www.skolappar.org/app/skrivmagi) · öppen källkod (MIT)

## Om appen

De som använder appen blir snabbt mycket bätte på och förstå hur man skriver inspirerande historior och sagor, ett bättre innehåll som engagerar med tydlig inledning, huvuddel och avslut.

## Läroplanen

Skrivmagi följer Lgr22 och tränar det här centrala innehållet:

- **Svenska, åk 1–3 – Läsa och skriva:** Gemensamt och enskilt skrivande. Strategier för att skriva ord, meningar och olika typer av texter med anpassning till deras uppbyggnad och språkliga drag. Skapande av texter där ord och bild samspelar, såväl med som utan digitala verktyg. (SV.1-3.1.3)
- **Svenska, åk 1–3 – Texter:** Berättande texters budskap, uppbyggnad och innehåll. Hur en berättande text kan organiseras med inledning, händelseförlopp och avslutning samt personbeskrivningar. (SV.1-3.3.2)

## Om Skolappar

Skrivmagi är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Skrivmagi körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Tre sätt att skriva**:
  - *Pussel*: välj kort och tryck på knappen, så blir det en saga.
  - *Halv*: Skrivaren skriver början och du skriver resten.
  - *Fritt*: skriv helt själv och få tips.
- **Kortlek** med 122 kort i fem kategorier och tre svårighetsnivåer.
- **Skriv texten åt mig**: Skrivaren bygger meningar av korten med mallar och variation.
  Det är ingen AI-modell och inget nätanrop.
- **Skrivarens blick på texten**: när du skrivit en bit visar appen vad som redan är bra
  och vad du kan lägga till. Antal ord räknas medan du skriver.
- **Läs sagan** med en enkel bild till varje del. Bilden ritas i webbläsaren utifrån
  korten och tiden på dygnet.
- **Läs upp** en del med webbläsarens svenska röst, om den finns.
- **Mina sagor**: sparade sagor som du kan öppna igen eller ta bort.

## Kom igång

```bash
npm install
npm run dev        # utvecklingsserver
npm run build      # produktionsbygge till dist/
npm run build:dev  # bygge i utvecklingsläge
npm run preview    # förhandsgranska bygget
npm run lint       # eslint
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t skrivmagi .
docker run --rm -p 8080:8080 skrivmagi
```

Bygget serveras av nginx med `deploy/nginx.conf`.

## Integritet

- Inget konto, ingen inloggning, inga kakor och ingen analys.
- Inga anrop till externa servrar. Text, bilder och tips skapas lokalt i webbläsaren.
- Uppläsningen använder webbläsarens inbyggda talsyntes (`speechSynthesis`).
- Typsnittet Fredoka följer med appen (`public/fonts/`).
- Sagorna sparas bara i `localStorage` under nyckeln `skrivmagi:sagor`. Rensa webbläsardata
  så är de borta.

## Struktur

```
index.html              startskärm, metadata
src/
  pages/Hem.tsx         startsida med de tre skrivsätten
  pages/Skapa.tsx       skrivvyn: kort, nivåer, text och tips
  pages/Saga.tsx        läsvyn med bilder och uppläsning
  pages/MinaSagor.tsx   sparade sagor
  data/kort.ts          kortleken
  lib/skrivaren.ts      textmaskinen och tipsen, helt lokal
  lib/illustration.ts   ritar scenbilder som SVG
  lib/ljud.ts           uppläsning med webbläsarens röst
  lib/lager.ts          sparade sagor i localStorage
deploy/nginx.conf       nginx-konfiguration för containern
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
