# Notes: Organizing Before Starting a Project

## 1. Clarify the goal

### Project: Manoomin Detection

**Goal:** Use vision models (existing or custom-built) to detect an aquatic
plant (wild rice / manoomin) in images. ~800 images collected across 2024
and 2025, currently stored on an SSD (to be reviewed later).

**Done — long-term (future work):** A working app/plugin deployable to a
node running at the edge.

**Done — short-term (current focus):** Test on a subset of 10-100 images
and produce data/results to analyze. Purpose is to learn how to build
toward the larger model before scaling up to the full ~800 image dataset.

**Out of scope (for now):**
- Live or current images from deployed nodes — using only the existing
  2024/2025 collected image set for now
- Additional exclusions to be defined as the project develops

### Next: steps / tools / organization to figure out
- [ ] Review the SSD image set: count, format, resolution, folder structure, capture metadata (date, location, device)
- [ ] Decide on labeling/annotation approach and tool (e.g. bounding boxes vs. segmentation masks) for the 10-100 image test set
- [ ] Choose a starting model/framework to experiment with (existing pretrained model vs. training from scratch)
- [ ] Set up a local or cloud environment for experimentation (GPU access, Python env, dependencies)
- [ ] Define what "results to analyze" means concretely (accuracy, precision/recall, sample detections to eyeball)
- [ ] Establish a repo/folder structure for code, data references, and experiment outputs
- [ ] Plan the path from small test set -> full 800-image set (what needs to change: compute, storage, labeling effort)

## 2. Gather context

### Project: Manoomin Detection

**Existing code / docs / prior attempts:** None on our end — starting
fresh. Other models or methods may exist elsewhere; we'll acknowledge and
look into those later rather than build on them now.

**Deadlines:**
- Major deadline: end of 2026 — working plugin
- Short-term deadline: 2026-07-27 (5 days out) — the small-scale test
  (10-100 images) and resulting data/analysis from Section 1

### Open questions to resolve
- [ ] What format/access do we have to the ~800 images on the SSD (file types, folder layout, any existing metadata)?
- [ ] Are any images already labeled, or does labeling start from zero?
- [ ] What counts as "wild rice present" in an image — whole plant, partial view, distance/angle constraints?
- [ ] What hardware/compute is available now vs. what the short-term test needs?
- [ ] What edge node(s) will eventually run the plugin — what are their compute/OS/runtime constraints? (affects model choice even now)
- [ ] Who else, if anyone, is involved or needs to review progress before the 2026-07-27 checkpoint?
- [ ] Are there existing wild rice detection models/papers/methods worth reviewing later (acknowledged now, not pursued yet)?

## 3. Break down the work

### Project: Manoomin Detection

**Major milestones/phases:** None defined yet — will list as the project
moves forward.

**Riskiest / least-understood part:** Writing the code itself. User's
background is environmental engineering (domain science), not computer
science, so the coding/ML-implementation side is the area with the most
uncertainty and risk — likely needs the most learning support, review, and
extra time buffer.

## 4. Set up the environment

### Project: Manoomin Detection

**Repos:**
- Short-term (10-100 image test): this repo — `sage-summer-camp-2026`
- Long-term (full project/plugin): a separate, brand-new repo —
  https://github.com/JLGphd/Manoomin-Collective-Project — currently empty,
  needs to be built from scratch (README, structure, etc.)

- [ ] Branching/commit conventions agreed on
- [ ] Tooling installed (linters, test runners, CI if needed)
- [ ] Set up Manoomin-Collective-Project repo (README, initial structure) when short-term test is ready to graduate into it

## 5. Plan before building

### Project: Manoomin Detection

**Collaborators / stakeholders:**
- Argonne
- UIC
- Northwestern
- Bad River Band of Lake Superior Chippewa
- Manoomin
- Jordan G.
- Ella N.
- Dave M.

