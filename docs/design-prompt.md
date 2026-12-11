# TrialWise: UI/UX Design Prompt

> **How to use:** copy everything below the line into your design or prototyping tool (Claude, v0, Lovable, Figma Make, Bolt…). It works best in one go. If the tool has a size limit, paste sections 1–6 first, then ask for screens one at a time from section 7.

---

## 1. Your role and the task

You are a senior product designer and front-end engineer who has built B2B tools for clinical research. Design and build a **high-fidelity, clickable prototype** of **TrialWise**, a web app that helps clinical trial teams find risky eligibility criteria **before** a trial protocol is submitted.

The visual style is **"Modern Classic"**: the calm authority of a well-typeset medical journal combined with the speed and clarity of a modern SaaS tool. It must feel trustworthy enough for a clinical operations lead to show in a steering committee meeting, and fast enough that a busy study coordinator enjoys using it every day.

Build real, working React components (not static images). Use realistic sample data. Every screen must handle loading, empty and error states.

---

## 2. Product context

**The problem.** Many clinical trials struggle to recruit enough patients. About 18% of cancer trials in one large study closed because too few patients enrolled, and about 76% of protocols need at least one substantial amendment. Eligibility criteria (who may join a trial) are a major cause. They are usually written before anyone checks how trials with similar criteria actually recruited.

**What TrialWise does:**
1. **Paste** the inclusion and exclusion criteria from a draft protocol.
2. **Structure:** the system turns each criterion into structured data (e.g. age ≥ 18 years, ECOG 0–1, hemoglobin ≥ 9 g/dL). Every result is linked to the exact sentence it came from. Anything unclear is marked **"Needs review"** and is never guessed.
3. **Compare:** TrialWise finds similar past trials on ClinicalTrials.gov and shows which recruited well and which stopped for low accrual. It then flags risky criteria with an explanation and evidence.

**What it is NOT:** it makes no decisions about individual patients, gives no medical advice and makes no guaranteed predictions. It is **decision support for trial planning**. The UI must make this clear without sounding defensive.

**Business model (shows up in the UI):**
| Plan | Price | Includes |
|---|---|---|
| Explorer | €0 | 3 analyses/month, criteria structuring |
| Protocol Check | €490 per protocol | Full risk report, similar-trial benchmark, PDF export |
| Team | €1,490/month | Unlimited protocols, 5 seats, history & version compare, priority support |
| Enterprise | from €40k/year | API, SSO, custom data sources, SLA |
Academic trial units get 50% off.

**Market:** EU first (Germany as the starting market). English UI at launch, built to add German.

---

## 3. Users

### Persona 1: Dr. Lena Hoffmann (primary)
- Clinical Operations Lead at a 40-person biotech in Munich, planning a Phase II lung cancer trial.
- **Goal:** find recruitment risks early and justify criteria changes to her steering committee with evidence.
- **Frustrations:** feasibility studies from big vendors are slow and expensive; AI tools give answers without sources.
- **Needs:** a clear verdict in under a minute, evidence she can click through, and a clean PDF report.
- **Tech comfort:** high, but very little time.

### Persona 2: Markus Weber (primary)
- Study coordinator at a university hospital clinical trial centre.
- **Goal:** check whether investigator-initiated trials are feasible before submission.
- **Frustrations:** small budget, manual searching on ClinicalTrials.gov, copy-pasting into Excel.
- **Needs:** fast search, exportable tables, German-friendly formats (dates DD.MM.YYYY).
- **Tech comfort:** medium. English is his second language, so use plain words.

### Persona 3: Aisha Rahman (secondary, power user)
- Feasibility analyst at a CRO (a company that runs trials for sponsors).
- **Needs:** dense tables, keyboard shortcuts, filters, bulk export (CSV/JSON) and comparing protocol versions.

### Key user journeys (design all of them)
1. **First-time "aha":** sign up → "Try with a sample protocol" → structured results in under 60 seconds → sees one risk flag with evidence.
2. **Real work:** paste own criteria → review the "Needs review" items and confirm or correct them → run the risk check → export a PDF for a meeting.
3. **Returning user:** dashboard → open last analysis → edit criteria → compare version 1 vs version 2 → see the risk change.
4. **Exploration:** search past trials by condition and status → open a trial → copy its criteria into a new analysis.

