# TrialWise: Project History and Decisions

A summary of the full planning conversation (Oct 18 – Nov 11, 2026), so any new session starts with the same context. Newest status is at the end.

---

## 1. The course: Digital Product Development (DPD-26W)

- Teams of 2–4 people (5 allowed if the product is heavily AI/ML). Each team needs business **and** technical roles.
- Format: presentation weeks (10 min talk + 10 min feedback) alternate with workshop weeks. Attendance is mandatory.
- HI-7 students can take technical roles (Frontend / Backend / AI-ML developer). Nouman is the **IT and development lead**.

### Milestones
| Date | Milestone | Tech requirement |
|---|---|---|
| Oct 9 | One-button app | Minimal working app |
| Oct 19 | Team-building deadline | — |
| Oct 23 | Problems & Mission | Cloud provider, architecture, Docker, dependency management, Docker Compose, Dev/Stage/Live environments, CI |
| Oct 30 | Workshop: Solution & Prototyping | — |
| Nov 6 | Solution & Product | **Feature Set 1**: one core feature (not login), agile workflow, backlog |
| **Nov 13** | **Midterm** (gate, every member presents) | Everything so far |
| Dec 11 | Market & Competition | **Feature Set 2**: performance, usability, accessibility metrics, cleaned-up code |
| Dec 18 | Financials | Running costs (hosting, AI usage) |
| Jan 15, 2027 | Dry run | Full demo |
| **Jan 22, 2027** | **Final exam** | Live demo + slides, business plan (annotated slides), GitHub link, zip of the prototype's key files |

The business side also needs customer interviews (10 by Oct 23, 3 of them B2B), a pretotype, personas, market analysis, competition and financials.

---

## 2. Where the idea came from, and how it changed

**Original document ("TrialWise EU", core idea):** a research-style plan with 6 modules: criteria NLP, hybrid retrieval, Synthea synthetic patients, CTIS + ClinicalTrials.gov harmonisation, uncertainty/fairness analysis and compliance docs. It was written like a hackathon or master's thesis, with research questions, ablation studies and F1 scores.

**Critique and the resulting decisions:**
1. **Wrong genre.** The course grades a *startup* (problem, customers, market, money), not research benchmarks → reframed as a product.
2. **Main logic flaw:** "X of 5,000 synthetic (Synthea) patients match this trial" says nothing about real feasibility, so nobody would pay for it → **pivot: compare criteria with real historical trial outcomes** from ClinicalTrials.gov (actual enrolment, `whyStopped` like "slow accrual"). Synthea is kept only for testing.
3. **Scope was far too big** → MVP = criteria analyzer + similar-trial risk check. Login, CTIS, Synthea and ML training were dropped.
4. **Customer access:** big pharma is slow and hard to reach → beachhead is small/mid biotechs and academic trial units (e.g. KKS centres, university hospitals in Regensburg and Munich).
5. **CTIS** (the EU trial registry) has no proper public API as far as we know → it's out of scope.
6. Related personal project: **MedConnect** (connecting patients to trials). TrialWise is the other side of that market: helping *trial planners*.

Useful data sources: ClinicalTrials.gov API v2, the AACT database (all of ClinicalTrials.gov as PostgreSQL), and Bennette et al., JNCI 2016 (eligibility features such as a biopsy requirement predicted low accrual).

---

## 3. Tech setup (built Oct 22)

- A starter repo was generated and tested: FastAPI + React/TS/Vite + PostgreSQL + Docker Compose + GitHub Actions + Codespaces + an Azure VM guide.
- **Criteria analyzer v0 (rule-based)** in `backend/app/services/extractor.py`:
  - Splits text into Inclusion/Exclusion sections (text without headers counts as inclusion) and splits bullets/lines.
  - Rules: age minimum, age range, ECOG, lab thresholds (hemoglobin, platelets, creatinine, bilirubin, ANC, ALT, AST, eGFR), pregnancy/breastfeeding.
  - Every criterion keeps `span` = exact character positions in the input (tested).
  - Anything else becomes `manual_review`.
  - Planned next: an LLM-based extractor compared against this baseline.
- **Bug fixed during the build:** a dataclass attribute named `field` shadowed `dataclasses.field` → it's now imported as `dc_field`.
- FastAPI uses the modern `Annotated` dependency style (`SessionDep`).
- Tests: 12 passing (pytest with SQLite; the ClinicalTrials.gov call is mocked).
- Frontend: a "Check system" button (the one-button health check) plus an analyzer page with a results table. API calls use relative `/api` (Vite proxy in Dev, nginx in Live), so there are no CORS problems.

### Problems found and how they were solved
| Problem | Cause | Fix |
|---|---|---|
| Codespace opened in "recovery mode" | devcontainer used extra features (python/node/uv) that failed to build | Switched to `mcr.microsoft.com/devcontainers/universal:2` (has Docker, Python and Node) and removed the features. **Check that this fix is pushed.** |
| HTTP 401 on Codespaces port 5173 | Ports are private by default (and nothing was running in recovery mode) | Open via the Ports tab globe icon in the same browser, or set the port to Public to share |
| localhost:5173 not working, no Docker images | `docker compose up --build` never ran successfully (Docker Desktop probably not running / WSL) | Checklist: `docker version` must show Server; run compose in the repo folder; wait for the "VITE ready" line. **Status: not confirmed yet.** |
| Possible Windows issue | Hot reload doesn't detect changes on Windows drives inside Docker | If needed: Vite `server.watch.usePolling: true` and `WATCHFILES_FORCE_POLLING=true` for the backend |

