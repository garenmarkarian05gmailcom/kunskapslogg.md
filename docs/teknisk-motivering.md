# Teknisk motivering: Kvalitet

## Beslut
Jag anser att jobbet Kvalitet ska få stoppa bygget när lint, formatkontroll, enhetstester eller typkontroll misslyckas, eftersom vi vill upptäcka problem innan koden går vidare i vår pipeline.

## Vad den stoppar och vad den släpper igenom
I min PR #131, där jag implementerade GraphQL Code Generation, upptäckte Prettier formateringsfel i fyra genererade TypeScript-filer. Formatkontrollen avslutades med exit code 1, vilket gjorde att Kvalitet blev röd och att Bygg och Image hoppades över.

Röd körning: https://github.com/DaniilGurski/utpost/actions/runs/40113041318

Kontrollen kan däremot släppa igenom logiska fel som våra tester inte täcker och säkerhetsproblem som inte upptäcks av lint eller typkontroll.

## Alternativet vi valde bort
Ett möjligt alternativ är att köra kvalitetskontrollerna lokalt innan man pushar sin kod, utan att låta formatkontrollen stoppa pipelinen. Jag föredrar automatiska kontroller i CI eftersom alla utvecklares kod då kontrolleras på samma sätt, även om någon glömmer att köra kontrollerna lokalt.

## Priset
Kontrollen innebär extra väntetid och arbete när en körning misslyckas. Den röda körningen i min PR tog totalt 43 sekunder. Fyra filer behövde formateras innan en ny körning kunde göras, trots att problemet inte nödvändigtvis påverkade funktionaliteten.

## Vad som hade fått mig att byta
Om formatkontrollen ofta stoppade fungerande kod på grund av automatiskt genererade filer skulle jag överväga att formatera dessa automatiskt vid kodgenereringen. Jag skulle fortfarande behålla formatkontrollen i CI för att säkerställa att resultatet följer projektets regler.

## Dokumentationen jag läste
Sidan: https://prettier.io/docs/cli#--check

Läst: 2026-12-11

Det som avgjorde: Prettiers dokumentation förklarar att `--check` kontrollerar formateringen utan att skriva om filerna och returnerar exit code 1 när formateringen är felaktig. Det förklarar varför vårt kommando `prettier --check src/` kan stoppa kvalitetsjobbet.

Det den inte svarade på: Dokumentationen avgör inte om genererade GraphQL-filer bör omfattas av formatkontrollen eller hur mycket väntetid vårt team bör acceptera.

## Underskrift
Garen Markarian, 2026-12-11

Jag har skrivit det här själv och kan försvara det muntligt.    