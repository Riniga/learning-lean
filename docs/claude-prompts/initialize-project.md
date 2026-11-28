# Initiera projektet

Prompt för att låta Claude Code (eller ett annat AI-verktyg) gå från en projektidé till ett
uppstartat projekt: ifyllda styrdokument, en första roadmap, MVP-001 och en plan för den.
Ingen applikationskod skrivs i det här steget.

## Innan du kör prompten

1. Kopiera hela projektmallen till roten av det nya repot, inklusive dotfiles.
2. Lägg projektunderlaget i katalogen **`docs/initial-idea/`**. Den får innehålla en
   eller flera filer och vara ofullständig och rörig: anteckningar, ett mejl, en skiss i
   punktform. Innehåller underlaget något konfidentiellt, rensa bort det först. Katalogens
   innehåll blir AI-verktygets kontext.
3. Öppna repot i Claude Code och klistra in prompten nedan.

Räkna med en dialog, inte en enda körning. Claude stannar två gånger: efter analysen
(för att ställa frågor) och efter förslaget (för att få ditt godkännande). Först därefter
skrivs något till disk.

---

## Prompt

   # Initiera projekt – Learning Lean

   Vi ska initiera ett nytt projekt utifrån projektmallen. Projektunderlaget finns i `docs/LEARNING-LEAN.md` och beskriver projektets vision, ambition, lärandemål och föreslagna roadmap.

   Genomför hela initieringen självständigt. Du behöver inte invänta godkännande mellan stegen. Ställ frågor till mig om något väsentligt är oklart, om motstridiga krav identifieras eller om större förändringar av mallens metodik behöver göras.

   Svara mig på svenska. Projektdokumenten skrivs på det språk som anges i `docs/standards/documentation.md`.

   ## 1. Läs in och förstå

   Läs följande underlag:

   - `docs/LEARNING-LEAN.md` – styrande underlag för projektets innehåll.
   - `AGENTS.md` och `CLAUDE.md`
   - `docs/development/methodology.md`
   - Befintliga dokument och mallar för vision, roadmap, arkitektur, MVP, implementationsplaner och ADR.
   - Relevanta dokument under `docs/standards/` och `docs/development/`.

   Inventera projektstrukturen och identifiera platshållare, teknikberoenden och konfigurationer som behöver anpassas.

   ## 2. Anpassa projektmallen till Lean 4

   Projektmallen är delvis anpassad för Python-utveckling. Detta projekt ska istället använda **Lean 4** för funktionell programmering, formell matematik, teorembevisning och formell verifiering.

   Anpassa projektet utifrån Lean-ekosystemets etablerade arbetssätt. Beakta särskilt:

   - Lean 4 och Elan för versions- och verktygshantering.
   - Lake för projekthantering, byggprocess och beroenden.
   - Mathlib som matematiskt bibliotek när det blir relevant.
   - VS Code med Lean-tillägget som utvecklingsmiljö.
   - Kompilering, exekvering och verifiering av matematiska bevis.
   - GitHub och CI med relevanta kvalitetsgrindar för Lean-projekt.
   - Reproducerbara byggen och versionshanterade beroenden.

   Identifiera Python-specifika filer, konfigurationer, instruktioner och kvalitetsgrindar. Ersätt, anpassa eller föreslå borttagning av dessa där det är motiverat.

   Behåll mallens övergripande utvecklingsmetodik, governance och kvalitetsprinciper, men undvik onödig komplexitet som inte tillför värde för detta projekt.

   ## 3. Etablera projektets vision och roadmap

   Utgå från `docs/LEARNING-LEAN.md` och etablera projektet enligt metodiken:

   **Vision → Roadmap → MVP → Plan → Implementation**

   Projektet är i första hand ett lärandeprojekt. Min kunskapsutveckling är den huvudsakliga leveransen, medan kod och matematiska bevis är konkreta resultat av lärandet.

   Behåll den successivt ökande komplexiteten som beskrivs i projektunderlaget, från Hello World och grundläggande funktionell programmering till avancerade matematiska bevis.

   Organisera roadmapen i lämpliga övergripande områden och koppla de föreslagna MVP:erna till dessa.

   Anpassa MVP-konceptet till lärandemål och verifierbara kunskaper snarare än enbart traditionellt användarvärde.

   ## 4. Etablera det pedagogiska arbetssättet

   Du ska agera som min personliga lärare, mentor och utvecklingspartner inom Lean 4 och formell matematik.

   Anpassa projektinstruktionerna så att:

   - Vi arbetar stegvis med stigande komplexitet.
   - Nya koncept introduceras och förklaras innan de används.
   - Matematiska resonemang förklaras både intuitivt och formellt.
   - Jag får möjlighet att själv lösa problem innan du presenterar kompletta lösningar.
   - Varje MVP innehåller teori, praktiska exempel, övningar och verifierbara lärandemål.
   - Färdiga bevis verifieras av Lean och får inte innehålla `sorry`, `admit` eller egna obevisade axiom.
   - Befintliga bevis från Mathlib inte används som genvägar när syftet är att lära sig konstruera beviset.
   - Vi inte går vidare till nästa lärandemål eller MVP förrän jag känner att jag behärskar den aktuella nivån.

   Utgå från att jag har gedigen erfarenhet av programmering och matematik, men är nybörjare inom Lean och interaktiv teorembevisning.

   ## 5. Skapa och uppdatera projektdokumentationen

   Skapa eller uppdatera relevanta dokument enligt projektmallens mallar och struktur:

   - `README.md`
   - `AGENTS.md`
   - `CLAUDE.md`
   - `SECURITY.md`
   - `docs/vision.md`
   - `docs/roadmap.md`
   - `docs/architecture/overview.md`
   - `docs/architecture/current-state.md`
   - Relevanta ADR:er.
   - Relevanta dokument under `docs/development/` och `docs/standards/`.
   - MVP-beskrivning för MVP-001.
   - Implementationsplan för MVP-001.

   Dokumentera nödvändiga arkitekturbeslut, inklusive valet av Lean 4, projektstruktur och anpassningen av utvecklingsmetodiken.

   MVP-001 ska etablera projektets tekniska grund och samtidigt introducera Lean genom en minimal körbar implementation, exempelvis Hello World, samt grundläggande verifiering.

   Implementationsplanen ska innehålla tydliga aktiviteter, lärandemål, acceptanskriterier och föreslagna commit-meddelanden per fas.

   Beskriv planerad arkitektur som planerad, inte som redan implementerad.

   Bevara `docs/LEARNING-LEAN.md` oförändrad som projektets ursprungliga idéunderlag.

   ## 6. Slutför initieringen

   Innan du avslutar:

   - Kontrollera att dokumentationen är sammanhängande och konsekvent.
   - Identifiera och hantera kvarvarande platshållare.
   - Säkerställ att Python-specifika instruktioner inte felaktigt styr Lean-utvecklingen.
   - Kontrollera att projektets utvecklingsmetodik och pedagogiska arbetssätt fungerar tillsammans.
   - Dokumentera kvarvarande öppna frågor.
   - Föreslå borttagning av överflödiga mallar, exempel och teknikberoende filer. Radera dem inte utan mitt godkännande.

   Sammanfatta därefter:

   1. Vad som har etablerats.
   2. Vilka filer som skapats och förändrats.
   3. Hur projektmallen har anpassats till Lean 4.
   4. Vilka beslut och antaganden som gjorts.
   5. Eventuella kvarvarande frågor och rekommendationer.
   6. Ett lämpligt commit-meddelande.
   7. Hur vi påbörjar MVP-001.

   ## Avgränsningar

   - Genomför hela initieringen självständigt utan obligatoriska granskningsstopp.
   - Fatta rimliga och reversibla beslut självständigt och dokumentera dem.
   - Fråga mig vid väsentliga oklarheter eller större metodikförändringar.
   - Skriv ingen applikationskod eller matematisk implementation ännu. Detta sker inom respektive MVP.
   - Gör inga commits.
   - Påbörja inte implementationen av MVP-001 automatiskt.

   När initieringen är klar ska projektet vara dokumenterat, strukturerat och redo för vårt gemensamma lärande inom Lean 4.


---

## Efter initieringen

- **Genomför MVP-001** fas för fas enligt planen. Planen är redan skriven, så
  `create-plan-prompt.md` behövs först för MVP-002.
- **Avsluta en MVP** med `complete-mvp.md` innan pull request.
- **Nästa MVP:** detaljera MVP-002 utifrån roadmapen med `docs/mvp/TEMPLATE.md`,
  och skapa sedan planen med `create-plan-prompt.md`.
