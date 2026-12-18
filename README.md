# Inventor Drawing AI: Letting an LLM Plan Engineering Drawings Without Ever Touching CAD

<!-- add image: ![Hero infographic](images/hero-infographic.png) -->
<!-- Hero poster: CHALLENGE / SOLUTION / IMPACT one-pager. Left: manual view-by-view drafting and unchecked drawings. Centre: 3D model -> AI plan -> deterministic drawing, review panel. Right: "AI decides, code draws" with the 13 review checks and 3 contracts as headline numbers. -->

> **The AI decides. It never touches the drawing.**

Most "AI for CAD" demos hand a language model an API and let it drive. That works right up until the model hallucinates a call. You don't get an error. You get a drawing that looks right and isn't. A dimension attached to the wrong edge is worse than a crash, because a crash doesn't get released to the shop floor.

Inventor Drawing AI is an Autodesk Inventor add-in built around the opposite idea. The language model plans the drawing. Ordinary, deterministic code builds it. The two halves meet only through validated data, and the build system makes sure it stays that way.

---

## The problem

Producing a 2D drawing from a finished 3D model is a lot of repetitive judgement. You choose a sheet size and scale, decide which views to show, place them, add a section through the bore, put centre marks on holes, dimension the overall envelope, call out holes, add the general notes and fill the title block. For assemblies you add a parts list and balloons.

Checking an existing drawing is just as tedious. Does the material on the sheet match the model? Does the drawing number match the file? Is there a units note? Does every section have hatching? Did someone forget the balloons? These checks are easy to describe and easy to miss.

Both jobs are good candidates for automation. Neither is a good candidate for letting a probabilistic model issue CAD commands.

## What the tool does

The add-in adds a docked panel to Inventor with two modules.

**Generate.** With a part or assembly open, the tool analyses the model and produces a new drawing: sheet size and orientation, scale, projection angle, view set and placement, centrelines, dimensions, hole callouts, notes and title block. For assemblies it adds a parts list, balloons and envelope dimensions.

**Review.** With an existing native drawing open, the tool walks the drawing's live object tree, follows references back to the source model, and reports findings with a severity, a category, the reason and a suggested fix. It can then:

- place small numbered badges on the sheet at each finding's location, and remove them again cleanly;
- auto-fix selected issue types (balloons on assemblies, geometry-driven dimensions on parts);
- export a PDF of the drawing with an auto-generated findings report sheet appended, without leaving that sheet in the drawing file.

Drawing-altering actions sit behind explicit human approval. Nothing is applied silently.

<!-- add image: ![Generate tab](images/screenshot-generate-tab.png) -->
<!-- Screenshot: the docked panel's Generate tab inside Inventor with a part open; target file, type/status, standard and projection options, and the Analyse Model / Create Drawing buttons visible. -->

## Key features

- **AI planning, deterministic execution.** The model only ever sees a structured summary of the geometry and only ever returns a structured plan.
- **Schema-validated contracts.** Three versioned JSON contracts cross the AI boundary: a geometry summary, a drawing plan, and a review report.
- **Graceful failure.** If the model returns malformed output, the tool tries to recover the JSON, and if that fails it falls back to a minimal valid plan instead of crashing or drawing nonsense.
- **13 rule-based review checks.** Sheets present, title block present, material matches the model, sheet size defined, drawing number matches the filename, a general note exists, units note present, centre marks on holes, hatching in sections, parts list and balloons on assembly drawings, dimensions present, and hole callouts compared against the model.
- **Review reads the drawing, not a picture of it.** Because review uses the drawing's own data, there is no OCR or fuzzy matching to tune.
- **Redline markup that cleans up after itself.** Numbered badges match the report table and can be cleared at any time.
- **Choice of model backend.** The settings support Anthropic's Claude API and a local model served through Ollama. The API key is encrypted at rest with Windows DPAPI for the current user and is never written to logs.

## How it works

The solution is split into layers, and the split is enforced by the compiler rather than by convention. The layers that hold the contracts, the LLM client and the user interface have **no reference to the Inventor interop library at all**. If someone tried to call the CAD API from the decision layer, the build would fail.

Continuous integration proves the point: the decision half of the solution compiles on a plain Windows build agent with no Inventor installed. Break the boundary and that build stops working.

```mermaid
flowchart LR
    M["3D model<br/>(part or assembly)"] --> X["Extractor<br/>(Inventor-side)"]
    X -- "geometry summary<br/>(JSON)" --> L["LLM planner<br/>(no CAD access)"]
    L -- "drawing plan<br/>(JSON, schema-checked)" --> E["Executor<br/>(deterministic Inventor calls)"]
    E --> D["New drawing"]
    D2["Existing drawing"] --> R["Reviewer<br/>(13 rule checks)"]
    M -.-> R
    R -- "review report<br/>(JSON)" --> U["Panel: findings,<br/>badges, auto-fix, PDF"]
    U -- "human approval" --> E
```