**How to sketch the approach (before writing code):**
- [ ] Draw the pipeline as boxes: image in -> preprocessing -> model -> output -> what happens with the output
- [ ] Name one baseline model on paper to try first for the 10-100 image test (don't sketch multiple options yet — keep coding risk narrow, see Section 3)
- [ ] Write a one-sentence success metric for the short-term test (e.g. "correctly flags wild rice in X% of the test images")
- [ ] Sketch the data flow, not just the model flow: where images live during testing, where labels get stored, where results get written
- [ ] Get alignment with collaborators above on the plan before scaling to the full dataset/long-term repo
- [ ] Revisit and adjust as new information comes in

## 6. Track as you go
- Keep a running log of decisions and why they were made
- Note blockers as they come up, not after the fact

## Running log

##July 25, 2026: GBIF / iNaturalist dataset discovery
- Found a GBIF occurrence dataset (very likely iNaturalist-sourced) with ~4762 images of the target species (Zizania palustris / manoomin), possibly carrying labels. Assessing how it fits BEFORE integrating.
- Key reality: these are handheld, eye-level naturalist photos (close-ups of plants/panicles/seeds, habitat shots) — a large DOMAIN GAP from the fixed overhead W083 bottom-camera marsh frames that are our actual target. So iNat is pretraining/augmentation + reference material, NOT a substitute for labeling our own W083 images, and NOT our test set.
- Where it fits, strongest to weakest:
  1. Presence / species classifier ("is this manoomin?") — STRONG. Thousands of positives; can pull confusable graminoids (Phragmites, cattail, other Zizania spp.) as hard negatives.
  2. Reference imagery for the 7-stage labeling guide — STRONG, immediate.
  3. Embedding sanity check — feed iNat images through BioCLIP, confirm embeddings separate flowering vs. fruiting before trusting them on the hard W083 domain.
  4. Phenology pretraining/augmentation — PARTIAL. iNat phenology annotations are coarse (flowering / fruiting / budding / none) and often blank; they map to only ~2 of our 7 stages (Flowering, Seed Producing). Submerged / Floating Leaf / Emergent Leaf / Shattering / Senescence are not in iNat's schema.
- Verify before downloading ("may be labeled" is unconfirmed):
  - Correct taxon (Z. palustris vs Z. aquatica / Z. latifolia — iNat can lump).
  - How many are research-grade (community-confirmed ID) vs needs-ID.
  - Actual phenology-annotation coverage — likely a fraction of the 4762.
  - Per-image licenses (GBIF export includes a license field: CC0 / CC-BY / CC-BY-NC / all-rights-reserved) — matters for training and especially publishing.
  - Cultural / data-sovereignty note still applies (CARE) even though these are public iNat photos.
- How to pull: GBIF occurrence download (Darwin Core archive) or the GBIF API / `pygbif`; the multimedia extension carries image URLs + eventDate + lat/long + license.
- Net: exciting mainly as a PRESENCE-classifier + reference-imagery win, and a modest phenology-pretraining win — the label-schema mismatch and domain gap mean it does NOT replace labeling our own W083 frames.
- Next: verify taxon + label coverage on GBIF, then decide a two-track plan (Track A presence: iNat-heavy; Track B phenology on W083: iNat as pretraining/reference only).

##July 25, 2026 (cont.): folder move, cleanup, BioBench recon
**Repo locations moved.** Live repos are now under `~/VSCode/Repos/`, not `~/Repos/`. The old `~/Repos/Manoomin-Collective-Project` is a leftover stub (just a copy of this notes file, no `.git`) — left in place deliberately, but don't work in it.

**Cleanups done:**
- Deleted 74 macOS AppleDouble (`._*`) files from `biobench_first_pass/images/`. Folder is now exactly 72 real JPEGs, matching the 72-row manifest.
- **Resolved the 146-vs-72 mystery from July 24: it was never `SOURCE_DIR`.** The extra ~74 "images" were AppleDouble files the SSD generates. `biobench_prep.py` already had the fix (`and not f.startswith('._')`); the stale copy inside `organize_photos.py` did not.
- Stripped the duplicated prep script out of `organize_photos.py` (239 -> 94 lines). Kept the commented-out date-mover; removed only the outdated copy.
- Anchored `OUTPUT_DIR` in `biobench_prep.py` to `os.path.dirname(os.path.abspath(__file__))` so it no longer depends on the working directory (it lives *inside* `biobench_first_pass/`, so the old `"./biobench_first_pass"` only worked from repo root).
- Expanded `.gitignore`: imagery (`*.jpg` etc. and `biobench_first_pass/images/`) stays out of the repo — CARE/data-sovereignty, and the SSD is the source of truth. Scripts + `manifest.csv` are tracked.
- `sage-image-test.py` is now empty (superseded by `data_pull.py`) — decide whether to `git rm` it.

**Manifest status:** 72 rows, **49 labeled**. Stage counts: Floating Leaf 21, Emergent Leaf 19, Seed Producing 15, Flowering 8, Shattering 8, Senescence 8. **Submerged has 0 examples — only 6 of 7 stages are usable.** Labels track the season coherently (leaf stages in May/June -> flowering in July -> shattering/senescence by August), which is a good sign the labeling is real signal.

**BioBench recon** (forked to `github.com/JLGphd/biobench`, cloned to `~/VSCode/Repos/biobench`):
- It's a *frozen-embedding* benchmark — extract features once with a vision backbone, then fit a lightweight probe (SVM / small MLP / nearest-centroid). It never fine-tunes.
- Each task = `src/biobench/<task>/__init__.py` exposing `benchmark(cfg) -> Report` and `bootstrap_scores(df)`. Entry point `benchmark.py`, driven by TOML configs, **dry-runs by default (`--no-dry-run` to actually run)**.
- `src/biobench/fishnet/` is a near 1:1 template for us: multi-label binary traits, MLP probe on frozen features, macro-F1.
- Adding our task = 3 edits: new `src/biobench/manoomin/__init__.py`; add a `manoomin: str = ""` field to the `Data` dataclass in `src/biobench/config.py`; a TOML pointing `data.manoomin` at our image dir. BioCLIP loads as `org = "open-clip"`, `ckpt = "hf-hub:imageomics/bioclip"`.
- Env notes: needs Python >=3.12 (we have 3.11) but `uv` supplies its own, so **no system Python upgrade** — decided against it, since 3.14.6 is already present via Homebrew and has no torch wheels, and our working stack is global in 3.11 with no venv protecting it. Set `device = "mps"`. `torch.compile()` in fishnet's `get_features` is flaky on MPS. No `uv.lock` in the repo, so `uv sync` resolves fresh.

**BIGGEST OPEN RISK — date leakage.** The 49 labels come from only 6 survey dates x 12 hourly frames, and frames within a date are the same scene with essentially one label. **Effective n is ~6, not 49.** The manifest's current random per-image `split` puts near-duplicate frames on both sides -> inflated, meaningless accuracy. Fix: split by DATE (leave-one-date-out CV across the 6 dates), report per-date. At n=6 the embedding cluster plot is a more defensible deliverable for 7/27 than any accuracy number.

**Time estimate:** ~1-2 h to a cluster plot (needs only embeddings, NOT the task integration); +3-5 h for the full task with probe + bootstrap CIs.

- Next:
  1. Install `uv`, `uv sync` in the biobench clone.
  2. **Smoke-test BioCLIP on MPS over the 72 images** — biggest unknown, retire it early.
  3. PCA/UMAP cluster plot colored by stage and by date.
  4. Then `src/biobench/manoomin/` off the fishnet template, with date-grouped splits.

##July 25, 2026 (cont. 2): season-wide re-pull + 115 labels — dataset rebuilt
**Decision: scale DATES, not frames per date.** Labeling more frames from the same 6 dates would have added ~zero information (frames within a date are the same scene an hour apart and share a label). The date is the statistical unit. So the first pass was rebuilt from a season-wide pull.

**TIMEZONE BUG FOUND in the original `data_pull.py`.** Its "08:00-20:00" windows were **UTC**, but Bad River is UTC-5 in summer (CDT) — so it was really pulling **03:00-15:00 local**, and the first two frames of every survey date were shot before sunrise. Confirmed empirically on the existing images: mean brightness 14.9 at 08:00Z and 27.5 at 09:00Z, versus ~130 for daylight frames. That accounts for ~12 unusable dark frames in the old 72 and part of the 49/72 label gap.

**New `data_pull_season.py`** (branch of `data_pull.py`): takes the window in LOCAL time and converts to UTC; walks a continuous date range instead of a fixed list; month-chunked queries; `--per-date N` thinning (N=1 picks the frame nearest 13:00 local, i.e. best light, not the 08:00 frame); resumable downloads; and a **no-auth `--survey` mode** that sizes a pull before committing to it (the metadata query is public; only the JPEGs are auth-walled).

**Survey result, 2025-05-01 .. 2025-09-30, 08:00-18:00 local: 1427 images across 146 dates** (~10/date; 7 days missing to camera gaps).

**Pulled 1 midday frame per date = 146 images, 146 dates, 0 failures.** Effective n went **6 -> 146 (24x)**. Kept to 1/date deliberately; the full 3/date (438) is a later dissertation task for the time-of-day stability component, and `season_prep.py` is built to absorb it with no schema change (new frames inherit their date's split via `date_local` and get `frame_rank > 0`).

**New `season_first_pass/season_prep.py`** — successor to `biobench_prep.py`. Splits **by DATE not by image** (117 labeled / 29 holdout), carries `date_local` / `time_local` / `frame_rank` in the schema, writes the manifest atomically after every label, and **inherited all 6 existing labels automatically** (the new midday frame landed on the exact same file for each original survey date).

**LABELED 115 of 117.** All 7 stages now populated (Submerged went 0 -> 16, bought by the May 1 start): Senescence 41, Emergent Leaf 34, Floating Leaf 32, Flowering 21, Shattering 16, Submerged 16, Seed Producing 14. 65 dates single-label, 41 two-stage, 9 three-stage.

**Phenology validates end to end** — strict order, overlapping transitions, nothing out of sequence across 115 dates:
Submerged (May 02-25) -> Floating Leaf (May 15-Jun 22) -> Emergent Leaf (Jun 10-Jul 22) -> Flowering (Jul 12-Aug 10) -> Seed Producing (Jul 26-Aug 12) -> Shattering (Jul 31-Aug 22) -> Senescence (Aug 07-Sep 30).
This curve is a defensible result on its own, independent of any model.

**Two labels to re-check:** `2025-05-20` (Floating Leaf only, but 05-19 and 05-21 are both Submerged+Floating Leaf) and `2025-08-07` (Seed+Shat+Sen, but 08-06 and 08-08 are Flw+Seed+Shat). Both are inherited from the original 6-date round — likely criteria drift between labeling sessions. The other four inherited labels are consistent with their neighbours.

**Modeling cautions:** September is 28 consecutive Senescence dates, so discriminative signal lives May-Aug and classes are imbalanced (41 vs 14) — use **macro-F1, not accuracy**. And stage is nearly a deterministic function of date, so BioCLIP could score well off water colour / sun angle rather than plant morphology; the time-of-day stability check on the 438 is what would probe that.

- Next (unchanged, now on real data):
  1. Install `uv`, `uv sync` in the biobench clone.
  2. **Smoke-test BioCLIP on MPS** — biggest unknown, retire it first.
  3. PCA/UMAP cluster plot coloured by stage and by date.
  4. Then `src/biobench/manoomin/` off the fishnet template, date-grouped splits.

##July 25, 2026 (cont. 3): BioCLIP running — first embeddings and figures
**Environment is up.** Installed `uv` 0.11.32 (single Rust binary in `~/.local/bin`, touches no Python). `uv sync` in the biobench clone built a `.venv` with **Python 3.14.6, torch 2.13.0, open_clip 3.3.0**, `biobench` importable, **MPS available**. The system 3.11 stack is completely untouched — `data_pull.py` etc. still run on it exactly as before. Note: uv resolved to torch 2.13.0, which *does* ship 3.14 wheels, so the earlier "3.14 has no torch wheels" worry was specific to the installed torch 2.4.1, not to a fresh resolve. Leaving the system Python alone was still right, for isolation reasons.

**BIOCLIP SMOKE TEST PASSED ON MPS** — the biggest unknown, now retired. Checkpoint `hf-hub:imageomics/bioclip` loaded in 60s, encoded 4 images to 512-dim float32, all finite.

**Full encode: 146 images in 9.7s (0.07 s/img)** -> `season_first_pass/embeddings.npy` (146, 512) + `embeddings_index.csv`. New script `season_first_pass/embed_bioclip.py` (run via `uv run --project ~/VSCode/Repos/biobench python ...`; `--limit N` is the smoke-test mode).

**RESULT — BioCLIP embeddings trace the growing season, with no labels involved.**
- PCA of the L2-normalised embeddings: **PC1 21.9%, PC2 11.9% (33.8% total)**.
- **Spearman vs day-of-year: PC1 rho -0.569 (p=6.5e-14), PC2 rho +0.558 (p=2.4e-13).**
- `fig1_season.png` — points sweep from May (bottom-centre) rightward and up through summer to September (upper-left): a continuous seasonal trajectory.
- `fig2_stages.png` — same projection, 7 small multiples, one per stage. Stages occupy **distinct, contiguous, correctly-ordered** regions of the arc: Submerged bottom-left -> Floating Leaf along the bottom -> Emergent Leaf up the right -> Flowering top-right -> Seed Producing / Shattering upper middle -> Senescence upper-left.

**Figure design choices (deliberate, defensible):** faceted small multiples rather than one colour per stage, because the labels are MULTI-label — a date tagged "Flowering + Seed Producing" has no single colour and would have to be silently truncated to be drawn as one; faceting lets it appear in both panels, which is what the data says. Day-of-year uses a single-hue sequential blue ramp (ordered magnitude), clipped at the step that still clears 2:1 contrast so early-season points stay visible.

**CAVEATS — carry these with the figure:**
1. **The arc is partly the "arch / horseshoe effect"**, a known artifact of PCA on data with one dominant gradient (familiar from ecological ordination). It is evidence that a single strong 1-D gradient dominates; the curvature itself is NOT a second biological axis.
2. **Season and stage are confounded** — stage is nearly a deterministic function of date here, so it is NOT yet shown that BioCLIP responds to plant morphology rather than correlated seasonal cues (water colour, illumination, sun angle, vegetation density). The time-of-day stability check on the 438 is what would probe this.
3. PC1+PC2 are only 33.8% of variance — the 2-D view is a shadow of 512-D.
4. Spearman on individual PCs **understates** the relationship, because the arc is non-monotonic (PC1 rises then falls across the season). Those correlations are a floor, not a ceiling.
5. PCA is fit on all 146 including holdout — legitimate (it uses no labels) but transductive; state it plainly if asked.

**HOW TO PHRASE THE RESULT.** Do NOT say labelling was "preprocessing" — it implies labels fed the layout and invites a circularity objection. They did not: positions were fixed by `model.encode_image()` on pixels alone, and labels were applied afterwards purely as colour. Also avoid "clustered" (no clustering algorithm was run; PCA is dimensionality reduction, and the figure shows a continuous trajectory, not discrete clusters). Defensible wording:
> "Frozen BioCLIP embeddings of 146 midday frames — computed with no labels and no fine-tuning — organize into a continuous trajectory corresponding to the 2025 growing season. When coloured by independently-assigned life-stage labels, the seven stages occupy distinct, contiguous, correctly-ordered regions of that trajectory."

**Not yet claimable:** any accuracy number (nothing trained or evaluated), any quantified separation (no cluster metric), or "BioCLIP detects life stage" (only that stage co-varies with recovered structure).

- Next:
  1. **Leave-one-date-out day-of-year regression on the full 512-d embedding** (~20 min, needs zero extra labels) — converts the figure into one defensible number and avoids both the PCA distortion and the non-monotonicity problem.
  2. Then `src/biobench/manoomin/` off the fishnet template, date-grouped splits, macro-F1 + bootstrap CIs.
  3. Optional: re-check the two odd labels (2025-05-20, 2025-08-07).
  4. Later/dissertation: `--per-date 3` pull (438 imgs) for the time-of-day stability component.