---

## 4. Design direction: "Modern Classic"

### The idea
- **Classic** = medical-journal credibility: serif headings, hairline rules, generous margins, numbered sections like a protocol (1, 1.1, 1.2), footnote-style source references, a calm ink-and-paper palette, small-caps labels.
- **Modern** = SaaS speed: clean sans-serif UI text, rounded cards, split panes, a command palette (⌘K / Ctrl+K), instant feedback, subtle motion, dark mode.
- **Rule of thumb:** classic for **reading and reporting** (headings, reports, explanations). Modern for **doing** (navigation, buttons, forms, tables). Serif type never appears in buttons, inputs, table cells or navigation.

### Design principles
1. **Evidence before verdict.** Every flag, number and claim has a visible source one click away. No black boxes.
2. **Honest uncertainty.** Show "Needs review" and "Not enough similar trials" states proudly. Never fake confidence.
3. **Calm, not alarming.** Risk is shown clearly but without red-alert panic. Use one accent colour for risk, used sparingly.
4. **Progressive disclosure.** Summary first, details on demand. Experts can expand everything; beginners are never overwhelmed.
5. **Keyboard-first and accessible.** Everything works without a mouse.
6. **The document is the hero.** The protocol text and its highlights are central, not hidden in a modal.

### Do
- Lots of white space. Max line length about 70 characters for reading text.
- Hairline 1px dividers instead of heavy boxes.
- Tabular (monospaced) numbers in tables and stats.
- Direct labels on charts instead of legends where possible.

### Don't
- No gradients, glassmorphism, neon, 3D charts or stock photos of doctors.
- No coloured stripes along the edges of cards, and no thick accent bars.
- No robot or "AI magic ✨" imagery. Say "automated analysis", not "AI predicts".
- No pie charts with more than 3 slices.
- Never use colour alone to show status.

---

## 5. Visual system (design tokens)

### 5.1 Colour: light mode (default)
All text pairs below have been checked against WCAG AA (contrast ratio in brackets).

| Token | Hex | Use |
|---|---|---|
| `--paper` | `#FAFAF7` | App background (warm off-white "paper") |
| `--surface` | `#FFFFFF` | Cards, panels, tables |
| `--ink` | `#1B2A33` | Main text (14.1:1 on paper) |
| `--ink-muted` | `#4F5F68` | Secondary text, captions (6.3:1) |
| `--rule` | `#E3E6E3` | Hairline dividers (decorative only) |
| `--border-input` | `#7D8C93` | Input and checkbox borders (3.5:1, meets non-text 3:1) |
| `--primary` | `#0B3C49` | Deep teal: headers, sidebar, primary emphasis (white text 12:1) |
| `--action` | `#0E7C7B` | Teal: primary buttons, links, focus ring (white text 5.0:1) |
| `--structured-fg` / `-bg` | `#0B6B6A` / `#E0F0EE` | "Structured ✓" status (5.4:1) |
| `--risk-fg` / `-bg` | `#B23A1F` / `#FBE6DF` | "Risk ⚠" status (5.0:1). Text-safe coral |
| `--risk-graphic` | `#E8613F` | Coral for charts, dots and icons only, never for text (3.4:1) |
| `--review-fg` / `-bg` | `#7A5200` / `#FDF1D6` | "Needs review ?" status (6.2:1) |
| `--neutral-fg` / `-bg` | `#4F5F68` / `#EEF2F2` | Neutral and informational tags |

### 5.2 Colour: dark mode
| Token | Hex |
|---|---|
| `--paper` | `#0F1A1F` |
| `--surface` | `#16242B` |
| `--ink` | `#E6EDEF` (14.9:1) |
| `--ink-muted` | `#9FB0B7` (7.1:1 on surface) |
| `--action` | `#5CC2BC` |
| `--risk` | `#F08A6E` |
| `--review` | `#F2C060` |
| `--rule` | `#26363E` |
Status backgrounds in dark mode: the same hue at about 15% opacity on the surface colour.