<!-- add image: ![Architecture infographic](images/architecture-infographic.png) -->
<!-- Infographic: the decision/execution boundary. Left column "Decision layer (no CAD reference)": contracts, LLM client, UI. Right column "Execution layer (Inventor)": extractor, executor, reviewer, marker. Only JSON arrows cross a bold vertical wall labelled "compiler-enforced boundary". -->

**Extraction.** The extractor reads identity and iProperties, mass and material, the bounding envelope, holes with thread data, fillets, chamfers, circular and rectangular patterns, named parameters and, for assemblies, the component structure. It packs this into the geometry summary.

**Planning.** The LLM layer builds a prompt from that summary and asks for a drawing plan: sheet, scale, projection, which views, where dimensions go, which callouts and notes. The response is parsed and validated against the plan schema.

**Execution.** The executor turns the plan into a real drawing using only deterministic API calls. It auto-fits the scale to the sheet, post-processes view spacing, adds centrelines on every view, places geometry-driven dimensions (largest visible diameters, overall length and height), generates section views with an automatic cut line, and for assemblies adds the parts list, balloons and envelope dimensions.

**Review.** The reviewer runs each check in isolation, so one failing check cannot abort the rest, and counts findings by severity from Critical down to Cosmetic.

The real benefit of this split is testability. The extractor can be checked against known models, the executor against known plans, and the LLM layer against recorded summaries, each without the others. Most LLM-in-the-loop tools can't be tested like this because the model and its side effects are tangled together.

## Tech stack

- Autodesk Inventor 2024 add-in (COM interop), .NET Framework 4.8, x64
- C# with WPF for the docked panel and a custom theme
- System.Text.Json and JSON Schema for the contracts
- Serilog-style structured logging routed to an in-panel log
- Anthropic Claude API and Ollama (local models) as LLM backends
- Windows DPAPI for secret storage
- GitHub Actions CI that builds the decision layer without Inventor

## Workflow walkthrough

1. **Open a part or assembly** in Inventor. The panel picks up the active document and shows its type and status.
2. **Analyse Model.** The extractor builds the geometry summary and the log shows what was found.
3. **Create Drawing.** The planner returns a drawing plan, the executor builds the drawing, and an elapsed-time indicator tracks progress.
4. **Open the drawing and switch to Review.** Press *Review Drawing* to run the checks.
5. **Read the findings list,** with severity, check ID, category, reason and suggested fix for each.
6. **Mark Findings** to drop numbered badges on the sheet, or **Clear Marks** to remove them.
7. **Auto-Fix Findings** for the supported issue types, after approval.
8. **Export Report PDF** to get the drawing sheets plus a findings report sheet in one file.

<!-- add image: ![Review tab with findings](images/screenshot-review-findings.png) -->
<!-- Screenshot: Review tab after a run, showing the findings list with severity, check ID, category, reason and suggested fix. -->

<!-- add image: ![Drawing with numbered badges](images/screenshot-marked-drawing.png) -->
<!-- Screenshot: a drawing sheet with the small numbered finding badges placed next to views. Use a generic demo part with no company title block. -->

## Results and impact

The repository makes no measured time-saving claims, so none are made here. What it does show, qualitatively:

- The LLM cannot corrupt a drawing directly. In the worst case its plan fails validation and a safe fallback is used.
- Drawing review becomes a repeatable 13-point check instead of a memory exercise, and the output (badges plus a PDF report) can be handed straight to the author.
- The core decision logic builds and can be tested on machines without a CAD licence.

## Limitations and roadmap

The first version is deliberately narrow:

- **ASME Y14.5 and third-angle projection only.** No ISO GPS yet.
- Stock Inventor templates and title blocks; no learned house style.
- Review works on native drawings only, with no PDF input and no vault integration.
- **Drawing quality follows model quality.** A model without named parameters or a sensible feature tree gives a weaker summary and a more generic plan.
- **View placement is heuristic.** Complex parts still need a human pass.
- Inventor's COM API is single-threaded, so long extractions on large assemblies block the UI.
- "Passes review" means the drawing matches its source model. It doesn't mean full compliance with Y14.5.
- Built against Inventor 2024. The interop surface changes between releases.
- In the current build, plan generation goes through the local Ollama path. A direct cloud-model call is planned but not wired in yet.

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
