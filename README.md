# Fact Drop v5 — Road of Evidence

A self-contained classroom activity for evaluating competing claims, testing predictions, correcting misconceptions and consolidating essential facts. The car follows a procedurally rendered stunt course. Two narrators present claims, and the class chooses which one to investigate. Both routes lead to the same verified fact, but the roadways remain separate: the weaker path ends, and the car respawns on the preferred road after the evidence is explained.

## Run the game

Open `index.html` in a modern desktop browser (Chrome or Edge recommended). No installation, web server, JavaScript library, API key or account is needed. For offline speech, choose locally installed voices. The included eight-fact **Forces & Motion — Road of Evidence** lesson is also embedded in the HTML. Select **Load / edit TSV → Sample lesson** to restore it if an older lesson is saved.

For GitHub Pages, place `index.html` in the root of the repository's publishing branch. Commit and push; an existing Pages deployment will update automatically. `sample.tsv` and this README can be committed alongside it.

## A round

1. Narrator introduces a situation. Each narrator states a competing claim.
2. Both claims appear together. The car approaches a fork, slowing and holding at the junction if necessary. Vote as a class and click a card or press **1** for left / **2** for right. Claim placement is shuffled separately for each concept.
3. The car follows the selected route. The narrator presents a thought experiment or evidence test, then the class gets prediction time.
4. The predicted/observed outcome is explained. A shared conclusion states the reliable science, regardless of the selected path.
5. Only after the outcome and shared conclusion, the road resolves. The preferred route continues; the weaker route runs out of road and the car falls for about 1.45 seconds before respawning on the preferred route. If both claims are accepted, either route continues without a fall.
6. The definition appears, then the term is revealed after the existing guessing delay. Optional alternating dialogue follows, and the term floats into its fixed rank. Only verified lesson facts enter the ranking.

Both roads are deliberately neutral until the explanation is complete: no red/green answer cues or premature failure animation. There is no public score, loss of progress or repeated question after the fall. The outcome and conclusion still explicitly correct the misconception. The car has ordinary scripted stunt obstacles outside fork segments; those are not correctness signals. The game never invents evidence or changes the science based on the selected path.

## TSV format

The first line contains only the lesson title. Each subsequent line is a fact, in its desired ranking order. Separate fields with **literal tabs**, not spaces or the text `\t`. Do not add a header row. Keep each fact on one physical line (no literal line breaks or tabs inside fields). Blank lines are ignored. 1–40 facts per lesson.

### Branching row (12 required fields)

| Column | Field | Purpose |
|---:|---|---|
| 1 | Term | Verified term, revealed at the end |
| 2 | Definition | Accurate definition |
| 3 | `@branch` | Literal marker enabling an investigation |
| 4 | Scenario | The situation or problem |
| 5 | Claim 1 | Narrator 1's candidate explanation |
| 6 | Claim 2 | Narrator 2's candidate explanation |
| 7 | Preferred | `1`, `2`, or `both` (determines the continuing route after the evidence; recorded in teacher log) |
| 8 | Test 1 | Thought experiment/question for claim 1 |
| 9 | Outcome 1 | Explanation of the result for claim 1 |
| 10 | Test 2 | Thought experiment/question for claim 2; `=` reuses Test 1 |
| 11 | Outcome 2 | Explanation of the result for claim 2; `=` reuses Outcome 1 |
| 12 | Shared conclusion | Verified takeaway, independent of the route |
| 13+ | Optional dialogue | Alternating narrator 1, narrator 2, narrator 1, narrator 2… after the term reveal |

Narrator numbers refer to authorship, not road positions. The two claims randomly swap left/right positions each round. Preferred can be `both` if both claims are defensible; the conclusion should explain any assumptions or trade-offs. Either narrator can be the stronger one. Use `=` only in Test 2 or Outcome 2 when the first route's text is also appropriate for the second route.

Example (actual tabs):

```tsv
Moon Mission
Mass	The amount of matter in an object, measured in kilograms.	@branch	A supply crate arrives on the Moon. Which idea should we investigate?	The crate loses mass because it weighs less.	Its mass stays the same if nothing enters or leaves.	2	Imagine sealing ten kilograms of supplies inside the crate. Nothing enters or leaves. Where would the missing matter have gone?	There is no missing matter. Weaker lunar gravity changes weight, not mass.	Imagine comparing the crate against standard masses using an ideal balance on the Moon. What changes?	The crate still balances against the same standard masses, even though the gravitational forces are smaller.	Mass stays the same when location changes without a change in the object's contents.
```

### Older rows remain valid

```tsv
Forces
Force	A push or pull.
Mass	The amount of matter in an object.	Would my mass change on the Moon?	No, your weight would change instead.
```

Rows without `@branch` in column 3 use the original v3 flow. Mix branching and conventional rows freely, e.g. three major misconceptions and five simpler vocabulary items. Blank dialogue cells preserve speaker position but are skipped. Data is stored in the browser when you load a lesson; select **Sample lesson** to replace the editor text, then **Load lesson** to apply it.

## Keep dataset size manageable

The route choice is local to each fact, not a permanent story state. The car continues on the preferred physical roadway, rather than merging both roads, but the next concept is independent of previous decisions. With 10 branching facts there are 20 local routes, not 1,024 authored story paths. A single shared experiment can be reused with `=`. Do not write different endings for combinations of earlier choices. If you want a narrative, make every concept a stage in a common mission and write conclusions that make sense from either route. Vary which speaker is more accurate. A partially correct claim may need an additional condition or a more complete explanation rather than a simple negation.

For a thought experiment, use a concrete scenario, a counterfactual or a prediction, then a clear scientific outcome. Separate the question from the explanation so the students can predict before seeing the answer. Avoid making the shared conclusion depend on which claim was picked. Use concise sentences to keep narration and captions readable.

## Controls

| Control | Function |
|---|---|
| Space | Start / pause / resume |
| 1 / 2 | Pick left / right at a fork |
| Right arrow | Advance one stage (cannot bypass choosing a route or the route-resolution animation) |
| F | Toggle fullscreen |
| H | Hide/show the controls |
| Restart | Clear ranks, teacher log and reshuffle |
| Think time | 8 seconds by default after the test is read; 4/12/20 seconds or Manual (teacher advances) |
| Read time / Answer delay | Original definition reading and guessing settings |
| Float time | Time for term to move to its rank |
| Announcer / Reading speed | Narration and word timing |
| Car speed | Off / Slow / Normal / Fast (Off skips the route animation) |
| Voices | Choose and preview two distinct voices |
| Teacher log | Private in-session record of selected narrator and author's preferred claim; open only when not projecting |
| Load / edit TSV | Paste, import, edit or export TSV |

Click a revealed term to review its definition. Click Next or Play to return to the active stage. The log is cleared when restarting or loading a lesson. It is not a grade, and it is not persisted across reloads.

## Limitations

- Scripted 3D-style canvas animation, not a physics simulation; both paths look equally viable until the shared conclusion; the weaker path then terminates, followed by a scripted fall and respawn. Thought experiments are narrated, not separately animated simulations.
- Browser speech synthesis depends on voices installed/available on the device. Online voices may send the text to the browser's speech provider. Local voices or timed silent captions work without an online AI service. Exact word synchronization depends on speech boundary events.
- This version is designed for teacher-controlled whole-class use, not simultaneous student devices. No student accounts, scoring, or adaptive AI are included.
- Long captions scroll. Short statements and experiments work best on a classroom display.