### 5.3 Status system (used everywhere: highlights, tables, badges, charts)
| Status | Colour | Icon | Label | Highlight style in text |
|---|---|---|---|---|
| Structured | teal | ✓ check-circle | "Structured" | solid 2px underline |
| Risk | coral | ⚠ triangle | "Risk" | wavy underline + light tint background |
| Needs review | amber | ? help-circle | "Needs review" | dotted underline |
| Confirmed by you | ink | ✓ user-check | "Confirmed" | solid underline + small person icon |
Colour, icon, label and underline style **always** appear together, so the status is readable for colour-blind users and in grayscale prints.

### 5.4 Typography (all free Google Fonts)
- **Headings and report text:** `Source Serif 4` (serif, classic, highly readable on screen). Weights 600/700. Optical sizing on.
- **UI text:** `Inter` (sans-serif). Weights 400/500/600. Turn on tabular numbers (`font-feature-settings: "tnum"`) in tables and stats.
- **Codes and IDs** (NCT numbers, JSON): `IBM Plex Mono`, 400.
- **Labels:** Inter 600, 12px, uppercase, letter-spacing 0.06em (the "small caps" classic touch).

| Style | Font | Size / line height |
|---|---|---|
| Display (landing hero) | Source Serif 4 700 | 56/64 |
| H1 page title | Source Serif 4 600 | 32/40 |
| H2 section | Source Serif 4 600 | 24/32 |
| H3 card title | Inter 600 | 18/26 |
| Body | Inter 400 | 15/24 |
| Reading text (protocol, explanations) | Source Serif 4 400 | 17/28 |
| Small / caption | Inter 400 | 13/20 |
| Label | Inter 600 caps | 12/16 |
Minimum text size: 13px. Body text never below 15px.

### 5.5 Layout, spacing and shapes
- **Spacing:** 4px base unit; use 4, 8, 12, 16, 24, 32, 48, 64.
- **Grid:** 12 columns, 24px gutters, max content width 1280px. The protocol reading column is max 720px.
- **Radius:** 6px for inputs and buttons, 10px for cards, 999px for badges.
- **Elevation:** mostly flat with 1px borders. Only overlays (menus, drawers, dialogs) get a soft shadow (`0 8px 24px rgba(11,60,73,0.12)`).
- **Icons:** Lucide icons, 1.5px stroke, 16/20px. Status icons always sit beside a text label.

### 5.6 Data visualisation
- Charts with Recharts. Colours: teal = recruited well, coral = stopped for low accrual, slate = other/unknown.
- Always label axes and units. Direct data labels on bars. No 3D, no gradients.
- Every chart has a one-sentence takeaway above it, written as a heading (e.g. "4 of 12 similar trials stopped early for low accrual").
- Every chart gets a "View as table" toggle (for accessibility and power users).
- Show the sample size (n = 12 trials) on every chart.

### 5.7 Motion
- 150–200ms ease-out for hovers, expanding and collapsing.
- When the analysis finishes, criteria rows appear with a quick 30ms stagger.
- Respect `prefers-reduced-motion`: turn off all non-essential animation.

---

## 6. Information architecture

**Public:** Landing page · Pricing · Sign in

**App (logged in): left sidebar, collapsible**
1. **Dashboard**
2. **New analysis** (primary button, always visible at the top of the sidebar)
3. **Analyses** (history list)
4. **Trial explorer** (search ClinicalTrials.gov)
5. **Reports** (exported PDFs)
6. Bottom of sidebar: **Help** · **Settings** · plan badge ("Explorer · 2 of 3 analyses left")

**Top bar:** workspace name · global search / command palette (Ctrl+K) · system status dot · dark mode toggle · avatar menu.

**Breadcrumbs** on deep pages: Analyses › NSCLC Phase II draft › v2.

---

## 7. Screens to design (in this order)

### 7.1 Landing page (public, the most "classic" screen)
- **Hero:** big Source Serif headline: *"Design trials patients can actually join."* Subline: *"TrialWise checks your eligibility criteria against real trial history, with a source for every finding."* Primary button "Try with a sample protocol" and secondary "See pricing".
- **Hero visual:** a live-looking mini mock of the results screen. Protocol text with coloured underlines on the left, a risk card on the right. No stock photos.
- **Problem section** in a journal-style layout: three large serif numbers (18%, 76%, $40k/day) with short captions and **footnote-style superscript source numbers** (¹ ² ³) linking to a sources list at the bottom.
- **How it works:** 3 numbered steps (Paste → Structure → Compare) with small line illustrations.
- **Trust section:** "Every finding has a source" · "Unclear items are flagged, never guessed" · "Hosted in the EU, GDPR by design" · "Your protocols are never used to train models".
- **Pricing preview:** the 4 plan cards; Team highlighted as "Most popular".
- **Footer:** Impressum, Datenschutz (privacy), contact. These are required in Germany.

