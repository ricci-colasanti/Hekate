# Hekate — Handoff Document

**Version:** 0.9.2
**Repo:** `github.com/ricci-colasanti/Hekate`
**Working directory:** `hekate-src/`
**Purpose of this document:** Complete handoff to a new thread. The new thread will (a) understand the current state of the engine, (b) know what work has been completed, (c) know what remains, and (d) have all the context needed to continue without re-asking questions that have already been answered.

**Important framing:** This document supersedes the earlier handoff document (which was written for 0.9.1). Several claims in that earlier document are now known to be wrong or out of date — specifically around the `hekate_stats` prefix, the streaming seed formula, `current_year()`, and the persistence of streaming intermediates. Do not rely on the 0.9.1 document.

**This thread produced (in order):**

1. A full rewrite of `README.md` for 0.9.2.
2. A full rewrite of `LLM_PROMPT_TEMPLATE.md` for 0.9.2.
3. A new `tutorials/tutorial7_draws.md` (promoted from `DrawTutorial.md`).
4. Corrected `.md` files for `tutorial1_aging.md`, `tutorial2_yaml_mortality.md`, `tutorial3_fertility.md`.
5. A full HTML documentation set: `readme.html` and `tutorials/tutorial1_aging.html` through `tutorials/tutorial7_draws.html` (light theme, self-contained, no JavaScript).
6. A comprehensive Programmer Handoff document (code walkthrough, RNG design, invariant list, file map).
7. A toy single-file teaching version of Hekate (multi-model, multi-iteration, toy RNG). Not intended for the real codebase; a pedagogical artefact only.
8. A conference proposal document (not part of the codebase).

**What remains:** three corrected tutorial `.md` files (`tutorial_4_regression.md`, `tutorial_5_streaming.md`, `tutorial_6_stats.md`) have not yet been delivered. See §14 for the exact corrections each needs.

---

## 1. What Hekate is

Hekate is a **Lua-scripted microsimulation engine** written in Go. It:

1. Reads a population from a CSV file (one row per person).
2. Runs the population through an ordered pipeline of Lua models, once per iteration ("year").
3. Writes the resulting population back to CSV.

Core design goals, in order:

1. **Reproducibility.** Same config + same seed → byte-identical output, *within a given execution mode*. Every random draw goes through a self-contained LCG (`HekateRNG`), not Go's `math/rand`. The RNG is reseeded before every model execution with a deterministic seed derived from `(base_seed, iteration, model_index)` in bulk mode, or `(base_seed, year, area_count, model_index)` in streaming mode.
2. **Schema-agnostic.** The engine knows nothing about specific column names, types, or meanings. Column names and types come from the CSV header. Lua scripts reference columns via `person.<column_name>`. The engine never hard-codes a column.
3. **Validation before simulation.** Three stages of pre-flight checks (Lua syntax, datafile existence, column references) run before the first iteration, so a typo in year 47 of a 50-year simulation fails in seconds, not hours.
4. **Errors that explain themselves.** When validation fails, the message names the problem and shows the alternatives (available columns, available files, closest match by Levenshtein).

---

## 2. Version and state

- **Current version:** 0.9.2 (`const Version = "0.9.2"` in `main.go`)
- **Major changes in 0.9.2 vs 0.9.1:**
  - **`hekate_stats` table removed.** All statistical functions are now **bare globals**. Any 0.9.1 config using `hekate_stats.linear_predict(...)` etc. will fail with `attempt to index a nil value (global 'hekate_stats')`.
  - **Six new distribution draw functions added:** `normal_draw`, `standard_normal_draw`, `uniform_draw`, `exponential_draw`, `bernoulli_draw`, `lognormal_draw`. Total statistical functions: 14 (5 predict + 3 action draws + 6 distribution draws).
  - **`output_every_iteration`** config key added (bulk mode only — writes `output_N.csv` per iteration).

---

## 3. Quick start

```bash
cd hekate-src
./build.sh                              # builds to dist/ for 5 platforms
./dist/hekate-linux-amd64 --version     # → hekate 0.9.2
./dist/hekate-linux-amd64 --help
./dist/hekate-linux-amd64 config_test.yaml
```

**Build script** (`build.sh`) builds for: linux/amd64, linux/arm64, darwin/amd64, darwin/arm64, windows/amd64. Output goes to `hekate-src/dist/`. Version is embedded via `const Version` in `main.go`.

---

## 4. Repository layout

