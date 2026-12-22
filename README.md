# RRB NTPC Graduate CBT-1 — Bengali practice simulator

Vanilla HTML/CSS/JavaScript. No sign-in, external libraries, ads, analytics, API keys, or backend. All question assets are stored in 24 local set files. Only the selected set is loaded. The answer key is included client-side for personal practice; this is not a secure proctored exam platform.

## Run locally

Extract the ZIP, keep `index.html` and `sets/` together, and open `index.html` in a browser. Most desktop browsers allow the local scripts. If yours does not, run a simple static HTTP server from this folder (for example, `python -m http.server 8000`) and visit `http://localhost:8000`. Local storage behavior for file URLs can vary by browser; hosted HTTP(S) is recommended for reliable resume and attempt history.

## Deploy to GitHub Pages

1. Create a repository (public for the free GitHub Pages plan).
2. Upload `index.html`, `README.md`, and the entire `sets/` folder to the repository root. All set files are individually below GitHub's web upload limit.
3. Repository Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
4. Open the Pages URL shown by GitHub. No visitor sign-in is needed.

You may also drag this extracted directory into any static hosting provider that accepts its size. No build command is needed. Check the PDF publisher's permissions before putting its content on a public site; keep it local for personal practice if redistribution is not permitted.

## Test rules

- Full mock: 100 slots, 90 minutes, 30 maths + 30 reasoning + 40 general awareness. Subject modes use proportional practice durations of 27, 27 and 36 minutes respectively; these are not official sectional timers.
- +1 correct, -1/3 incorrect, zero for unanswered. Marked questions with an answer are scored. Automatic submission on expiry, including when an expired saved attempt is reopened. No pausing the timer.
- Six maths questions in Sets 2, 5, 6, 11 and 15 have missing question text in the supplied compilation. They are visibly marked and excluded from scoring; the original slot count remains intact.
- 24 shift sets, 2,400 source questions (2,394 scorable). Original English-only questions remain English. Questions are rendered from the PDFs to retain Bengali glyphs, equations and tables. Option artwork is monochrome and the original green answer cues are removed; the UI provides the answer only in review mode. Image-based question content is not text-selectable or fully screen-reader accessible. Source watermark may remain. Source answers are used as supplied, not independently validated; worked solutions are not included.
- Raw scores only, not official normalized marks or predicted cutoffs. Results and history are stored only in your browser.

Source: QMaths RRB NTPC Graduate 2025 CBT-1, CEN 06/2025, Bengali subject compilations provided by the user, dated March 2026. Independent practice tool, not affiliated with RRB or QMaths.