### 7.2 Sign in / Sign up
- Email magic link or passkey. **No CAPTCHA puzzles or memory tests** (WCAG 2.2, accessible authentication).
- Password managers and pasting must work.
- Short, friendly copy. Show plan and price clearly at sign-up; no surprises.

### 7.3 Dashboard
- Greeting in serif: "Good morning, Lena".
- **Quick start card:** "Start a new analysis" with paste box shortcut + "Use sample protocol".
- **Recent analyses table:** title, condition, phase, last edited, status summary as mini badges (12 ✓ · 2 ⚠ · 3 ?), and a small risk level ("Low / Moderate / High" with icon and label).
- **Usage card:** analyses used this month as a progress bar, with an upgrade link (helpful, not pushy).
- **"What's new / tips"** card in a journal-note style.
- **Empty state for new users:** a friendly illustration-free layout with 3 steps and the sample protocol button.

### 7.4 New analysis (input)
- Page title "New analysis". Fields: **Title** (required), **Condition** (autocomplete, e.g. "Non-small cell lung cancer"), **Phase** (segmented control: I / II / III / IV), **Countries** (multi-select, default Germany).
- **Large text area** for criteria, in Source Serif 17px so it feels like editing a document. It shows a live character count. A helper line reads: *"Paste the inclusion and exclusion criteria. Headings like 'Inclusion Criteria:' help us split them."*
- Buttons: "Load sample protocol" · "Clear" · primary **"Analyze criteria"** (disabled until there are at least 5 characters, with a tooltip explaining why).
- **Privacy note** under the button: lock icon + "Your text stays private in your workspace."
- Upload PDF/DOCX: show as "Coming soon" (disabled, with a tooltip).
- Keyboard: Ctrl+Enter runs the analysis.

### 7.5 Analysis results (the core screen, design it with the most care)
**Header:**
- Serif title + editable name, breadcrumb, version selector (v1, v2), condition and phase tags.
- **Summary strip:** 4 stat blocks in tabular numbers: Total criteria · Structured ✓ · Needs review ? · Risks ⚠. Each block is clickable and filters the list.
- Actions: "Run risk check" (primary), "Export" (PDF / CSV / JSON), "Share".

**Body: a two-pane split view (resizable; also keyboard-resizable with arrow keys):**
- **Left pane, "Protocol text":** the original text in Source Serif, with every criterion highlighted using the status underline styles (5.3). Inclusion and exclusion sections get small-caps section labels. Line numbers in the margin, the classic document touch.
- **Right pane, "Structured criteria":** grouped lists (Inclusion / Exclusion). Each criterion is a compact card or row with: status badge · field (e.g. "Age") · rule in readable form (`≥ 18 years`) · original sentence (truncated, expandable) · a "Show in text" link.
- **Two-way linking:** hovering or focusing a row highlights the matching text span on the left, and clicking a span scrolls to and focuses its row. This must work with the keyboard (Tab / Enter) and announce itself to screen readers.
- **"Needs review" items:** an inline mini-form to confirm or correct the field, operator, value and unit, with "Confirm" and "Not a criterion" actions. Once confirmed, the status becomes "Confirmed by you" and the left highlight updates. This is the human-in-the-loop moment, so make it feel satisfying.
- **Filter bar** above the list: All · Structured · Needs review · Risks · Inclusion · Exclusion, plus a text search.
- **"Why?" popover** on each row: which rule matched (e.g. "Age rule"), the method ("Rule-based extraction v0"), and a link to "How TrialWise reads criteria".

**Footer note** (muted): *"TrialWise supports trial planning. It does not assess individual patients."*

