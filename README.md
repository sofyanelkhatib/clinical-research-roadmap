# Clinical Research Roadmap

A single-page, interactive guide that teaches physicians how to take a clinical observation to a published paper — case report or original research — stage by stage, with a confirmed AI platform named at every step.

**[View the live app →](https://YOUR-USERNAME.github.io/clinical-research-roadmap/)**
*(update this link once GitHub Pages is enabled — see below)*

## What it covers

Seven stages, from hypothesis to journal submission:

1. **Hypothesis / Research Question Formulation** — PICO framing, feasibility check, question vs. hypothesis
2. **Literature Search & Gap Analysis** — search strategy, snowballing, the written gap statement
3. **Reference & Citation Management** — a continuous track, not a discrete stage, running from Step 2 through submission
4. **Statistical / Data Analysis** — study design, test selection, reporting discipline (skipped for case reports)
5. **Drafting the Manuscript** — section-by-section construction, IMRaD / CARE / STROBE structure
6. **Language Polishing & Editing** — consistency, tense, voice, flow
7. **Journal Submission Readiness & Compliance** — journal selection, required documents, peer review

The page includes:

- A **paper-type switch** (case report vs. original research/review) that reshapes the roadmap and correctly skips the statistics stage for case reports
- A **sticky navigation rail** with scroll-spy and a visual marker for the continuous reference-management track
- **Interactive checklists** for each stage
- A **statistical test picker** that recommends the right test for your comparison type
- A **journal AI-disclosure policy summary** (Elsevier, Springer Nature, Wiley, Taylor & Francis, SAGE, Science/AAAS, COPE)
- A **resources section** linking official guidelines (STROBE, CONSORT, CARE, PRISMA, PROSPERO, ICMJE) and the AI/software platforms referenced throughout

## Scope note

This is a content and methodology roadmap paired with a specific, confirmed AI-tool workflow (Claude, Elicit, Consensus, Zotero, Paperpal, Trinka, Julius AI, Semantic Scholar, ResearchRabbit). It does not cover every possible tool — the platform choices reflect one team's tested workflow, not an exhaustive market survey.

## Running locally

No build step. Clone and open `index.html` in a browser, or serve it:

```bash
git clone https://github.com/YOUR-USERNAME/clinical-research-roadmap.git
cd clinical-research-roadmap
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying to GitHub Pages

1. Push this repo to GitHub (see commands below).
2. In the repo, go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save. The page will be live at `https://YOUR-USERNAME.github.io/clinical-research-roadmap/` within a minute or two.

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

Educational resource only. Not a substitute for institutional research-methods training, a biostatistician, or your target journal's own instructions for authors. Always verify current guideline versions (STROBE, CONSORT, CARE, PRISMA, ICMJE) and your specific journal's AI-disclosure policy before submission.
