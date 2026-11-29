# Lektion MVP-001 – Hello Lean

Lektionen hör till [MVP-001](../mvp/MVP-001-hello-lean.md). Den skrivs i delar, en per fas
i [planen](../plans/MVP-001-hello-lean.plan.md):

1. **Del 1 – Verktygen och projektet** (fas 2): Elan, `lean-toolchain`, Lake,
   `lakefile.toml` och byggrinden.
2. Del 2 – `def`, `#check`, `#eval`, Infoview och Hello World (fas 4). *Inte skriven än.*
3. Del 3 – Kontroller som måste hålla: `example … := rfl`, `#guard` och `#print axioms`
   (fas 5). *Inte skriven än.*

---

## Del 1 – Verktygen och projektet

Den här delen handlar om infrastrukturen. Du har redan provat det mesta i
scratch-projektet `D:\scratch\probe`. Här sätter vi ord på det och bestämmer hur repots
eget projekt ska se ut. Ingen Lean-kod skrivs i den här delen, utöver tomma moduler.

### 1. Elan och `lean-toolchain` – vilken Lean?

**Begrepp: toolchain.** En toolchain är en bestämd Lean-release. Den består av
kompilatorn `lean`, byggverktyget `lake` och standardbiblioteket, i versioner som hör ihop.

**Begrepp: Elan.** Elan är en *versionshanterare* för toolchains, på samma sätt som
`rustup` eller `pyenv`. Kommandona `lean` och `lake` som ligger i din `PATH` är egentligen
Elan. Elan tittar i katalogen du står i, väljer rätt toolchain och kör den.

**Begrepp: `lean-toolchain`.** En fil med en enda rad i projektets rot, till exempel:

```text
leanprover/lean4:v4.36.0
```

Den raden bestämmer vilken toolchain Elan använder för projektet. Om den inte finns
installerad laddar Elan ner den första gången. Det var de 587 MiB du såg i fas 1.

*Varför fixera versionen?* Lean ändras ungefär en gång i månaden, och en ändring kan göra
att ett bevis som fungerade inte längre går igenom. Med en fixerad version ger samma
commit samma resultat, både på dina två datorer och i CI. Uppgraderingar gör vi
medvetet, i en egen pull request ([`dependencies.md`](../standards/dependencies.md)).

`elan show` i en katalog visar vilken toolchain som gäller där, och varför.

### 2. Lake och `lakefile.toml` – vad ska byggas?

**Begrepp: Lake-paket.** Ett paket är en katalog med en `lakefile.toml` (eller
`lakefile.lean`). Lake läser filen och vet sedan vad som finns i paketet och hur det byggs.

Ett paket innehåller **mål** (*targets*) av två slag:

| Mål | Nyckel i `lakefile.toml` | Vad det är |
|-----|--------------------------|------------|
| Bibliotek | `[[lean_lib]]` | En samling moduler som kontrolleras och kompileras. Rotmodulen heter som biblioteket. |
| Program | `[[lean_exe]]` | Ett körbart program. `root` anger modulen som innehåller `main`. |

**Begrepp: modul.** Varje `.lean`-fil är en modul, och modulnamnet följer sökvägen:
`LearningLean/Mvp001/Basic.lean` är modulen `LearningLean.Mvp001.Basic`. Ett bibliotek
byggs med utgångspunkt från rotmodulen, alltså filen `LearningLean.lean`. Lake bygger
rotmodulen och allt den importerar, direkt eller indirekt. **En fil som inte importeras
från rotmodulen byggs alltså inte**, och kontrolleras därför inte heller.

**Begrepp: `defaultTargets`.** Den här listan anger vad `lake build` bygger om du inte
nämner något mål. Med `lake build Exercises` bygger du ett mål som inte står i listan.

### 3. Repots projekt

Enligt [ADR-002](../architecture/decisions/ADR-002-single-lake-package-with-one-module-tree-per-mvp.md)
har repot *ett* paket med två bibliotek:

```text
learning-lean/
├── lean-toolchain
├── lakefile.toml
├── LearningLean.lean          ← rotmodul för det verifierade biblioteket
├── LearningLean/
│   └── Mvp001/
│       └── Basic.lean
├── Exercises.lean             ← rotmodul för övningarna
└── Exercises/
    └── Mvp001/ …              (kommer i fas 5)
```

- `LearningLean` är det **verifierade** biblioteket. Där finns bara kod som är klar. Det
  står i `defaultTargets`.
- `Exercises` innehåller övningar, och de får innehålla `sorry` medan du arbetar. Det står
  **inte** i `defaultTargets`, så det byggs bara när du ber om det. En enskild övningsfil
  kontrollerar du med `lake env lean Exercises/Mvp001/<Fil>.lean`.

Programmet `hello` (`[[lean_exe]]`) läggs till först i fas 4, när det finns något att köra.

### 4. Byggrinden

**Begrepp: byggrind** (*gate*). En byggrind är ett kommando som måste lyckas innan något
får committas. Hos oss är det `lake build` ([`testing.md`](../standards/testing.md)).

I fas 1 såg du problemet: `sorry` ger bara en *varning*, och en vanlig `lake build`
lyckas ändå. Ett "verifierat" bibliotek som innehåller `sorry` är inte verifierat.
Varningen måste därför bli ett fel. Det finns två sätt att göra det:

1. **Flaggan `--wfail`:** `lake build --wfail` gör alla varningar till fel. Det fungerar,
   men gäller bara om man kommer ihåg flaggan, både lokalt och i CI.
2. **En Lean-inställning i `lakefile.toml`:** Lean har inställningen `warningAsError`. Den
   kan sättas för ett enskilt bibliotek:

   ```toml
   [[lean_lib]]
   name = "LearningLean"
   leanOptions = { warningAsError = true }
   ```

   Då är varningar fel i just det biblioteket, oavsett hur bygget startas.

Claude har kontrollerat alternativ 2 i ett eget testprojekt med Lean 4.36.0. En `sorry` i
biblioteket med inställningen gav ``error: … declaration uses `sorry` `` och
`build failed`. En `sorry` i ett bibliotek utan inställningen gav fortfarande bara en
varning, och det bygget lyckades.

**Förslag:** Alternativ 2. Då är grinden en del av projektet och inte en flagga man kan
glömma, och `Exercises` påverkas inte. Det här är ett beslut du fattar. Planen nämnde
båda alternativen, och vi skriver ner valet i `testing.md` (TODO 2.7).

### Kontrollfrågor

Svara gärna med egna ord innan vi går vidare till TODO 2.2.

1. Du klonar repot på en tredje dator där Elan finns men inte Lean 4.36.0, och kör
   `lake build`. Vad händer, och vilken fil styr det?
2. Du skapar `LearningLean/Mvp001/Extra.lean` med en `sorry` i, men importerar den inte
   någonstans. Fäller `lake build` bygget? Varför eller varför inte?
3. Med alternativ 2: vad händer om du lägger en `sorry` i en övningsfil och kör
   `lake build`? Och med `lake build Exercises`?
4. Varför räcker det inte att CI kör `lake build --wfail`, om vi lokalt bara kör
   `lake build`?