### 7.6 Risk check (similar trials and recruitment risk)
- Opened from "Run risk check" as its own tab on the analysis ("Criteria" | "Risk check" | "History").
- **Top verdict card**, written like a journal abstract, in serif: *"Moderate recruitment risk. 2 criteria are linked to low accrual in similar trials."* Includes the risk level with icon and label, the number of similar trials (n), and the date the data was retrieved.
- **Risk flags list:** each flag shows the criterion, a plain-English explanation (e.g. *"Trials requiring a fresh tumour biopsy stopped for low accrual more often: 3 of 5 vs 1 of 7 without it."*), the evidence as clickable NCT chips (IBM Plex Mono) that open a trial drawer, and a strength-of-evidence indicator (Strong / Some / Weak, based on sample size, shown with dots and a label, never a fake percentage).
- **Charts:** (1) bar chart of similar trials by outcome (completed / stopped for low accrual / other); (2) planned vs actual enrolment per trial (dot plot). Each has a takeaway heading and "View as table".
- **Similar trials table:** NCT ID · title · phase · status · enrolment (actual/planned) · why stopped · similarity (High/Medium/Low with label) · link to ClinicalTrials.gov (external-link icon, opens in a new tab).
- **Limitations panel** (collapsible, open the first time): data source, date, what "similar" means, small-sample warning. Honest and short.
- **Not-enough-data state:** "We found only 2 similar trials. That's too few for a reliable signal. Try broadening the condition." Show this as a helpful message, not an error.
- **Feedback:** on each flag, "Was this helpful?" with specific reasons: "Wrong trials matched" · "Explanation unclear" · "Missing evidence". Not just a thumbs-down.

### 7.7 Trial explorer
- A search bar with filters: condition, status (Recruiting, Completed, Terminated…), phase, country, start-year range.
- **Results table** (dense, sortable, sticky header): NCT ID · title · status badge · phase · enrolment · why stopped · start date. Show 25 rows per page, plus a "Load more" button.
- **Row click** opens a **right-side drawer**: the trial summary, its eligibility criteria in serif, and the button "Analyze these criteria" (sends the text into a new analysis, with no retyping, per WCAG redundant entry).
- Saved searches.
- An error state for when ClinicalTrials.gov is unreachable: "ClinicalTrials.gov isn't responding right now. Your analyses are safe. Retry", with automatic retry info.

### 7.8 Report view and PDF export (the most "classic" in-app screen)
- Looks like a journal article or regulatory document: serif throughout, A4 proportions, numbered sections (1 Summary, 2 Criteria overview, 3 Risk findings, 4 Similar trials, 5 Methods & limitations, 6 Sources), footnote-style references, page numbers, and the date and analysis version in the footer.
- The cover block shows the title, condition, phase, the date (DD.MM.YYYY), "Prepared with TrialWise", and the workspace name.
- Print-friendly: grayscale-safe (status shown by icons and labels, not colour only).
- A "Preview → Download PDF" flow.

### 7.9 Pricing and plan (in-app)
- The 4 plan cards, with the current plan marked. A monthly/yearly toggle (show yearly as 2 months free).
- Academic discount note with a "Verify academic status" link.
- An FAQ accordion (cancellation, data privacy, invoices with VAT).

### 7.10 Settings
- Profile · Workspace & members (Team plan: 5 seats, invite by email, roles Admin/Member/Viewer) · Preferences (language EN/DE, date format, dark mode, reduced motion) · Data & privacy (export all data, delete workspace, data stays in EU) · API keys (Enterprise, shown as locked with an upgrade hint).

### 7.11 System status (small but important)
- A status dot in the top bar opens a popover with the API, database and ClinicalTrials.gov connection states, each with an icon and label. This connects to the `/api/health` endpoint.

---

## 8. Explainability and trust patterns (apply across all screens)
1. **Inline evidence chips:** every claim has a small source chip (NCT ID or "Rule: age"). If there are several sources, show "+3".
2. **Hover/focus preview:** a chip shows the trial title, status and the relevant excerpt without leaving the page.
3. **Full source list:** a "Sources" tab or section on every analysis and report.
4. **Evidence-strength cues:** Strong / Some / Weak, based on the number of trials, shown with dots and a label.
5. **Specific feedback options** instead of thumbs-down only.
6. **Method transparency:** a "How this was calculated" link everywhere a number appears.
7. **Never claim certainty:** use "linked to", "in similar trials", "based on n trials", never "will fail" or "predicts".
8. **The human stays in control:** users can override any structured value, and overrides are visibly marked.

---

