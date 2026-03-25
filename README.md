# Saurav Test's — GS Mock Tests

Complete General Studies mock test platform for UPSC/SSC/State PSC preparation.

## Features
- 60,894 Questions across 19 subjects
- UPSC IAS (1993-2023), SSC CGL, BPSC, UPPSC, Laxmikant, Arihant NCERT
- Timer with negative marking (+1 / -0.25)
- Question palette (Answered/Review/Skipped)
- Detailed results with accuracy analysis
- Full solutions with explanations
- Dark/Light mode
- Works offline after first load

## How to Deploy on GitHub Pages

1. Create a new GitHub repo (e.g., `gs-tests`)
2. Upload ALL files from this folder:
   - `index.html`
   - `index.json`
   - All `chunk_*.json` files (30 files)
   - `.nojekyll`
3. Go to Settings → Pages → Deploy from branch (main)
4. Your site: `https://yourusername.github.io/gs-tests/`

## File Structure
```
gs-site/
├── index.html       ← Main app (single page)
├── index.json       ← Subject metadata
├── chunk_000.json   ← Question data (3000 per file)
├── chunk_001.json
├── ...
└── chunk_029.json
```