```
hekate-src/
├── main.go                     Entry point, flags, validation orchestration
├── config.go                   Config structures, YAML loading, structural validation
├── paths.go                    Path resolution + sandboxing (ResolveDataPath)
├── helpers.go                  Small utilities (column filtering, sorting)
│
├── lua_vm.go                   Lua VM setup, dedicated RNG, datafile cache
├── hekate_rng.go               Self-contained Lehmer LCG + Lua binding
├── hekate_stats.go             14 statistical functions exposed as bare globals
├── hekate_lookup.go            Nested keyed index builder (hekate_lookup.index)
├── lua_conversion.go           Lua ↔ Go value conversion
│
├── population_io.go            CSV loading and saving
├── simulation_bulk.go          Bulk mode (whole population in memory)
├── simulation_streaming.go     Streaming mode (area-by-area)
│
├── lua_validate.go             Stage 1: Lua syntax validation
├── datafile_validate.go        Stage 2: datafile existence validation
├── runtime_validate.go         Stage 3: column name validation against CSV
│
├── build.sh                    Cross-platform build script
├── config_test.yaml            Smoke test config
├── data/
│   ├── population.csv          Smoke test population
│   └── rules_increment_income.csv  Smoke test lookup table
├── dist/                       Build output (all platforms)
├── tutorials/                  Tutorial files (.md and .html)
├── img/                        Logo images (Hekate.png, hekate_dev.jpeg, HekateIco.png)
├── README.md                   User-facing docs (0.9.2)
├── LLM_PROMPT_TEMPLATE.md      Paste-into-LLM template (0.9.2)
├── readme.html                 Bundled HTML README (light theme)
└── index.html                  Landing page (dark theme, existing)
```

**Files that do not change across 0.9.1 → 0.9.2:** `helpers.go`, `lua_conversion.go`, `paths.go`, `datafile_validate.go`, `runtime_validate.go`, `population_io.go`, `main.go` (except version bump), `simulation_streaming.go`.

---

## 5. Config structure (`config.go`)

### Top-level YAML

```yaml
simulation:
  iterations: 5
  population_file: "data/population.csv"
  output_file: "output.csv"
  random_seed: 42
  verbose: true
  id_column: id
  area_column: region
  streaming_mode: false
  data_dir: "data"
  output_every_iteration: true
  strict_mode: false
  skip_validation: false
  validation_log_file: "hekate_validation.log"

models:
  - name: "model_name"
    type: "lua_model"
    priority: 1
    enabled: true
    description: "..."
    datafile: "lookup.csv"          # optional, resolved against data_dir
    parameters:
      script: |
        function transition(population, params)
          ...
        end
      # any other free-form parameters, exposed as params.<key>
```

### Go structs

```go
type ModelConfig struct {
    Name        string
    Type        string                 // currently only "lua_model"
    Priority    int                    // lower runs first
    Enabled     bool                   // toggle without removing
    Description string
    DataFile    string                 `yaml:"datafile"`   // sibling of parameters
    Parameters  map[string]interface{} `yaml:"parameters"` // includes "script"
}

type SimulationParameters struct {
    Iterations           int
    PopulationFile       string
    OutputFile           string
    RandomSeed           int64
    Verbose              bool
    IDColumn             string
    AreaColumn           string
    StreamingMode        bool
    StrictMode           bool
    SkipValidation       bool
    ValidationLogFile    string
    DataDir              string
    OutputEveryIteration bool
}

type ColumnInfo struct {
    Name string
    Type string   // "int", "float", "string", "bool"
}

type Population []map[string]interface{}
```

### Path conventions — **critical, source of past bugs**

| Config key | Resolved against |
|---|---|
| `simulation.population_file` | **Process CWD** — include `data/` in the path if the file is in `data/` |
| `model.datafile` | **`simulation.data_dir`** — do **not** include `data/` in the path |

This asymmetry is intentional for 0.9.x (population_file predates data_dir; changing it would break existing configs). If `data_dir: "data"` and `datafile: "data/foo.csv"`, Hekate looks for `data/data/foo.csv` and fails. The datafile validator prints the resolved absolute path on failure specifically so this class of bug is diagnosed in seconds.

### Defaults applied in `LoadConfig`

- `RandomSeed == 0` → `time.Now().UnixNano()` (breaks reproducibility)
- `ValidationLogFile == ""` → `"hekate_validation.log"`

---

## 6. Execution flow

### `main.go`