## 9. States and edge cases (design every one)
- **Loading:** skeleton screens shaped like the real content. For analysis, a progress message sequence: "Splitting sections… Structuring criteria… Done". Use `aria-live` to announce "Analysis complete: 17 criteria found."
- **Empty:** no analyses yet, no search results (with suggestions), no risks found ("No risk flags. That's good news, but check the limitations").
- **Errors:** API down, ClinicalTrials.gov unreachable, text too short or too long (limit 50,000 characters), network offline. Always say what happened, whether data is safe, and what to do next.
- **Edge cases:** criteria without headings (treated as inclusion, with a notice); a 120-criterion protocol (virtualised list, the summary stays sticky); very long single criteria; mixed languages; special characters (≥, ≤, µ, ×10⁹/L) must render correctly.
- **Plan limits:** after the 3rd free analysis, a friendly modal explains the options. Previous results are never locked away.

---

## 10. Accessibility (WCAG 2.2 AA, a hard requirement)
- Text contrast ≥ 4.5:1 and UI components ≥ 3:1 (the palette above is pre-checked).
- **Never colour alone:** status = colour + icon + label + underline style.
- **Target size** ≥ 24×24px (WCAG 2.5.8); aim for 40px on primary buttons.
- **Visible focus:** a 3px `--action` focus ring with a 2px offset on every interactive element.
- **Focus not obscured** (2.4.11): use `scroll-padding-top` equal to the sticky header height so focused items are never hidden behind it.
- **Dragging alternatives** (2.5.7): the resizable split pane also works with buttons or the keyboard.
- **Consistent help** (3.2.6): Help is in the same place on every page.
- **Redundant entry** (3.3.7): never make users retype data (e.g. "Analyze these criteria" carries the text over).
- **Accessible authentication** (3.3.8): magic link or passkey, and pasting into fields is allowed.
- Full keyboard navigation: logical tab order, skip link, Esc closes overlays, arrow keys in tables and lists. A shortcuts help screen on "?".
- Screen readers: semantic HTML landmarks, labelled form fields, tables with proper headers, highlights announced as "Risk: Fresh tumour biopsy required".
- Respect `prefers-reduced-motion` and `prefers-color-scheme`. Support 200% zoom without horizontal scrolling on reading pages.

---

## 11. Content and microcopy
- **Tone:** calm, precise, friendly and expert. Short sentences. No hype, no exclamation marks in system messages.
- **Plain words:** "criteria", "similar trials", "stopped early because too few patients joined" (and also show the term "low accrual" once with a tooltip).
- **Glossary tooltips** for ECOG, accrual, NCT ID, inclusion/exclusion, Phase I–IV.
- **Example messages:**
  - Success: "Analysis complete. 17 criteria found, 3 need your review."
  - Review prompt: "We couldn't read this one safely. Can you confirm it?"
  - Error: "ClinicalTrials.gov isn't responding. Your work is saved. We'll retry in 30 seconds."
- **Numbers:** tabular figures, thin spaces in thousands, units always shown (years, g/dL, ×10⁹/L).
- **i18n:** all strings in a translation file. Allow 30% extra width for German text. Date and decimal formats change with the locale.

---

## 12. Responsive behaviour
- **Desktop first (1440px):** full split view.
- **Laptop (1280px):** the sidebar collapses to icons.
- **Tablet (768–1024px):** the split view becomes tabs ("Text" / "Criteria"), and highlight linking still works.
- **Mobile (390px):** read-only. Dashboard, analysis summary, risk verdict and reports are readable; editing shows "Best on a larger screen". There is no horizontal page scrolling; tables become stacked cards.

---