- CI status: **all 3 jobs green** (Backend lint & tests, Frontend build, Docker build).
- Live (Azure VM in Germany West Central): planned and documented in `deploy/azure-vm.md`, not yet confirmed as deployed.

---

## 4. Business side (pitch deck finished Nov 10)

A 15-slide PowerPoint was made: "TrialWise_Business_Pitch.pptx".

**Problem stats used** (with sources):
- 18% of cancer trials closed for low accrual (Bennette et al., JNCI 2016, 787 trials)
- 76% of protocols need at least one substantial amendment (Tufts CSDD 2024)
- About $40k per day in direct cost of delay, and about $800k per day in lost sales (Tufts CSDD 2024)
- Median amendment cost: $141k for Phase II, $535k for Phase III (Tufts)

**Customer segments:** big pharma (later), CROs (partner channel), **small/mid biotechs + academic trial units (beachhead)**, and patients (users, not payers).

**Six business models scored** (weights: willingness to pay 25%, time to first revenue 20%, feasibility for the team 20%, scalability 20%, hard to copy 15%):
| Option | Score |
|---|---|
| B Pay per protocol | **3.90** |
| A Team subscription | 3.60 |
| F Done-for-you review (service) | 3.30 |
| C Enterprise / API | 3.10 |
| E Data & insights | 2.65 |
| D Success fee per enrolled patient | 2.60 |

**Chosen model: a hybrid of B and A.**
- Explorer €0 (3 analyses/month)
- Protocol Check €490 per protocol
- Team €1,490/month (core revenue)
- Enterprise from €40k/year
- Academic trial units get 50% off

F is used as the pilot tactic, C as a Year-3 upsell, and D as a long-term vision.

**Market:**
- Global market for AI trial-feasibility tools: about $3.55B by 2029
- Our serviceable EU market: about €12M/year (about 2,400 EU trial applications per year × an assumed €5k per trial)
- Year-3 target: about €0.93M

**Financials (illustrative):**
- Revenue: €68k / €357k / €933k
- Costs: €143k / €415k / €700k
- Break-even in Year 3; funding need about €135k (EXIST grant + pre-seed)

**Learnings (reflection slide):**
- The AI pipeline is not the product: buyers pay to avoid delays.
- Synthetic patients don't sell, so we use real trial history.
- Start with small biotechs, not pharma.
- Success fees need patient data and GDPR handling, so they're dropped for now.
- Use a hybrid pricing model.
- Decide who pays before deciding what to build.

**Open points:** add real interview quotes to the learnings slide; add team names; run pricing interviews (Van Westendorp) with about 10 potential customers.

---

## 5. UI/UX direction (design prompt written Nov 11)

The full spec is in `docs/design-prompt.md`. Key points:
- **"Modern Classic":**
  - Classic for reading and reports: Source Serif 4 headings, journal-style layout, numbered sections, footnote-style sources, an ink-and-paper palette.
  - Modern for doing: Inter for UI text, split panes, a Ctrl+K command palette, dark mode.
  - **Serif type never appears in controls.**
- Palette (contrast-checked for WCAG AA): paper `#FAFAF7`, ink `#1B2A33`, primary `#0B3C49`, action `#0E7C7B`, risk `#B23A1F` (text) / `#E8613F` (graphics), review `#7A5200`.
- Status = colour + icon + label + underline style (Structured ✓ / Risk ⚠ / Needs review ? / Confirmed by you).
- Core screen: **analysis results split view** with two-way linking between text spans and criteria rows, inline confirmation of "needs review" items, and a "Why?" popover.
- Risk check screen: a verdict written like a journal abstract, risk flags with NCT evidence chips, evidence strength (Strong/Some/Weak), charts with "View as table", and a limitations panel.
- Planned stack: Tailwind CSS v4 + shadcn/ui + Lucide + Recharts. Not-yet-built features use mocks in `src/mocks/` behind a `USE_MOCKS` flag and are tagged "Sample data".
- Accessibility: WCAG 2.2 AA (24px targets, focus not obscured, no colour-only status, keyboard linking, reduced motion).

---

## 6. Next steps (as of Nov 11, 2026)
1. Confirm local Docker runs (`docker compose up --build`) and that the Codespaces fix is pushed.
2. Prepare the **midterm (Nov 13)**: everyone presents. Tech part = architecture, environments, CI, Feature Set 1 demo (criteria analyzer).
3. Build the UI prototype from `docs/design-prompt.md`, starting with the analysis results screen.
4. Feature Set 2 (Dec 11): similar-trial risk check using ClinicalTrials.gov (`whyStopped`, enrolment) + metrics (Lighthouse performance/accessibility, a SUS usability test with 5 people).
5. Optional: an LLM extractor compared with the rule-based baseline; Azure Live deployment.

---

## 7. Status check (Dec 11, 2026)
- The Codespaces fix is pushed (commit "Fix Codespace", Oct 22): `.devcontainer` uses `universal:2`. ✅
- No code changes were pushed after Oct 22, so the UI prototype from `docs/design-prompt.md` and the similar-trial risk check are **not in the repo yet**.
- Project context files (`CLAUDE.md`, this file, `docs/design-prompt.md`) were added to the repo on Dec 11.
- Remaining deadlines: Feature Set 2 (Dec 11), Financials (Dec 18), dry run (Jan 15, 2027), final exam (Jan 22, 2027).