1. Parse flags: `--version`/`-v`, `--help`/`-h`. Otherwise first arg is the config path.
2. `LoadConfig` → `Validate` (structural) → `LogSummary`.
3. `FilterEnabledModels` + `SortModelsByPriority` → `enabledModels`.
4. **Stage 1:** `ValidateAllScripts(validationConfig, strictMode, verbose)` — Lua syntax, `transition` presence, common-mistake warnings.
5. **Stage 2:** `ValidateDataFiles(config, enabledModels, verbose)` — every `datafile:` exists and is a regular file.
6. **Stage 3:** `ValidateAllColumnsAgainstCSV(config, enabledModels, verbose)` — every `person.<col>` reference exists in the CSV header.
7. `NewLuaVM(randomSeed)`.
8. Dispatch: `RunBulkSimulation` or `RunStreamingSimulation`.

If any stage fails, the run aborts with a written log file.

### `RunBulkSimulation` (`simulation_bulk.go`)

1. `LoadPopulationDynamic(populationFile, idColumn)` → `Population`, `[]ColumnInfo`.
2. For each iteration `i`:
   - For each model `m` at index `j`:
     - `modelSeed = RandomSeed + i*1000 + j`
     - `ExecuteLuaModel(vm, model, population, verbose, modelSeed, dataDir)`
   - If `output_every_iteration: true`, write `output_<i+1>.csv`.
3. Write final `output_file`.

### `ExecuteLuaModel` (`simulation_bulk.go`)

The reproducibility hinge. Order of operations:

1. Extract `script` from `model.Parameters["script"]`.
2. Copy `model.Parameters` into a new `params` map.
3. If `model.DataFile != ""`:
   - `absPath := ResolveDataPath(dataDir, model.DataFile)`
   - `rows := vm.LoadDataFile(absPath)` (cached per VM)
   - `params["datafile"] = []map[string]interface{}(rows)` (whole rows, not a summary)
4. **`vm.Seed(seed)` — do not remove or reorder this call.**
5. `vm.ExecuteLuaScript(script, popSlice, params)` → converted back to `Population`.

**Known wart:** `params.script` is available to the script (because the whole `Parameters` map is copied). Harmless but could be cleaned up.

### `RunStreamingSimulation` (`simulation_streaming.go`)

Processes area-by-area:

1. `DetectColumns(populationFile)` once — column types frozen for all iterations.
2. For each iteration `i`:
   - Input file: `populationFile` (i=0) or `year_<i>.csv` (i>0).
   - Output file: `year_<i+1>.csv`.
   - `ProcessYearStreamingFixed(...)` — reads records, groups by area column, calls `processAreaFixed` per area.
   - **Requires the CSV sorted by `area_column`.** Hekate validates this at runtime and aborts with `CSV is not sorted by area column 'X'` if violated.
3. Copy last `year_<N>.csv` to `output_file`.
4. **Delete intermediate `year_*.csv` files.**

**Seed formula in streaming mode:**
```
area_seed  = baseSeed + year*100000 + areaCount
model_seed = area_seed + modelIndex
```
(Note: `areaCount` is the 0-based *position* of the area in the sorted CSV, not the area ID. This differs from the formula in the original handoff doc.)

**Limitations:**
- `output_every_iteration` is **ignored** in streaming mode.
- Different seed formula means **bulk and streaming produce different results for the same config**.
- Reordering the input CSV changes the results (because `areaCount` is positional).

---

## 7. The Lua VM (`lua_vm.go`)

### Why `math/rand` isn't used

- Go 1.20+ made `math/rand.Seed()` a no-op. The global generator is auto-seeded from wall-clock time.
- gopher-lua's `math.randomseed()` is also a no-op.
- Therefore: a **self-contained LCG** is used, one per VM, and it overrides `math.random` / `math.randomseed`.

### `HekateRNG` (`hekate_rng.go`)

Lehmer / Park-Miller LCG:

```
state = (state * 16807) % 2147483647
value = state / 2147483647
```

- Modulus `2^31 - 1`, multiplier `16807`.
- Seed normalized into `[1, 2147483646]`; 0 mapped to 1; negative seeds folded positive.
- `Float64()` returns `(0, 1)`.
- `Intn(n)` uses rejection sampling.
- Period ~2.1 billion. Low-quality by modern standards; deliberate trade-off for cross-version reproducibility.

### Lua bindings

`RegisterHekateRNG` installs:

| Lua name | Behaviour |
|---|---|
| `hekate_rng.random()` | float in (0, 1) |
| `hekate_rng.random(n)` | int in [1, n] |
| `hekate_rng.random(m, n)` | int in [m, n] |
| `hekate_rng.randomseed(n)` | reseed |
| `hekate_rng.seed()` | current seed (debugging) |
| `math.random(...)` | same as `hekate_rng.random(...)` (overridden) |
| `math.randomseed(n)` | same as `hekate_rng.randomseed(n)` (overridden) |

### `LuaVM` struct

