# Project 2: Thinking in HTML — Deadlocks in Operating Systems

An educational suite of **three independent, self-contained HTML5/CSS3/vanilla JavaScript applications** designed for undergraduate B.Tech Computer Science students preparing for Operating Systems examinations.

## Project Structure

```text
Project2_Deadlocks/
├── Deadlocks_Revision_Dashboard.html   # App 1: Structured revision, progress, quiz & flashcards
├── Deadlock_Visual_Simulator.html      # App 2: Interactive Resource Allocation Graph & cycle detection
├── Deadlock_Strategy_Helper.html       # App 3: Banker's Algorithm safety checker & strategy advisor
├── Project2_Prompts.txt                # Chronological log of prompts & QA improvements
└── README.md                           # Running & testing instructions
```

## How to Run

1. Open the `Project2_Deadlocks` folder in File Explorer / Finder.
2. **Double-click** any of the three `.html` files to open it directly in Chrome, Edge, or any modern browser.
3. No web server, internet connection, npm install, or build step is required.

---

## Application Overviews & Manual Test Checklist

### 1. `Deadlocks_Revision_Dashboard.html`
- **Features**: Sidebar navigation, 8 OS deadlock topic cards with detailed exam-note modals, live search bar, category filters, completion tracking with `localStorage` persistence, Study Progress table, 12-question MCQ quiz (Easy/Medium/Hard filter, instant feedback, explanations, dynamic score, Reset Quiz), and 10 interactive flip flashcards.
- **Test Steps**:
  1. Type `"Banker"` in the search bar and verify only matching topic cards appear; click **Clear** (`×`).
  2. Click **Topic Filter** buttons (`Fundamentals`, `Prevention & Avoidance`, `Detection & Recovery`, `Pending Only`).
  3. Click **Read Notes** on a card to open the detailed explanation modal, then click **Mark as Completed** and verify the progress bar and **Study Progress** tab update.
  4. Switch to **Practice Quiz**, filter by `Hard`, answer questions, verify score and explanations, then click **Reset Quiz**.
  5. Switch to **Flashcards**, click a card to flip it, and test **Previous**, **Next**, and **Shuffle Deck**.

### 2. `Deadlock_Visual_Simulator.html`
- **Features**: Interactive SVG Resource Allocation Graph (circles = processes, squares with instance dots = resources), request (`P -> R`) and allocation (`R -> P`) edges, edge validation against available instances, DFS cycle detection, and multi-instance graph reduction.
- **Test Steps**:
  1. Load **1. Single-Instance Deadlock (Cycle)** and verify the cycle is highlighted in red with **Deadlock Confirmed**.
  2. Load **2. Multi-Instance Cycle (No Deadlock)** and verify a cycle is highlighted while the analysis explains that a cycle is *necessary but not sufficient* in a multi-instance graph.
  3. Add a new process/resource, create edges, remove an edge, and click **Run Cycle & Deadlock Check**.
  4. Click **Clear Graph** to verify full reset.

### 3. `Deadlock_Strategy_Helper.html`
- **Features**: Banker's Algorithm safety-state checker with editable Allocation/Max matrices, synced availability sliders/inputs, step-by-step safe sequence trace, input validation (`Allocation <= Max`), and a Deadlock Strategy Decision Advisor + comparison table.
- **Test Steps**:
  1. On the default **Classic 5-Process Safe State**, verify `Safe Sequence: <P1, P3, P4, P0, P2>` is displayed.
  2. Lower **Available A/B/C** sliders to `0` and click **Check Safety State** to verify **UNSAFE STATE**.
  3. Enter `Allocation > Max` in a row and click **Check Safety State** to verify the validation error.
  4. Test **+ Add Process**, **Clear Processes**, **Evaluate Recommended Strategy**, and **Reset to Default**.

---

## Automated QA Verification Log (Executed)

- **Offline Self-Containment Check**: Verified `0` external URLs, `<script src>`, or `<link href>` references across all three HTML files.
- **JavaScript Syntax Check (`node --check`)**: Passed (`js_ok=True`) for `Deadlocks_Revision_Dashboard.html`, `Deadlock_Visual_Simulator.html`, and `Deadlock_Strategy_Helper.html`.
- **DOM ID Integrity Check**: Verified all `document.getElementById(...)` references exist in the HTML DOM (`43` refs in Dashboard, `20` refs in Visual Simulator, `20` refs in Strategy Helper; `0` missing).
- **Content & Difficulty Check**: Verified `8` topics, `12` MCQ quiz questions (`4` Easy, `4` Medium, `4` Hard), and `10` flashcards in `Deadlocks_Revision_Dashboard.html`.
- **Algorithm Verification (Node.js)**:
  - **RAG Cycle & Multi-Instance Reduction**: Verified `single-deadlock` (`hasCycle=true, deadlocked=true`), `multi-no-deadlock` (`hasCycle=true, deadlocked=false`), and `safe-acyclic` (`hasCycle=false, deadlocked=false`).
  - **Banker's Algorithm Safety Check**: Verified `safe-classic` (`safe=true, <P1, P3, P4, P0, P2>`), `unsafe-starved` (`safe=false`), `tight-safe` (`safe=true, <P1, P2, P0>`), `Allocation > Max` (`VALIDATION_ERROR`), and empty process list (`INSUFFICIENT_DATA`).
- **Live Browser Automation**: Not executed automatically because Chrome remote debugging (`DevToolsActivePort`) was unavailable on the host; interactive UI rendering and mobile viewport checks should be verified manually by double-clicking each `.html` file in Chrome using the checklists above.
