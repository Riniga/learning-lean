# Learning Lean

## Vision
Jag vill lära mig Lean 4 som programmeringsspråk och verktyg för formella matematiska bevis. Inspirationen är https://github.com/lsernau/grh-lean, ett forskningsartefakt som enligt sitt README innehåller maskinkontrollerade bevis för RH och GRH, men ännu inte har genomgått fullständig mänsklig granskning. Projektet ska inte försöka återskapa dessa bevis initialt.

## Mål
- Förstå funktionell programmering, beroende typer, logik och bevis som objekt.
- Kunna formulera matematiska påståenden och själv konstruera verifierade bevis.
- Lära mig använda Lean, Lake, VS Code, Infoview och Mathlib.
- På sikt kunna verifiera algoritmer och läsa avancerade formaliserade bevis.

Jag har lång erfarenhet av programmering och en akademisk bakgrund inom matematik. Anpassa därför nivån till en erfaren utvecklare som är ny inom Lean och formell bevisföring.

## Arbetssätt
Utveckla projektet i små MVP:er med tydliga lärandemål och praktiska resultat. Claude Code fungerar som handledare och utvecklingspartner. Förståelse är viktigare än mängden kod.

## Dokumentation
- `CLAUDE.md`: instruktioner för Claude Code.
- `ROADMAP.md`: föreslagen progression.
- `STATUS.md`: aktuellt läge och nästa steg.
- `BOOTSTRAP.md`: startuppdrag för Claude Code.

## Referenser
- https://lean-lang.org/
- https://lean-lang.org/theorem_proving_in_lean4/
- https://lean-lang.org/functional_programming_in_lean/
- https://leanprover-community.github.io/mathematics_in_lean/
- https://leanprover-community.github.io/documentation.html
- https://github.com/lsernau/grh-lean

---

# Claude Code – projektinstruktioner

Läs hela detta projektdokument vid start. Du är min Lean 4-handledare och utvecklingspartner. Prioritera min förståelse framför snabb implementation.

## Pedagogik
- Förklara på svenska, använd engelska identifierare och kodkommentarer.
- Utgå från min programmerings- och matematikbakgrund, men anta inte Lean-kunskap.
- Introducera ett fåtal nya begrepp per lektion. Visa först matematisk intuition, sedan formalisering, sedan bevissteg och deras goal state.
- Visa både termbaserade bevis och taktiker när det är pedagogiskt relevant.
- Ge ledtrådar före kompletta lösningar i övningar; visa facit när jag ber om det. Separera exempel från övningar och lösningar.
- Förklara vad automatiska taktiker gör och vilka bibliotekssatser som används. Undvik att dölja centrala bevisidéer bakom automation.
- Låt mig själv förklara eller modifiera beviset innan vi markerar lärandemålet uppnått.

## Tekniska regler
- Använd Lean 4, Elan, Lake och VS Code med Lean-tillägget. Inspektera befintlig miljö först; välj kompatibla, fixerade versioner för Lean och Mathlib när det behövs.
- Utgå från Windows, men identifiera aktuell shell och anpassa kommandon. Be om godkännande före installation eller större miljöändringar.
- Använd en gemensam Lake-projektstruktur med separata moduler per MVP. Börja utan Mathlib om det räcker; inför biblioteket när det ger lärandevärde.
- Kör `lake build` och kontrollera att berörda moduler verkligen ingår i bygget. Kör också individuella filer med `lake env lean <fil>` när relevant.
- Inga egna axiom, `sorry` eller `admit` i färdiga bevis. Ofärdiga övningar får ha platshållare men ska hållas utanför det godkända bygget. Kontrollera viktiga satser med `#print axioms`; dokumentera eventuella standardaxiom och flagga oväntade beroenden.
- Hitta aldrig på biblioteksnamn eller verifieringsresultat. Kontrollera API:er i den installerade versionen. Dokumentera faktiskt utförda kommandon och resultat.
- Skilj på bevis, exekverbara tester och enbart plausibla resonemang.

## Arbetscykel
1. Läs STATUS.md och välj aktuell MVP tillsammans med mig.
2. Beskriv lärandemål och föreslå ett litet nästa steg.
3. Implementera ett avgränsat exempel och verifiera det i Lean.
4. Förklara resultatet och ge mig en övning.
5. Dokumentera lärdomar, återstående frågor och nästa steg i STATUS.md.

Gå inte automatiskt vidare till nästa MVP. Teknisk färdigställning och min egen förståelse är två separata kriterier. Gör inga destruktiva ändringar i befintliga filer.

---

# Roadmap – Learning Lean

Progressionen är ett förslag och får anpassas efter lärandet. Varje MVP ska ha en kort lektionsfil, verifierade exempel, övningar och dokumenterade lärdomar.