```go
type LuaVM struct {
    L    *lua.LState
    rng  *HekateRNG
    seed int64
    data map[string]Population   // absolute path → parsed rows
}
```

### Globals registered in `NewLuaVM`

| Global | Purpose |
|---|---|
| `log(msg)` | writes `[Lua] <msg>` to the engine log |
| `table_contains(table, value)` | linear membership check |
| `hekate_rng.*` | see above |
| `hekate_lookup.index` | see §8 |
| **14 bare statistical functions** | see §9 |
| `transition`, `population`, `params` | set by `ExecuteLuaScript` per model |

**Removed during 0.9.1 → 0.9.2:** `current_year()` (nondeterministic). Any script relying on it will error.

---

## 8. Lookup indexes (`hekate_lookup.go`)

### API

```lua
hekate_lookup.index(rows, "col1", "col2", ..., "colN") -> nested table
```

- `rows` is an array-of-tables (the shape of `params.datafile`).
- Each column name adds one level of nesting, outer-to-inner.
- The **leaf is the whole row** — a reference to the same table the engine built.
- Returns `nil` for missing keys.

### Example

```lua
local by_key = hekate_lookup.index(params.datafile, "sex", "alive")
local rule = by_key[person.sex] and by_key[person.sex][person.alive]
-- rule.value, rule.sd, rule.<any column in the CSV>
```

### Key coercion

Keys are coerced to strings on **both build and read** via an `__index` metatable. `by_key["M"]["true"]`, `by_key["M"][true]`, and `by_key["M"][1]`-vs-`"1"` all match the same slot. Eliminates cross-file type mismatches.

### Duplicate keys

Two rows with the same key raise a Lua error naming the key and column set:

```
hekate_lookup.index: duplicate key [M][true] on column "alive"
```

This is deliberate. The hand-rolled loop's last-wins behaviour hides config bugs.

### Missing key column

If a row lacks a column named in the arguments:

```
hekate_lookup.index: row is missing key column "gender" (available columns: sex, value, sd, alive)
```

---

## 9. Statistical functions (`hekate_stats.go`)

**All exposed as bare globals.** No `hekate_stats.` prefix. All draw functions use `h.vm.rng` for reproducibility.

### Prediction functions (deterministic)

| Function | Returns |
|---|---|
| `linear_predict(intercept, coef1, var1, ...)` | Float |
| `linear_predict_default(intercept, global_default, coef1, var1, default1, ...)` | Float |
| `logistic_predict(intercept, coef1, var1, ...)` | Float (0-1) |
| `poisson_predict(intercept, coef1, var1, ...)` | Float (≥0) |
| `softmax_predict(scoreTable1, scoreTable2, ...)` | Table |

### Action draws (regression + sample)

| Function | Returns |
|---|---|
| `logistic_draw(intercept, coef1, var1, ...)` | Boolean |
| `categorical_draw(p1, p2, ..., pN)` | Integer (1..N) |
| `poisson_draw(intercept, coef1, var1, ...)` | Integer (≥0) |

### Distribution draws (sample from a named distribution)

| Function | Returns | Invalid input (Lua error) |
|---|---|---|
| `normal_draw(mean, sd)` | Float | `sd < 0` |
| `standard_normal_draw()` | Float | — |
| `uniform_draw(min, max)` | Float in [min, max) | `max <= min` |
| `exponential_draw(rate)` | Float (≥0), mean 1/rate | `rate <= 0` |
| `bernoulli_draw(p)` | Boolean | `p < 0` or `p > 1` |
| `lognormal_draw(mu, sigma)` | Float (>0) | `sigma < 0` |

### Internal helper

`normalDraw()` — Box-Muller transform, used by `NormalDraw`, `StandardNormalDraw`, `LognormalDraw`, `PoissonDraw`. Not exposed directly (which is fine — `standard_normal_draw()` covers the use case).

---

## 10. CSV loading and saving (`population_io.go`)

### Loaders

| Function | Purpose |
|---|---|
| `LoadPopulationDynamic(path, idColumn)` | Bulk-mode population load; validates ID column exists |
| `LoadDataFileRows(path)` | Datafile load; no ID column check |
| `readCSVWithTypes(path)` | Shared implementation: returns raw records + `[]ColumnInfo` |
| `buildPopulationFromRecords(records, columns)` | Converts strings to typed Go values |

### Type detection

Samples up to 20 data rows per column. First non-empty value determines the type:

- Parses as `int` → `"int"`
- Parses as `float64` → `"float"`
- Equals `"true"`/`"false"`/`"True"`/`"False"` → `"bool"`
- Otherwise → `"string"`

