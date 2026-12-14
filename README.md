# Week 1 — Project 2: Deadlocks in Operating Systems

An educational suite of **three independent, offline-ready HTML5/CSS3/vanilla JavaScript applications** built for undergraduate B.Tech Computer Science students preparing for Operating Systems examinations.

## Repository Structure

```text
Project2_Deadlocks/
├── Deadlocks_Revision_Dashboard.html   # Structured revision notes, progress tracker, quiz & flashcards
├── Deadlock_Visual_Simulator.html      # Interactive Resource Allocation Graph & cycle detection
├── Deadlock_Strategy_Helper.html       # Banker's Algorithm safety checker & strategy advisor
├── Project2_Prompts.txt                # Chronological log of prompts & QA improvements
└── README.md                           # Detailed testing checklist & QA verification log
```

## Applications

1. **Deadlocks Revision Dashboard** ([`Project2_Deadlocks/Deadlocks_Revision_Dashboard.html`](Project2_Deadlocks/Deadlocks_Revision_Dashboard.html))
   - Responsive sidebar navigation, 8 OS deadlock topic cards with detailed exam-note modals, live search, category filters, completion tracking (`localStorage`), Study Progress table, 12-question MCQ quiz (Easy/Medium/Hard filter, explanations, dynamic score, Reset Quiz), and 10 interactive flip flashcards.

2. **Deadlock Visual Simulator** ([`Project2_Deadlocks/Deadlock_Visual_Simulator.html`](Project2_Deadlocks/Deadlock_Visual_Simulator.html))
   - Interactive SVG Resource Allocation Graph (circles for processes, squares with instance dots for resources), request (`P -> R`) and allocation (`R -> P`) edges, instance-limit validation, DFS cycle detection, and multi-instance graph reduction.

3. **Deadlock Strategy Helper** ([`Project2_Deadlocks/Deadlock_Strategy_Helper.html`](Project2_Deadlocks/Deadlock_Strategy_Helper.html))
   - Banker's Algorithm safety-state checker with editable Allocation/Max matrices, synced availability sliders/inputs, step-by-step safe sequence trace, input validation (`Allocation <= Max`), and a Deadlock Strategy Decision Advisor + comparison matrix.

## Quick Start

- **Direct Open**: Double-click any `.html` file inside `Project2_Deadlocks/` to run it in Chrome, Edge, or any modern browser (no server, internet connection, or build step required).
- **Local Server**:
  ```bash
  python -m http.server 8080 -d Project2_Deadlocks
  ```
  Then open `http://localhost:8080/Deadlocks_Revision_Dashboard.html`.

For the full manual test checklist and QA verification log, see [`Project2_Deadlocks/README.md`](Project2_Deadlocks/README.md).
