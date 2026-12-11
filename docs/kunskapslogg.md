# Kunskapslogg – Garen Markarian

## Sammanfattningstabell

| Kursmål | Post i vecka | Var det syns i mitt arbete | Siktar på VG |
|---|---|---|---|
| Fullstack 4 – Ramverk | 38 | PR #60, PR #234 | – |
| Fullstack 5 – Routing och state | 39 | Behöver kompletteras | – |
| Cloud 3 – CI | 39 | PR #60, .github/workflows/ci.yml | – |
| Fullstack 3 – TypeScript | 40 | PR #60, PR #131 | – |
| Cloud 5 – Kvalitetssäkring | 40 | PR #60 | – |
| Cloud 6 – Testning | 40 | PR #183, PR #234 | – |
| Fullstack 1 – NoSQL | 41 | PR #88, docker-compose.yml (delvis) | – |
| Cloud 4 – Docker | 41 | PR #88, docker-compose.yml | – |
| Fullstack 2 – GraphQL | 42 | PR #131, client/codegen.ts | – |
| Cloud 1 – Hostinglösningar | 44 | Behöver kompletteras | – |
| Cloud 2 – Serverless | 45 | PR #158, functions/ | – |
| Fullstack 8 – OWASP | 46 | PR #183, docs/security.md | – |
| Fullstack 9 – Headless CMS | 47 | Behöver kompletteras | – |
| Fullstack 6 – Rendering | 48 | Behöver kompletteras | – |
| Fullstack 7 – Prestanda och struktur | 48 | Behöver kompletteras | – |
| Fullstack 19 – Tekniska val | 49 | PR #88, PR #131, PR #183 (delvis) | Nej |

---


## Vecka 38 – Ramverket och arbetssättet

**Kursmål:** Fullstack 4

### Vad jag förstått

**Fullstack 4:**

- Skillnaden mellan Vue och React och hur de använder komponenter.
- Hur Vue använder templates, script och reaktivitet.
- Hur Git-branches, issues och pull requests används i grupparbete.
- Hur man arbetar med separata branches utan att direkt påverka main.

### Var det syns i mitt arbete

Fullstack 4: PR #60 (typkontroll i Vue-klienten), PR #234 (GuideDetailView.vue).

### Kvar att förstå

Hur man strukturerar större Vue-applikationer och återanvänder komponenter på ett effektivt sätt.

### Siktar på VG

Nej.

## Vecka 39 – Routing, state och CI

**Kursmål:** Fullstack 5 · Cloud 3

### Vad jag förstått

**Fullstack 5:**

- Vue Router används för att navigera mellan olika sidor utan att ladda om hela applikationen.
- Pinia används för att hantera gemensam data mellan komponenter, exempelvis användarens inloggning.

**Cloud 3:**

- CI används för att automatiskt kontrollera koden när utvecklare skickar in ändringar.
- GitHub Actions gör att alla utvecklare får samma kvalitetskontroller.
- En pipeline kan stoppa bygget om en kontroll misslyckas.

### Var det syns i mitt arbete

Fullstack 5: Individuellt bevis behöver kompletteras.