Empty cells become `nil` in the row map.

### Saving (`SavePopulationDynamic`)

**Column discovery** starts with the load-time `ColumnInfo` order (existing columns keep their position), then appends any new string-key columns added by models, **sorted alphabetically** for determinism.

**Rows are sorted by ID** before writing (`fmt.Sprintf("%v", row[idColumn])` string comparison). Guarantees byte-identical output.

**Value formatting:** `strconv.FormatFloat(v, 'f', -1, 64)` — shortest representation that round-trips.

### `copyFile(src, dst)`

Streaming mode uses this to copy the last `year_N.csv` to the final output.

---

## 11. Validation pipeline

### Stage 1 — `lua_validate.go` (`ValidateAllScripts`)

Per-model:

1. Extract `script`.
2. `scanForCommonMistakes(script, model)` — returns warnings (see below).
3. `tryCompileScript(script)` — loads and runs the script in a fresh VM, checks `transition` is defined.
4. If `strictMode`, warnings become errors.

**Warnings currently emitted:**

| Check | Message |
|---|---|
| `#` used as comment | `line N: '#' is not a comment in Lua — use '--' instead` |
| `math.randomseed` called | `script calls math.randomseed() — Hekate seeds the RNG per-model automatically; manual seeding will override that seed.` |
| `io.lines`/`io.open` on a `.csv` when no `datafile:` | `line N: script reads a CSV with io.lines()/io.open() — consider declaring it under 'datafile:' ...` |

**Removed:** the "consider using tonumber(person.<col>)" warning (was a false positive — `LoadPopulationDynamic` already parses int/float columns into Go numbers before Lua sees them).

### Stage 2 — `datafile_validate.go` (`ValidateDataFiles`)

Per model with a `datafile:`:

1. `ResolveDataPath(dataDir, model.DataFile)` — may fail.
2. `StatDataPath(absPath)` — file existence and type.
3. On failure: print user-written path, resolved absolute path, and "did you mean" suggestion from `os.ReadDir(data_dir)`.

Two failure modes distinguished: **path resolution failed** (no filename suggestion) vs **file not found** (filename suggestion).

### Stage 3 — `runtime_validate.go` (`ValidateAllColumnsAgainstCSV`)

1. Read CSV header.
2. For each model: scan `script` for `person.<col>` and `person["<col>"]` references.
3. Any reference not in the header and not in the `-- hekate:allow-columns col1, col2` directive → error.
4. On error: `findClosestMatch` (Levenshtein-only) suggests a likely match; if none close enough, prints the full list of available columns.

### The `-- hekate:allow-columns` escape hatch

A script that *creates* a column declares:

```lua
-- hekate:allow-columns age
```

Suppresses the missing-column error for `age` on that model only.

---

## 12. HTML documentation set (bundled in version zips)

The user requested HTML versions of the README and all tutorials for bundling with each release zip. These have been produced and delivered.

**All HTML files share the same light theme:**
- White background (`#ffffff`), dark text (`#1a1a1a`)
- System sans-serif font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`)
- Single accent colour (`#2f6fdd`) for headings, links, callouts, buttons
- No JavaScript
- Self-contained (inline `<style>` in each file)
- Minimal CSS

### Files produced

| File | Content |
|---|---|
| `readme.html` | Full README content, light theme, links to full docs on GitHub + tutorials |
| `tutorials/tutorial1_aging.html` | Tutorial 1 |
| `tutorials/tutorial2_yaml_mortality.html` | Tutorial 2 |
| `tutorials/tutorial3_fertility.html` | Tutorial 3 (completed truncated ending) |
| `tutorials/tutorial_4_regression.html` | Tutorial 4 |
| `tutorials/tutorial_5_streaming.html` | Tutorial 5 |
| `tutorials/tutorial_6_stats.html` | Tutorial 6 |
| `tutorials/tutorial7_draws.html` | Tutorial 7 |

### Cross-linking

- `readme.html` links to `tutorials/tutorialN_*.html` for each tutorial.
- Each tutorial has a "← Back to README" link at top (`../readme.html`) and prev/next tutorial links at bottom.
- Image path in tutorials: `../img/HekateIco.png` for favicon.
- Image path in readme: `img/Hekate.png` for logo (NOT `hekate_dev.jpeg` — user specifically said use the non-dev version in HTML).

### Layout assumption

The HTML files assume this zip layout:
```
readme.html
tutorials/
  tutorial1_aging.html
  tutorial2_yaml_mortality.html
  ...
img/
  Hekate.png
  HekateIco.png
```

