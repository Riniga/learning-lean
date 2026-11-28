# Lärandelogg och status

Aktuellt läge, lärandelogg, beslut och hinder. Filen ersätter idédokumentets `STATUS.md`
(se [`vision.md`](vision.md#origin)). Den skrivs på svenska, eftersom den är lärandematerial
(se [`docs/standards/documentation.md`](standards/documentation.md)).

Uppdatera den efter varje session och i samma commit som det arbete den beskriver.

## Aktuellt läge

| | |
|---|---|
| Fas | Initiering klar (2026-11-27) |
| Aktiv MVP | [MVP-001 – Hello Lean](mvp/MVP-001-hello-lean.md), inte påbörjad. [Planen](plans/MVP-001-hello-lean.plan.md) väntar på granskning |
| Utvecklingsmiljö | Inte verifierad. Git 2.56.1 och VS Code finns. Elan, Lean, Lake och VS Code-tillägget för Lean 4 saknas (kontrollerat 2026-11-27) |
| Lean-version | Inte vald. Väljs och fixeras i `lean-toolchain` i MVP-001 |
| Mathlib-version | Ingen. Införs tidigast i MVP-006 |
| Verifierade byggen | Inga än |

## Nästa steg

- [ ] Granska och godkänn initieringen och planen för MVP-001.
- [ ] Skapa feature-grenen `feature/mvp-001-hello-lean`.
- [ ] Installera Elan och Lean-tillägget för VS Code efter godkännande (MVP-001, fas 1).
- [ ] Skapa Lake-projektet och kör det första bygget.
- [ ] Hello World, `#check`, `#eval` och Infoview.

## Lärandelogg

<!-- En post per session, nyast först:

### ÅÅÅÅ-MM-DD – MVP-NNN
- **Begrepp:** …
- **Övningar:** … (själv löst / med ledtråd / facit)
- **Verifiering:** vilka kommandon som kördes och vad de gav
- **Frågor:** …
-->

*Inga sessioner än.*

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
