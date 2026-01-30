# Experimental Physics Handbook – Contributing Guide

This repository contains a shared handbook of practical experimental
techniques.
It is meant to be a **living document**, improved continuously by its
users.

Contributions of all sizes are welcome: from fixing a typo to adding a
full new technique.

This file explains *how* to contribute in a simple and safe way.

---

## What to Contribute

You are encouraged to contribute if you:
- develop a useful experimental procedure,
- discover a good practice or rule of thumb,
- encounter a common mistake worth documenting,
- improve clarity, structure, or formatting,
- add references, figures, or examples.

Contributions do **not** need to be perfect or exhaustive.
Rough but correct notes are better than undocumented knowledge.

---

## Repository Structure (Quick Overview)

- `src/`  
  LaTeX source files (one file per topic or technique).

- `figures/`  
  Figures, diagrams, and illustrations (PDF preferred for LaTeX).

- `auxil/`  
  LaTeX helpers, macros, styles (do not edit unless needed).

- `out/`  
  Compiled PDFs and temporary build files (usually not committed).

If unsure where something goes, place it in `src/` and let others refine
the structure later.

---

## Recommended Workflow (Beginner-Friendly)

### 1. Create a Branch
Always work on a separate branch:
```bash
git checkout -b add-technique-lockin
```

Use a short, descriptive name for the branch.

### 2. Make Small, Focused Commits

Typically, one commit per logical change:
```bash
git add src/lockin_amplifier.tex
git commit -m "Add section on lock-in amplifier usage"
```

Keep commit messages clear and concise.

### 3. Compile and Test Locally

Before pushing changes, compile the document locally to check for errors:
```bash
latexmk -pdf src/main.tex
```

Fix any compilation errors or warnings.

### 4. Push Your Branch

Push your branch to the remote repository:
```bash
git push origin add-technique-lockin
```

### 5. Open a Pull Request
Open a pull request (PR) on GitHub from your branch to the `main` branch.
Describe your changes clearly in the PR description.
Request reviews from relevant contributors.

--
## Writing Guidelines

- Use clear, concise language (e.g., "Alignment is sensitive to thermal drift; wait 10–15 minutes before fine-tuning" is better than "Make sure to wait a while because things might change").
- Structure content with sections and subsections,
- Name files descriptively (e.g., `lockin_amplifier.tex` for lock-in amplifier techniques),
- Include examples, diagrams, and references where appropriate (use paint, draw.io, Inkscape, etc. for figures, preferably in vector format like PDF or SVG),
- Follow existing formatting and style conventions in the document,
- Cite sources properly,