## 13. Technical constraints (match the existing project)
- **Stack:** React 19 + TypeScript + Vite. Styling with **Tailwind CSS v4** and **shadcn/ui** (built on accessible Radix primitives). Icons from **Lucide**. Charts with **Recharts**. Define all design tokens from section 5 as CSS variables and map them into Tailwind.
- **API (already exists; all calls are relative to `/api`):**
  - `GET /api/health` → `{ status: "ok"|"degraded", database: "connected"|"unreachable", environment: string }`
  - `POST /api/criteria/analyze` with body `{ text: string, title?: string, save?: boolean }` → 
    ```json
    {
      "method": "rule_based_v0",
      "analysis_id": 12,
      "summary": { "total": 8, "structured": 5, "manual_review": 3, "inclusion": 6, "exclusion": 2 },
      "criteria": [
        {
          "criterion_type": "inclusion",
          "text": "Age ≥ 18 years",
          "span": [21, 35],
          "field": "age",
          "operator": ">=",
          "value": 18,
          "unit": "years",
          "status": "structured",
          "rules_matched": ["age_min"]
        }
      ]
    }
    ```
    `span` = the start and end character positions in the original text. Use them for highlighting.
    `status` is `"structured"` or `"manual_review"`. Risk and "confirmed" statuses come from the front end or mock data for now.
  - `GET /api/criteria/analyses` → list of `{ id, title, created_at, summary }`
  - `GET /api/criteria/analyses/{id}` → `{ id, title, source_text, ...result }`
  - `GET /api/trials/search?condition=...&status=TERMINATED&page_size=20` → `{ count, next_page_token, studies: [{ nct_id, title, status, why_stopped, enrollment, phases, eligibility_criteria }] }`
- **Not built yet (use clearly labelled mock data):** the risk check, versions/compare, auth, billing, team members. Put mocks in `src/mocks/` behind a single `USE_MOCKS` flag, and show a small "Sample data" tag wherever mock data appears.
- **Code quality:** typed API client, reusable components (`StatusBadge`, `EvidenceChip`, `CriterionRow`, `HighlightedText`, `SplitPane`, `StatBlock`, `EmptyState`, `ErrorState`), no hard-coded colours outside the token file, and components documented with short comments.

---

## 14. Sample data to use

**Sample protocol (fictional), "NSCLC Phase II draft":**
```
Inclusion Criteria:
* Age ≥ 18 years
* Histologically confirmed stage IIIB/IV non-small cell lung cancer
* ECOG performance status of 0 or 1
* Absolute neutrophil count (ANC) ≥ 1.5 x 10^9/L
* Hemoglobin ≥ 9 g/dL
* Fresh tumour biopsy required at screening
* Adequate organ function

Exclusion Criteria:
* Known active brain metastases
* Prior treatment with immune checkpoint inhibitors
* Pregnant or breastfeeding women
```
Expected look: age, ECOG, ANC, hemoglobin and pregnancy = Structured ✓; "Adequate organ function" and "stage IIIB/IV…" = Needs review ?; mock risks ⚠ on "Fresh tumour biopsy required" and "Prior treatment with immune checkpoint inhibitors".

**Mock similar trials:** 12 trials with placeholder IDs `NCT00000001`–`NCT00000012`, marked "Sample data": 7 completed, 4 terminated with why_stopped "Slow accrual" / "Poor enrollment", and 1 withdrawn.

**Users:** Lena Hoffmann (Team plan, workspace "Isar Biotech GmbH", fictional) and Markus Weber (Explorer plan, workspace "Clinical Trial Centre", fictional).

---

## 15. Deliverables and acceptance checklist
Deliver:
1. A design-token file (CSS variables, light + dark) and the Tailwind theme mapping.
2. The component library from section 13, with all states (default, hover, focus, disabled, loading, error).
3. Screens 7.1–7.11 as working, routed pages with mock and real API data.
4. One clickable end-to-end flow: Landing → Sign up → Sample protocol → Results → Review an item → Risk check → Export report.
5. A short `DESIGN.md` explaining the "Modern Classic" decisions.

The prototype is done when:
- [ ] Every status uses colour + icon + label + underline style.
- [ ] Two-way highlight linking works with mouse **and** keyboard.
- [ ] All text passes WCAG AA contrast in light **and** dark mode.
- [ ] No focused element is hidden behind the sticky header.
- [ ] Every number and flag has a visible source or "How calculated" link.
- [ ] Loading, empty and error states exist for every data view.
- [ ] Serif type is used only for headings, reading text and reports, never in controls.
- [ ] Layout works at 1440, 1024, 768 and 390px without horizontal page scrolling.
- [ ] Lighthouse accessibility score ≥ 95 and performance ≥ 90 on the results page.
- [ ] Mock data is clearly tagged "Sample data".

## 16. Out of scope (don't build)
Real payments, real authentication backend, patient-level data, PDF/DOCX parsing, multi-language content beyond the i18n setup, and a native mobile app.
