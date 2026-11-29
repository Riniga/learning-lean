# Lärandelogg och status

Aktuellt läge, lärandelogg, beslut och hinder. Filen ersätter idédokumentets `STATUS.md`
(se [`vision.md`](vision.md#origin)). Den skrivs på svenska, eftersom den är lärandematerial
(se [`docs/standards/documentation.md`](standards/documentation.md)).

Uppdatera den efter varje session och i samma commit som det arbete den beskriver.

## Aktuellt läge

| | |
|---|---|
| Fas | MVP-001 fas 2 klar och committad (`ff4c069`, 2026-11-29). [PR #1](https://github.com/Riniga/learning-lean/pull/1) är öppen, och CI är grönt men kör bara skanningarna, inte `lake build`. Nästa: fas 3, TODO 3.1 (hur CI installerar Lean) |
| Aktiv MVP | [MVP-001 – Hello Lean](mvp/MVP-001-hello-lean.md), pågår enligt [planen](plans/MVP-001-hello-lean.plan.md) |
| Utvecklingsmiljö | Elan 4.4.0, Lean 4.36.0, Lake 5.0.0 och VS Code-tillägget `leanprover.lean4` är installerade. `lake exe` fungerar på den andra datorn, men är blockerat av AppLocker på den första |
| Lean-version | `leanprover/lean4:v4.36.0`, fixerad i `lean-toolchain` |
| Mathlib-version | Ingen. Införs tidigast i MVP-006 |
| Verifierade byggen | `lake build` grönt med skelettet (2 moduler, ingen kod än), 2026-11-29 |

## Nästa steg

- [x] Granska och godkänn initieringen och planen för MVP-001.
- [x] Skapa feature-grenen `feature/mvp-001-hello-lean`.
- [x] Installera Elan och Lean-tillägget för VS Code efter godkännande (MVP-001, fas 1).
- [x] Testa grinden i scratch-projektet: `sorry`, `#guard`, `#print axioms` (TODO 1.5).
- [x] Uppdatera `setup.md`, `environment.md` och `tools.md` till verifierat läge (TODO 1.6).
- [x] Skapa Lake-projektet och kör det första bygget (fas 2).
- [x] Granska diffen och committa fas 2. PR #1 mot `main` är öppen, och den ska inte slås
      ihop förrän Lean-bygget körs i CI (fas 3).
- [ ] CI för Lean (fas 3).
- [ ] Hello World, `#check`, `#eval` och Infoview (fas 4).

## Lärandelogg

<!-- En post per session, nyast först:

### ÅÅÅÅ-MM-DD – MVP-NNN
- **Begrepp:** …
- **Övningar:** … (själv löst / med ledtråd / facit)
- **Verifiering:** vilka kommandon som kördes och vad de gav
- **Frågor:** …
-->

### 2026-11-29 – MVP-001 (fas 2)

- **Begrepp:** Lektionens del 1: Elan och `lean-toolchain`, Lake-paket, `lean_lib` och
  `lean_exe`, modul = fil, rotmodulen och importer, `defaultTargets` och byggrinden.
  Ett bibliotek är rotmodulen plus allt den importerar. En fil som inte importeras byggs
  inte och kontrolleras alltså inte, hur `defaultTargets` än ser ut.
  `leanOptions = { warningAsError = true }` på ett `lean_lib` gör varningar till fel i
  just det biblioteket. Toolchains ligger i `%USERPROFILE%\.elan`, och byggresultat och
  beroenden ligger i projektets `.lake\`. Det är ingen virtuell miljö i conda-mening, men
  allt finns på två avgränsade platser.
- **Beslut:** Byggrinden är `warningAsError` i `lakefile.toml` och inte flaggan
  `--wfail`. Då är lokalt bygge och CI samma sak.
- **Övningar:** Kontrollfrågorna. Fråga 1 (Elan laddar ner toolchain) och fråga 4 (vad
  `--wfail` bara i CI betyder) rätt. Fråga 2: rätt att bygget inte fälls, men skälet är
  importen och inte `defaultTargets`. Fråga 3: `lake build Exercises` lyckas med en
  varning, eftersom `Exercises` inte har `warningAsError`.
  Gissade rätt i grind-demonstrationen: fel i `lake build`, grönt för `Exercises`
  (som inte importerar `Basic`), grönt efter att raden tagits bort.
- **Verifiering (AC 4):** `elan show` → `leanprover/lean4:v4.36.0 (overridden by …
  lean-toolchain)`. Själv: `lake build` → `Build completed successfully (6 jobs).` och
  `git status` utan `.lake/`. Med `theorem tmp : 1 = 1 := sorry` i `Basic.lean` (Claudes
  körning) blev det ``error: LearningLean/Mvp001/Basic.lean:6:8: declaration uses `sorry` ``
  och `error: build failed`. Efter att raden tagits bort: `Build completed successfully`.
- **Frågor:** Går det att få en virtuell miljö som i conda? (Besvarat ovan. En
  devcontainer eller WSL vore ett eget miljöbeslut.) En körning blev oväntat grön eftersom
  vi båda ändrade `Basic.lean` samtidigt. Lärdom: Lake bygger bara om när filens innehåll
  har ändrats, och ett bygge säger bara något om filen som den ser ut på disk just då.
  Öppen fråga till fas 4: täcks programmet `hello` av grinden, när inställningen sitter
  på biblioteket?

### 2026-11-28 – MVP-001 (fas 1, TODO 1.5)

- **Begrepp:** `sorry` är en platshållare som Lean godtar i stället för vilket bevis eller
  värde som helst. Den ger bara en *varning*, så `lake build` lyckas ändå, och först
  `lake build --wfail` gör varningen till ett fel. `#eval` visar ett värde och `#guard`
  kontrollerar det (falskt ger fel). `#print axioms <namn>` visar vilka axiom en definition
  vilar på (`sorry` syns som `sorryAx`), men fäller aldrig bygget själv. Det gör däremot
  `#guard_msgs`, som jämför meddelandet med en förväntad text.
  `!` är logiskt *inte* på `Bool`.
- **Övningar:** Gissade rätt på alla steg innan körningen: `sorry` ger varning, `--wfail`
  fäller bygget, en `#guard` som inte håller fäller bygget, `#print axioms` på ett namn som
  inte finns ger fel, och `#guard_msgs` fångar meddelandet och ger mismatch när det ändras.
  Skrev `def hello := !sorry` (med `!`), vilket gjorde `hello` till en `Bool` och gav ett
  extra `Type mismatch`.
- **Verifiering:** Körde själv `lake build` och `lake build --wfail` i `D:\scratch\probe`.
  Claude körde om varje fall med `lean <fil>`. Utskrifterna finns i planen (§0, TODO 1.5).
- **Frågor:** Trodde först att `sorry` var en typ. Det är det inte: `sorry` är ett saknat
  *värde* som får den typ som förväntas (`def b : String := sorry` har typen `String`).
  `#eval b` ger `Aborting evaluation since the expression depends on the 'sorry' axiom`.
- **Synpunkt på upplägget:** Det var för tidigt att testa `sorry`, `#guard` och
  `#print axioms` innan `def` och `#eval` var genomgångna ("inslängd på sidan 79").
  Från och med nu kontrollerar Claude verktyg och infrastruktur själv, och övningar ges
  bara på begrepp som en lektion redan har gått igenom.

### 2026-11-28 – MVP-001 (fas 1, TODO 1.4)

- **Begrepp:** Elan laddar ner den Lean-version som `lean-toolchain` anger vid första
  användningen. Ett Lake-paket har `lean_lib` (bibliotek, rotmodul = namnet) och
  `lean_exe` (program, `root` = modulen med `main`). Modulnamn motsvarar filsökvägar
  (`Probe.Basic` → `Probe/Basic.lean`). Importer är transitiva. `s!"…{x}…"` är
  stränginterpolation. Lean härleder typen i `def hello := "world"` till `String`.
  `defaultTargets` styr vad `lake build` bygger, och `lake exe <namn>` väljer vilket program
  som körs.
- **Övningar:** Tolkade den genererade `lakefile.toml` själv. Rätt om `lean_lib`, `root`
  och typen på `hello`. Blandade först ihop paket-, bibliotek- och programnamnen
  (`probe`/`Probe`) och vad `defaultTargets` gör.
- **Verifiering:** I `D:\scratch\probe`: `lake new probe .toml`, `lake build` (lyckades),
  `lake exe probe` → `Hello, world!`. `lake build` i repot ger `no configuration file`,
  vilket är väntat eftersom Lake-projektet skapas i fas 2.
- **Frågor:** Hur kan `defaultTargets` hålla övningar med `sorry` utanför grinden? Svarade
  själv (efter ledtråd): `defaultTargets = ["LearningLean"]`, så `lake build` bygger inte
  `Exercises`.

## Beslut och hinder

- 2026-11-27: Projektet är initierat utifrån en projektmall och anpassat till Lean 4
  ([ADR-001](architecture/decisions/ADR-001-use-lean-4-with-elan-and-lake.md)–[ADR-003](architecture/decisions/ADR-003-adapt-the-development-methodology-to-a-learning-project.md),
  status Proposed). Inga tekniska val är verifierade på maskinen än.
- 2026-11-27: Godkänt att ta bort mallens Python-filer, DAST-workflow, UAT-checklista
  och exempelfiler, vilket är gjort. Repot ska bli publikt under
  <https://github.com/riniga/>. Claude ber om att få det skapat i MVP-001 fas 3.
  Lärandematerialet skrivs på svenska.
- 2026-11-28: Inför publiceringen (MVP-001 TODO 3.4) bestämde jag att inget
  organisationsspecifikt material får finnas i det publika repot. Den externa metodiktexten
  och dess efterlevnadsdokument är borttagna. Projektets egna beslut, undantag och kända
  luckor finns nu i [`development/quality-controls.md`](development/quality-controls.md),
  och gap-id:na har fått neutrala namn (t.ex. `GAP-CI`). Git-historiken startas om, så att
  det borttagna materialet inte finns i någon commit. Python-jobben i `ci.yml` togs bort
  redan nu, och kvar finns bara instruktionsfil- och hemlighetsskanningen. Lean-bygget
  läggs till i fas 3.
- 2026-11-28: Det publika repot är skapat: <https://github.com/riniga/learning-lean>. `main`
  är pushad med en enda ren commit. Arbetet med MVP-001 fortsätter på
  `feature/mvp-001-hello-lean`, även från en annan dator. Där behöver Elan och Lean
  4.36.0 installeras, och det är värt att pröva om `lake exe` fungerar (AppLocker-hindret).
- 2026-11-28: På den andra datorn fungerar `lake exe` (`Hello, world!`), så AppLocker-hindret
  gäller bara den första datorn. AC 5 verifieras på den andra datorn.