If the actual zip layout is flat, the paths need adjusting. **This has not been confirmed with the user.**

---

## 13. Markdown documentation — status of the update

The user requested updates to the `.md` files so they're correct for 0.9.2. Status:

| File | Status |
|---|---|
| `README.md` | ✅ Delivered |
| `LLM_PROMPT_TEMPLATE.md` | ✅ Delivered |
| `tutorials/tutorial7_draws.md` | ✅ Delivered |
| `tutorials/tutorial1_aging.md` | ✅ Delivered |
| `tutorials/tutorial2_yaml_mortality.md` | ✅ Delivered |
| `tutorials/tutorial3_fertility.md` | ✅ Delivered |
| `tutorials/tutorial_4_regression.md` | ⏳ Not yet delivered |
| `tutorials/tutorial_5_streaming.md` | ⏳ Not yet delivered |
| `tutorials/tutorial_6_stats.md` | ⏳ Not yet delivered |

**Next step when resuming:** produce the three remaining `.md` files, applying the corrections listed in §14.

---

## 14. Corrections to apply to remaining `.md` files

### `tutorial_4_regression.md`

1. **Every `hekate_stats.X` → bare `X`.** Occurrences: `hekate_stats.linear_predict` (×4), `hekate_stats.logistic_predict` (×3), plus mentions in the summary list and "What You'll Learn".
2. **Add a 0.9.1 → 0.9.2 migration warning** at the top (like Tutorial 6).
3. **Add a troubleshooting row** for `attempt to index a nil value (global 'hekate_stats')`.
4. **Add "Next Steps" link** to Tutorial 5.
5. Optionally update Step 6 (logistic regression) to mention `bernoulli_draw(prob)` as a cleaner alternative to `math.random() < prob`.

### `tutorial_5_streaming.md`

1. **Every `hekate_stats.linear_predict` → `linear_predict`** (×2 in the two example configs).
2. **Correct "Intermediate Files" section.** The source says `year_0.csv` through `year_3.csv` including the input, and says "these files let you resume simulations from any year". That's wrong. It writes `year_1.csv` … `year_N.csv`, copies the last one to `output_file`, and deletes them all.
3. **Add a callout** confirming `output_every_iteration` is ignored in streaming mode.
4. **Add a "Bulk vs Streaming: A Note on Reproducibility" section** explaining both seed formulas and warning that modes differ.
5. **Troubleshooting rewritten**: add the real runtime error `CSV is not sorted by area column 'X'`; correct the "out of disk space" item to note Hekate auto-deletes intermediates on clean runs.
6. **Add "Next Steps" link** to Tutorial 6.

### `tutorial_6_stats.md`

1. **Remove the outer "Here's the complete tutorial, ready to save as..." wrapper** and the nested triple-backtick block — those were paste artefacts.
2. **Every `hekate_stats.X` → bare `X`** (25+ occurrences).
3. **Add a 0.9.1 → 0.9.2 migration warn-box** at the top.
4. **"uses `vm.random`" → "uses Hekate's dedicated RNG"** (field renamed to `vm.rng`).
5. **Part 9 Summary Table expanded from 8 to 14 functions**, split into three tables (predict / action draw / distribution draw).
6. **Part 10 "Next Steps"** should point forward to Tutorial 7.
7. **Fix internal cross-references** (some still show `hekate_stats.` prefix).

---

## 15. Testing checklist

Before writing code or docs, confirm the current state runs:

```bash
cd hekate-src
./build.sh
./dist/hekate-linux-amd64 --version              # → hekate 0.9.2
./dist/hekate-linux-amd64 config_test.yaml       # → clean run, 5 snapshots
diff output_5.csv output.csv && echo "MATCH"     # → MATCH

# Determinism:
./dist/hekate-linux-amd64 config_test.yaml && mv output.csv run1.csv
./dist/hekate-linux-amd64 config_test.yaml && mv output.csv run2.csv
diff run1.csv run2.csv && echo "DETERMINISTIC"   # → DETERMINISTIC
```

Expected `output_1.csv` (5-row smoke test): ages incremented, income adjusted by lookup rules, person 3 (`alive=false`) with `M,false,0,0` rule: income unchanged.

---

## 16. Known issues / decisions needed

### 16.1 `script:` inside `parameters:` vs `datafile:` as a sibling — inconsistency

Three options were considered:
1. Move `datafile:` inside `parameters:` — rejected (fragile).
2. Move `script:` to a sibling — breaking change, recommended for 1.0.
3. Support both, deprecate `parameters["script"]` — backwards-compatible, recommended if preserving existing configs.

**No decision made.** Deferred to 1.0.

