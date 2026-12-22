# RRB NTPC CBT-1 Mock Test

A mobile-friendly, browser-based mock test simulator for RRB NTPC Graduate Level CBT-1, featuring 24 previous-year question sets from the March 2026 examination in Bengali (CEN 06/2025).

## Features

- All 24 shifts, with 2,400 original question slots.
- Full-length mocks and subject-wise practice.
- Countdown timer with automatic submission.
- Question navigation, mark for review, and clear response.
- Score, accuracy, subject-wise breakdown, and answer review.
- Automatic progress saving and attempt history using `localStorage`.

## Exam pattern

| Mode | Questions | Duration |
| --- | ---: | ---: |
| Full CBT-1 | 100 | 90 min |
| Mathematics | 30 | 27 min |
| General Intelligence and Reasoning | 30 | 27 min |
| General Awareness | 40 | 36 min |

**Marking scheme:** +1 for a correct answer, −1/3 for an incorrect answer, and 0 for an unanswered question.

Subject-wise durations are proportional practice limits, not official sectional timers.

## Getting started

Clone or download the repository and open `index.html` in your browser. Alternatively, serve the project directory locally:

```sh
python -m http.server 8000
```

Open `http://localhost:8000`, select a set and subject, and start the test.

## Deployment

The project can be deployed directly to GitHub Pages:

1. Go to **Settings → Pages** in your repository.
2. Select **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then click **Save**.

No build step or backend is required.

## Project structure

```text
.
├── index.html      # Interface, styles and exam logic
├── sets/
│   ├── set01.js    # Questions and answer key for Set 1
│   ├── ...
│   └── set24.js    # Questions and answer key for Set 24
└── README.md
```

Built with HTML, CSS and vanilla JavaScript. Only the selected set is loaded when a test starts. Progress and results are stored locally in the browser.

## Question source

Questions and answer keys are sourced from the QMaths Bengali subject-wise compilations of the RRB NTPC Graduate 2025 CBT-1 examination, conducted in March 2026.

Question content is image-based to preserve the original Bengali text, mathematical notation and diagrams. Questions available only in English are retained as provided. Six mathematics questions with missing source text are excluded from scoring, leaving 2,394 scorable questions.

This is an independent practice project and is not affiliated with the Railway Recruitment Board or QMaths. Scores are raw practice scores, not official normalized marks. Rights to the original question material belong to their respective owners; verify redistribution permissions before publishing the question assets.
