# BgSat — Digital SAT Practice & Bluebook Exam Simulator

**BgSat** is a fast, zero-dependency, single-file (`index.html`) Digital SAT preparation platform engineered for instant static deployment on **GitHub Pages**. It replicates the College Board Bluebook testing experience while offering an interactive Practice Mode, authentic Official SAT Practice Test #5 and #6 question banks, scaled 400–1600 scoring, and automated weakness diagnostics.

---

## Key Features

### 1. Personalized Student Onboarding & Study Hub
- **Student Profile (`localStorage`):** Captures the student's **Full Name**, **Father's Name**, **Target SAT Exam Date**, **Phone Number**, and **Target SAT Score (400–1600)**.
- **Live Countdown & Streak Tracker:** Automatically calculates days remaining until test day, tracks daily study streaks, and records personal best scaled scores.
- **Data Portability:** Export complete progress and exam reports to `.json` or print/save formatted PDF score reports directly from the browser.

### 2. Dual Learning & Testing Modes
- **Mode 1 — Practice Style (Guided Coaching):**
  - Filter drills by **Section** (*Reading & Writing*, *Math*, or *Mixed*), any of the **8 Official SAT Domains**, or **Practice Test (#5 / #6)**.
  - Instant right/wrong verification, step-by-step mathematical/rhetorical explanations, and on-demand coaching hints.
- **Mode 2 — Exam Style (Bluebook Simulation):**
  - Authentic module progression: **R&W Module 1** $\rightarrow$ **R&W Module 2** $\rightarrow$ **10-Minute Scheduled Break** $\rightarrow$ **Math Module 1** $\rightarrow$ **Math Module 2**.
  - Supports both **Standard Digital SAT Timing** (32 min R&W / 35 min Math per module) and a **5-Minute Quick Demo Simulation** for rapid evaluation.
  - Built-in Bluebook tools: **Answer Choice Eliminator**, **Mark for Review Flags**, **Question Navigator Drawer**, **Scientific Calculator**, **SAT Math Reference Sheet**, and **Exam Scratchpad**.

### 3. Official Scoring & Weakness Advisor
- **College Board Scaled Scoring:** Maps raw accuracy across Reading & Writing (200–800) and Math (200–800) into a composite **400–1600** score.
- **Automated Weakness Diagnosis:** Identifies the student's lowest-performing SAT domains, estimates recoverable points, and launches one-click targeted drills.
- **Daily Vocab & Formula Flashcards:** Interactive flip-card decks for high-frequency SAT vocabulary and essential algebra/geometry formulas.

---

## Repository Structure

```text
BgSat/
├── index.html   # Complete single-file application (UI, CSS, KaTeX math, SVG diagrams & Question Bank)
└── README.md    # Documentation and GitHub Pages deployment guide
```

---

## Deploying to GitHub Pages (60 Seconds)

Because **BgSat** is self-contained in `index.html` using CDN-hosted Tailwind CSS, KaTeX, and Lucide Icons, no Node.js, npm, or build pipeline is required.

1. **Create a Repository:** Create a new public repository on GitHub (e.g., `bgsat`).
2. **Upload Files:** Push or upload `index.html` and `README.md` to the `main` branch.
3. **Enable GitHub Pages:**
   - Navigate to **Settings** $\rightarrow$ **Pages**.
   - Under **Build and deployment** $\rightarrow$ **Source**, select **Deploy from a branch**.
   - Choose the `main` branch and `/ (root)` folder, then click **Save**.
4. **Launch:** Your live Digital SAT portal will be available within ~1 minute at `https://<your-username>.github.io/bgsat/`.

---

## Technical Stack

- **Layout & Styling:** HTML5 & Tailwind CSS (Responsive split-pane Bluebook UI + Dark/Light theme support)
- **Mathematics Rendering:** KaTeX (`$ ... $` and `$$ ... $$` LaTeX syntax)
- **Diagrams & Data Charts:** Inline Scalable Vector Graphics (SVG)
- **Persistence:** Browser `localStorage` (100% client-side privacy; zero backend database required)
