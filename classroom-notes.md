
## Test: VSCode -> Github

## 2026-07-24: BioBench first-pass prep workflow

Goal: prep a ~72-image dissertation subset for a BioBench first-pass
phenology (life-stage) classification test.

**Life stages of interest (multi-label -- an image can show more than
one at once, e.g. Flowering + Seed Producing):**
- Submerged
- Floating Leaf
- Emergent Leaf
- Flowering
- Seed Producing
- Shattering
- Senescence

**CSV manifest schema:** `original_filename, id, split, life_stage`
- `original_filename` -- kept as-is (preserves the embedded capture date)
- `id` -- new sequential ID (`img_0001`, ...) for clean BioBench-facing references
- `split` -- `labeled` (80%) or `unlabeled` (20%), randomly assigned with a fixed seed for reproducibility
- `life_stage` -- semicolon-separated if multiple stages apply; populated first from existing field-work labels (matched by filename), then filled in manually for whatever's left in the `labeled` split

**Workflow (see organize_photos.py in Manoomin-Collective-Project):**
1. Copy all source images into a flat `images/` folder + build the CSV manifest above.
2. Merge in labels from the existing field-work CSV (matched on filename) wherever available.
3. Randomly split remaining images 80% labeled / 20% unlabeled (seed=42, so it's reproducible if the script is rerun).
4. For any `labeled`-split image still missing a `life_stage`, an interactive step opens the image and prompts for stage(s) by number, saving after each one so progress isn't lost.
5. The 20% `unlabeled` split is intentionally left blank -- held out for BioBench to predict on, to check against later.

**Why this design:** original filenames stay intact for traceability (dates, source device), a separate ID keeps the benchmark-facing manifest clean, and the label column supports the real-world case of multiple concurrent life stages rather than forcing a single category per image.