Cloud 3: [PR #60](https://github.com/DaniilGurski/utpost/pull/60), `.github/workflows/ci.yml`.

### Kvar att förstå

Hur man använder Pinia och route guards i praktiken.

### Siktar på VG

Nej.

---

## Vecka 40 – TypeScript och kvalitetssäkring

**Kursmål:** Fullstack 3 · Cloud 5, 6

### Vad jag förstått

**Fullstack 3:**

- TypeScript hjälper oss att upptäcka typfel innan applikationen körs.
- Gemensamma typer gör det enklare för frontend och backend att arbeta med samma datastruktur.

**Cloud 5:**

- ESLint upptäcker kodproblem och brott mot kodregler.
- Prettier säkerställer att alla följer samma formateringsregler.
- Typkontroll kan automatiseras genom GitHub Actions.

**Cloud 6:**

- Enhetstester kontrollerar att funktioner ger förväntade resultat.
- Regressionstester hjälper oss att förhindra att tidigare lösta problem kommer tillbaka.
- Automatiserade tester gör att fel kan upptäckas innan koden byggs vidare.

### Var det syns i mitt arbete

Fullstack 3: [PR #60](https://github.com/DaniilGurski/utpost/pull/60), [PR #131](https://github.com/DaniilGurski/utpost/pull/131).

Cloud 5: PR #60, typecheck-steget i `.github/workflows/ci.yml`.

Cloud 6: [PR #183](https://github.com/DaniilGurski/utpost/pull/183), [PR #234](https://github.com/DaniilGurski/utpost/pull/234).

### Kvar att förstå

Hur man skriver mer omfattande tester och säkerställer att viktiga delar av applikationen täcks.

### Siktar på VG

Nej.

---

## Vecka 41 – NoSQL och containrar

**Kursmål:** Fullstack 1 · Cloud 4

### Vad jag förstått

**Fullstack 1:**

- Skillnaden mellan PostgreSQL och MongoDB är att PostgreSQL lagrar data i tabeller medan MongoDB lagrar data i dokument.
- MongoDB passar bra för data som kan ha varierande struktur.
- PostgreSQL passar bra när data har tydliga relationer och behöver följa en bestämd struktur.

**Cloud 4:**

- Docker gör att applikationen kan köras i samma miljö på olika datorer.
- Docker Compose gör det möjligt att starta flera tjänster tillsammans.
- Healthchecks kontrollerar att tjänsterna är redo innan beroende tjänster startas.
- Volymer gör att databasens innehåll finns kvar även när containern tas bort och återskapas.

### Var det syns i mitt arbete

Fullstack 1: [PR #88](https://github.com/DaniilGurski/utpost/pull/88), konfiguration av MongoDB och PostgreSQL i `docker-compose.yml`.

Cloud 4: PR #88, Docker Compose, healthchecks, volymer och `.env.example`.

### Kvar att förstå

Hur man väljer mellan olika dokumentmodeller i MongoDB och hur Docker-nätverk fungerar mer detaljerat.

### Siktar på VG

Nej.

---

## Vecka 42 – GraphQL

**Kursmål:** Fullstack 2

### Vad jag förstått

**Fullstack 2:**

- GraphQL gör att klienten kan fråga efter exakt den data som behövs.
- Till skillnad från REST använder GraphQL vanligtvis en gemensam endpoint för olika operationer.
- Queries används för att läsa data och mutations används för att ändra data.
- Ett GraphQL-schema beskriver vilka typer och operationer som finns tillgängliga.

### Var det syns i mitt arbete

[PR #131](https://github.com/DaniilGurski/utpost/pull/131), GraphQL Code Generation och användning av API:ets schema i `client/codegen.ts`. Arbetet genomfördes vecka 43.

### Kvar att förstå

Hur resolvers och DataLoader fungerar och hur man undviker onödiga databasförfrågningar.

### Siktar på VG

Nej.

---

## Vecka 43 – GraphQL i klienten

**Kursmål:** Fri post – GraphQL i klienten

### Vad jag förstått

- GraphQL Code Generator kan automatiskt skapa TypeScript-typer utifrån API:ets GraphQL-schema och klientens queries.
- Genererade typer minskar risken för att klienten använder fel datatyper.
- Kodgenerering kan kombineras med typkontrollen så att typerna uppdateras innan kontrollen körs.
- Prettier kan automatiskt formatera de genererade filerna så att de följer projektets kodregler.

### Var det syns i mitt arbete

[PR #131](https://github.com/DaniilGurski/utpost/pull/131):

- `client/codegen.ts`
- `client/src/gql/`
- `client/package.json`
- `package.json`

Jag lade till GraphQL Code Generation och kopplade det till projektets typecheck.

### Kvar att förstå

Hur caching fungerar i GraphQL-klienten och när nya anrop till API:et behöver göras.

### Siktar på VG

Nej.

---

## Vecka 44 – Hosting och moln

**Kursmål:** Cloud 1

### Vad jag förstått

**Cloud 1:**

- Hosting innebär att applikationen körs på en server så att andra användare kan komma åt den.
- Molntjänster gör det möjligt att driftsätta applikationer utan att själva hantera den fysiska infrastrukturen.
- Azure Container Apps gör det möjligt att köra containerbaserade applikationer i molnet.
- GitHub Actions kan automatisera driftsättningen till Azure.
- Miljövariabler gör att konfiguration kan hanteras separat från källkoden.

### Var det syns i mitt arbete

Teamets `.github/workflows/ci.yml` innehåller driftsättningen till Azure.

PR #88 visar mitt arbete med containerkonfigurationen som ligger till grund för containerbaserad drift.

Individuellt bevis för själva molndriften behöver kompletteras.

### Kvar att förstå

Hur Azure hanterar skalning, kostnader och konfiguration av produktionsmiljöer.

### Siktar på VG

Nej.

---

## Vecka 45 – Serverless

**Kursmål:** Cloud 2

### Vad jag förstått

**Cloud 2:**

- Serverless innebär att molnplattformen hanterar servermiljön åt oss.
- Azure Functions gör det möjligt att köra en funktion när den exempelvis får ett HTTP-anrop.
- Genom att flytta CPU-tung bildbehandling till en separat funktion behöver API:et inte utföra hela beräkningen i sin egen process.
- En kallstart kan uppstå när en ny instans behöver startas, vilket kan göra det första anropet långsammare.
- En nackdel är att delar av konfigurationen kan bli beroende av en specifik molnplattform.

### Var det syns i mitt arbete

[PR #158](https://github.com/DaniilGurski/utpost/pull/158):

- `functions/src/image.js`
- `functions/src/process-image.js`
- `functions/package.json`

Jag arbetade med att få bildbehandlingen att fungera lokalt som en Azure Function.

### Kvar att förstå

Hur Azure Functions skalas i produktion och hur kostnaden påverkas av antalet anrop. Jag behöver även förstå skillnaden mellan Azure Functions och Serverless Framework bättre.

### Siktar på VG

Nej.

---
## Vecka 46 – OWASP

**Kursmål:** Fullstack 8

### Vad jag förstått

**Fullstack 8:**

- OWASP beskriver vanliga säkerhetsrisker inom webbutveckling.
- Broken Access Control innebär att användare kan komma åt eller ändra information som de inte har behörighet till.
- Autentisering kontrollerar vem användaren är, medan auktorisering kontrollerar vad användaren får göra.
- Zod används för att validera inkommande data innan den behandlas av API:et.
- CORS styr vilka andra origins som webbläsaren tillåter att läsa svar från API:et.
- Regressionstester hjälper oss att säkerställa att tidigare säkerhetsproblem inte kommer tillbaka.

### Var det syns i mitt arbete

[PR #183](https://github.com/DaniilGurski/utpost/pull/183):

- `api/src/routes/guides.ts`
- `api/src/lib/schemas.js`
- `api/src/routes/routes.test.js`
- `docs/security.md`

Jag implementerade autentisering, rollkontroll och validering för uppdatering av guider. Jag tog även bort den generella CORS-konfigurationen och lade till säkerhetstester.

### Kvar att förstå

Hur man skyddar en applikation ytterligare genom rate limiting och säkrare hantering av tokens.

### Siktar på VG

Nej.

---

## Vecka 47 – Headless CMS

**Kursmål:** Fullstack 9

### Vad jag förstått

**Fullstack 9:**

- Ett headless CMS separerar innehållet från frontendapplikationen.
- Redaktörer kan uppdatera innehåll utan att utvecklarna behöver ändra källkoden.
- Innehållet hämtas genom ett API och presenteras av klienten.
- I vårt projekt används Contentful för innehåll som exempelvis guider och notiser.
- Caching kan minska antalet API-anrop, medan webhooks kan användas för att meddela applikationen när innehåll uppdateras.

### Var det syns i mitt arbete

Teamets arbete finns i `docs/decisions/cms.md`.

PR #234 visar mitt arbete i `GuideDetailView.vue`, där befintligt CMS-innehåll presenteras tillsammans med den nya gångtidsfunktionen. Jag implementerade däremot inte själva CMS-integrationen.

Individuellt bevis för CMS behöver kompletteras.

### Kvar att förstå

Hur man konfigurerar Contentful och hur webhooks används för att uppdatera cachat innehåll.

### Siktar på VG

Nej.

---

## Vecka 48 – Rendering, prestanda och struktur

**Kursmål:** Fullstack 6, 7

### Vad jag förstått

**Fullstack 6:**

- CSR innebär att sidan renderas i användarens webbläsare.
- SSR innebär att HTML genereras på servern när användaren besöker sidan.
- SSG innebär att HTML genereras i förväg när applikationen byggs.
- Valet av rendering påverkar bland annat laddningstid, sökmotoroptimering och serverbelastning.

**Fullstack 7:**

- Lazy loading gör att kod kan laddas först när den behövs.
- Komprimering minskar mängden data som behöver skickas till användaren.
- Lighthouse kan användas för att mäta en webbapplikations prestanda.
- Separat affärslogik gör koden lättare att testa, återanvända och underhålla.

### Var det syns i mitt arbete

[PR #234](https://github.com/DaniilGurski/utpost/pull/234) – gångtidsberäkningen ligger i `client/src/lib/duration.ts` istället för direkt i Vue-komponenten.

Teamets arbete med rendering och prestanda finns i `docs/decisions/rendering.md` och `docs/performance.md`.

Individuellt bevis för rendering och prestandamätning behöver kompletteras.

### Kvar att förstå

Hur man väljer rätt renderingsmetod för olika typer av webbapplikationer och hur Lighthouse-resultat ska analyseras.

### Siktar på VG

Nej.

---

## Vecka 49 – AI i flödet

**Kursmål:** Fullstack 19

### Vad jag förstått

**Fullstack 19 – Val av API:**

- GraphQL passar när klienten behöver olika kombinationer av data.
- REST kan vara enklare när API:et har tydliga och avgränsade operationer.
- GraphQL Code Generation hjälper oss att hålla klientens typer synkroniserade med API:ets schema.

**Val av databas:**

- PostgreSQL passar för strukturerad data med tydliga relationer.
- MongoDB passar för dokumentbaserad data med varierande struktur.
- Det är viktigt att välja databas utifrån vilken data som ska lagras och hur den ska hämtas.

**Val av säkerhet:**

- Behörighetskontroller ska finnas i backend och inte enbart i frontend.
- Validering av inkommande data minskar risken för ogiltiga värden.
- Automatiserade säkerhetstester hjälper till att upptäcka tidigare säkerhetsproblem.

**AI i utvecklingsflödet:**

- AI kan hjälpa till att generera kod, skriva tester och granska pull requests.
- AI-genererad kod behöver fortfarande kontrolleras av utvecklare.
- Tydliga specifikationer och automatiserade tester gör det lättare att avgöra om den genererade koden fungerar korrekt.
- API-nycklar ska hanteras genom secrets och inte skrivas direkt i källkoden.
- AI-granskning kan komplettera mänsklig granskning men garanterar inte att alla fel upptäcks.

### Var det syns i mitt arbete

- [PR #88](https://github.com/DaniilGurski/utpost/pull/88) – PostgreSQL, MongoDB och Docker Compose.
- [PR #131](https://github.com/DaniilGurski/utpost/pull/131) – GraphQL Code Generation.
- [PR #183](https://github.com/DaniilGurski/utpost/pull/183) – autentisering, behörighet, validering och säkerhetstester.
- [PR #233](https://github.com/DaniilGurski/utpost/pull/233) – arbete med konfiguration av AI-granskning. PR:en stängdes utan merge.
- [PR #234](https://github.com/DaniilGurski/utpost/pull/234) – gångtidsberäkning och tester baserade på specifikationen i `docs/gangtid.md`.

Relevanta beslutsdokument från teamet:

- `docs/decisions/database.md`
- `docs/decisions/api-style.md`
- `docs/decisions/ai-granskning.md`
- `docs/security.md`

### Kvar att förstå

Hur man ger AI tillräckligt med kontext för att få bättre kodgranskning utan att öka kostnaden eller dela känslig information i onödan.

### Siktar på VG

Nej.

---