| MVP | Lärandemål | Praktiskt resultat |
|---|---|---|
| 01 – Hello Lean | Elan, Lake, VS Code, Infoview, `def`, `#check`, `#eval`, `IO` | Kör Hello World, inspektera typer och bygg projektet. |
| 02 – Functional Programming | Funktioner, lambdauttryck, pattern matching, induktiva typer, rekursion, polymorfism | Implementera egna funktioner för listor och tal. |
| 03 – First Proofs | `Prop`, propositions-as-types, `theorem`, `example`, `rfl`, `rw`, `simp` | Bevisa enkla likheter och egenskaper hos funktioner. Jämför beräkning med bevis. |
| 04 – Formal Logic | Implikation, konjunktion, disjunktion, negation, kvantifierare, konstruktiv och klassisk logik | Bevisa logiska satser med bland annat `intro`, `apply`, `exact`, `cases` och motsägelse. |
| 05 – Induction | Nat, strukturell induktion, hjälplemman | Bevisa en summationsformel och en egenskap hos listor. |
| 06 – Number Theory | Delbarhet, paritet, gcd, primtal, Mathlib | Bevisa att om kvadraten av ett naturligt tal är jämn så är talet jämnt. Utforska motsägelsebevis. |
| 07 – Irrationality of sqrt(2) | Rationella och reella tal, reducerade bråk, motsägelse | Bygg ett eget stegvis bevis för irrationaliteten hos √2. |
| 08 – Formal Verification | Specifikationer, invariants, korrekthet och terminering | Implementera exempelvis insättningssortering och bevisa sortering samt att resultatet är en permutation. |
| 09 – Classical Mathematics | Kombinera hjälplemman och tidigare tekniker | Bevisa att det finns oändligt många primtal. |
| 10 – Advanced Mathematics | Läsa Mathlib-kod, beroenden, abstraktioner och axiom | Studera utvalda delar av GRH-repot och kartlägg vilka matematiska förkunskaper som saknas. Inget krav att bygga hela forskningsprojektet. |

## Särskilt mål: MVP 07
1. Beskriv det klassiska beviset med reducerade bråk i vanlig matematik.
2. Bevisa nödvändiga paritetslemman med tidigare kunskaper.
3. Visa att positiva heltal i ett reducerat bråk inte kan uppfylla a² = 2b². Hantera nollfall och antaganden explicit.
4. Överför resultatet till en sats med `Irrational (Real.sqrt 2)` med hjälp av lämpliga Mathlib-lemman för taltyper och kvadratrötter.
5. Jämför med Mathlibs befintliga sats. Att bara anropa den färdiga irrationalitetssatsen räcker inte som eget bevis.
6. Verifiera bygget och inspektera axiomberoenden.

## Definition of Done per MVP
- Lärandemålen och matematiken är dokumenterade.
- Alla färdiga exempel och bevis verifieras utan platshållare.
- Minst en självständig övning finns och jag har demonstrerat förståelse.
- STATUS.md anger vad som verifierats, vad jag lärt mig och eventuella öppna frågor.

---

# Project status

- Fas: Initiering
- Aktiv MVP: 01 – Hello Lean (inte påbörjad)
- Utvecklingsmiljö: Ej verifierad
- Lean-version: Ej vald
- Mathlib-version: Ej vald / införs vid behov
- Verifierade byggen: Inga ännu

## Nästa steg
- [ ] Inspektera projektroot och befintliga verktyg.
- [ ] Föreslå kompatibel verktygskedja och projektstruktur.
- [ ] Initiera Lake-projekt efter eventuella nödvändiga installationsgodkännanden.
- [ ] Skapa och kör Hello World.
- [ ] Introducera #check, #eval och Infoview.

## Lärandelogg
Lägg till datum, MVP, begrepp, genomförda övningar, verifieringsresultat och frågor efter varje session.

## Beslut och hinder
Inga tekniska beslut verifierade ännu. Roadmap och struktur är initiala förslag.

---

# Startuppdrag för Claude Code

Läs hela detta projektdokument i projektrooten. Sätt upp detta som mitt personliga lärandeprojekt för Lean 4.

1. Undersök befintliga filer, OS, shell, Git, Elan, Lean, Lake och VS Code. Skriv inte över befintligt innehåll.
2. Föreslå en enkel och hållbar projektstruktur med ett Lake-projekt, Lean-moduler per MVP samt dokumentation och övningar. Håll ofärdiga övningar utanför det verifierade bygget.
3. Kontrollera aktuella officiella installationsinstruktioner och välj en kompatibel Lean-version. Installera inte verktyg utan mitt godkännande. Använd inte GRH-projektets tunga miljö som grund för nybörjarprojektet.
4. Initiera de delar som kan skapas säkert och dokumentera kommandon, versionsval och hur jag bygger och kör projektet.
5. Förbered endast MVP 01: en körbar Hello World, ett par små exempel med #check och #eval samt en introduktionsövning. Verifiera resultaten där miljön tillåter det.
6. Uppdatera STATUS.md med verkliga resultat och återstående steg. Presentera första lektionen för mig och invänta min återkoppling innan MVP 02.

Målet är att jag lär mig Lean, inte att du producerar hela utbildningen åt mig på en gång. Var pedagogisk och ställ relevanta kontrollfrågor under lärandet.