### 16.2 Multiple lookup files — deferred

`DataFile string` supports one file. Forward-compatible design:

```go
DataFiles map[string]string `yaml:"datafiles"`   // multiple, named
DataFile  string            `yaml:"datafile"`    // legacy single
```

Each `DataFiles[name]` becomes `params.<name>` in Lua. Deferred until a model actually needs two lookups.

### 16.3 Uniform vs normal noise in `increment_income`

`config_test.yaml`'s `increment_income` model uses `(2 * math.random() - 1) * rule.sd` (uniform in [-sd, +sd]). The description says "uniform noise". No action needed for docs, but if the original author intended normal, the script and description both need updating. **Not yet resolved.**

### 16.4 `output_every_iteration` in streaming mode — ignored

Documented in README and tutorials as bulk-only. No code change needed unless the feature is requested for streaming.

### 16.5 Bulk vs streaming seeds differ — documented but surprising

- Bulk: `seed = baseSeed + iteration*1000 + modelIndex`
- Streaming: `seed = baseSeed + year*100000 + areaCount + modelIndex`

Same config, different seeds → different results in bulk vs streaming mode. Documented prominently in the 0.9.2 docs.

### 16.6 `population_file` not resolved against `data_dir` — path asymmetry

Documented prominently with a callout in the README. Recommended 1.0 fix: resolve both against `data_dir`, or add `population_dir`.

### 16.7 `params.script` is available to scripts

Because `ExecuteLuaModel` copies `model.Parameters` wholesale into `params`, `params.script` is the source string. Trivial to exclude as part of the §16.1 refactor.

### 16.8 Tutorial file name typo

`totorial_4_regression.md` and `totorial_5_streaming.md` carry a typo in the repo. The 0.9.2 docs (README, LLM template, HTML files) **corrected** the links to `tutorial_4_regression.md` and `tutorial_5_streaming.md`. **The actual `.md` files still need renaming.** When delivering the corrected files (see §14), they should be saved under the corrected names.

### 16.9 HTML zip layout not confirmed

See §12. The HTML files assume a `readme.html` + `tutorials/` + `img/` layout. If flat, paths need adjusting.

---

## 17. Backlog / deferred items

| Item | Status | Notes |
|---|---|---|
| `hekate_rng.normal(mean, sd)` as standalone | Superseded | `normal_draw(mean, sd)` now exists as a bare global. |
| Multiple named datafiles | Deferred | See §16.2. |
| `hekate_lookup.index_flat` | Deferred | Flat single-key variant. Skip until asked. |
| `hekate_io.read_csv` | Deferred | Explicit CSV reads from Lua. `datafile:` + `hekate_lookup` cover the use case. |
| Sandbox `io.*` in Lua | Deferred to 1.0 | Breaking change for scripts using `io.lines`. Currently only warned about. |
| Hot-reload datafiles | Not designed | `ResetDataCache` exists on the VM but isn't called anywhere. |
| `--check-lua <file>` flag | Not implemented | Useful debug tool. |
| Deprecation warnings for `parameters["script"]` | Not implemented | Part of §16.1. |
| Complete remaining tutorial `.md` files | In progress | See §14. |
| `hekate_next_id` / `hekate_max_id` Lua helpers | Proposed | Discussed in this thread; not yet implemented. Would provide a stateful per-model ID allocator (solving the streaming-mode ID collision problem) plus a pure max-ID query. Would go in a new `hekate_id.go`, registered in `NewLuaVM`, reset in `ExecuteLuaModel` alongside `vm.Seed`. |

---

## 18. Design principles to preserve

1. **The CSV header is the only source of truth for column names.** No hard-coded lists, no synonym tables, no domain knowledge in the validator.
2. **The engine knows nothing about specific column types or meanings.** Everything comes from `DetectColumns` on the actual file.
3. **Reproducibility is inviolate (within a mode).** Every draw goes through `vm.rng`. `vm.Seed()` is called before every model execution. Do not add nondeterministic functions to the Lua VM.
4. **Validation is a first-class stage.** Scripts, datafiles, and column names all get checked before the run starts.
5. **Errors should be self-explanatory.** When something is wrong, the message should name the problem and show the alternatives.
6. **New engine features are self-contained files.** `hekate_rng.go`, `hekate_lookup.go`, `datafile_validate.go`, `paths.go` were each added as a single new file plus a registration call. Keep that pattern.

---

## 19. What the new thread should do first

1. **Read this document.** It supersedes the original 0.9.1 handoff, which had several claims that are now known to be wrong.
2. **Ask the user for the files listed in §20** before doing anything else. Several key files are not included in this document and must be obtained directly.
3. **Check the state of the `.md` tutorial files** (§13). If `tutorial_4_regression.md`, `tutorial_5_streaming.md`, `tutorial_6_stats.md` haven't been updated yet, produce them per §14.
4. **Verify the HTML files** produce a working zip if that hasn't been done.
5. **Ask the user** whether the zip layout assumption (§12, §16.9) is correct.
6. **Ask the user** whether the tutorial files should be renamed to `tutorial_4_regression.md` and `tutorial_5_streaming.md` in the repo (§16.8).
7. **Otherwise, no further work is needed for 0.9.2 documentation.** The README, LLM template, Tutorial 7, and all HTML files are complete and correct. The remaining tutorial `.md` updates are mechanical.

---

## 20. Files the new thread needs — please request these from the user

This document describes the state of the codebase but does not contain the source files themselves. To do meaningful work (fix the remaining `.md` files, implement `hekate_next_id`, verify the HTML, or anything else), the new thread must ask the user for the following files. **Do not proceed until you have them.**

### Source code (essential)

- `main.go`
- `config.go`
- `paths.go`
- `helpers.go`
- `lua_vm.go`
- `hekate_rng.go`
- `hekate_stats.go`
- `hekate_lookup.go`
- `lua_conversion.go`
- `population_io.go`
- `simulation_bulk.go`
- `simulation_streaming.go`
- `lua_validate.go`
- `datafile_validate.go`
- `runtime_validate.go`

### Smoke test assets (essential to verify a clean run)

- `config_test.yaml`
- `data/population.csv`
- `data/rules_increment_income.csv`

### Documentation to be corrected (essential to §14)

- `tutorials/tutorial_4_regression.md` (or `totorial_4_regression.md` if not yet renamed)
- `tutorials/tutorial_5_streaming.md` (or `totorial_5_streaming.md` if not yet renamed)
- `tutorials/tutorial_6_stats.md`

### Documentation already delivered (useful to confirm what landed)

- `README.md` (0.9.2 version, as delivered)
- `LLM_PROMPT_TEMPLATE.md` (0.9.2 version, as delivered)
- `tutorials/tutorial7_draws.md`

### Build and metadata

- `build.sh`
- `go.mod`
- `go.sum`
- `LICENSE` (if it exists — README references it)

### HTML files (if verification or adjustment is needed)

- `readme.html`
- `tutorials/tutorial1_aging.html`
- `tutorials/tutorial2_yaml_mortality.html`
- `tutorials/tutorial3_fertility.html`
- `tutorials/tutorial_4_regression.html`
- `tutorials/tutorial_5_streaming.html`
- `tutorials/tutorial_6_stats.html`
- `tutorials/tutorial7_draws.html`
- `index.html`

### Images (if HTML rendering needs checking)

- `img/Hekate.png`
- `img/HekateIco.png`
- `img/hekate_dev.jpeg`

### Suggested first message to the user

> "I have the 0.9.2 handoff document. Before I do anything, please upload the source files listed in §20 of that document — the 15 Go files, the smoke-test assets (`config_test.yaml` and `data/`), and the three tutorial `.md` files I need to correct. If you have the `go.mod`, `build.sh`, and the HTML files, those would help too. Once I have them, I'll work through the remaining tutorial corrections (§14) and then we can pick up anything else you need."

---

## 21. Key facts to remember

- **Version:** 0.9.2
- **Bare globals:** `linear_predict(...)`, `normal_draw(...)`, NOT `hekate_stats.*`
- **`hekate_stats` table:** does not exist in 0.9.2
- **`hekate_rng.*` and `hekate_lookup.*`:** still namespaced, unaffected by the bare-globals change
- **14 statistical functions:** 5 predict + 3 action draws + 6 distribution draws
- **Seed formulas:** bulk = `base + iter*1000 + modelIdx`; streaming = `base + year*100000 + areaCount + modelIdx`
- **Bulk vs streaming:** different results for the same config, both reproducible
- **`output_every_iteration`:** bulk mode only; ignored in streaming
- **Streaming `year_N.csv` files:** written during the run, deleted at the end
- **Path asymmetry:** `population_file` is CWD-relative, `datafile` is `data_dir`-relative
- **Three validation stages:** Lua syntax → datafile existence → column names
- **`-- hekate:allow-columns col1, col2`:** escape hatch for model-created columns
- **HTML files:** light theme, no JS, self-contained, `#2f6fdd` accent
- **Tutorial filename typo:** `totorial_4_regression.md` and `totorial_5_streaming.md` need renaming (links in docs already corrected)
