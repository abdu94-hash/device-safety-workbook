# Device Safety Workbook — online companion

Interactive companion to **The Practice & Self-Assessment Workbook: Companion Workbook to *Becoming a Medical Device Safety Specialist*** by Hafez Selim, MD, PhD (Selim Medical Press, 2026).

**Live site:** https://abdu94-hash.github.io/device-safety-workbook/

## What is here

- **24 self-certification quizzes, 480 questions** — one quiz for each of the handbook's eighteen chapters, the five tasks of the Safety Specialist's Task Manual, and the career guide. Every question is a real-world scenario with a full explanation and a reference to the section it tests. **Pass mark 75% (15 of 20).** Study mode gives feedback after each answer; Exam mode scores the whole quiz and counts toward the certificate.
- **Six working tools** that reproduce the handbook's worked examples: device classifier (EU MDR / FDA, indicative), risk register and 5 × 5 matrix, causality scorer (Naranjo-style and WHO-UMC), aggregate-rate calculator with PSUR draft text, benefit–risk MCDA comparator with one-way sensitivity, and an ICSR validity and reporting-clock checker with a narrative generator.
- **A self-certification certificate**, generated in the browser once all 24 quizzes are passed in Exam mode.

Everything runs client-side in a single `index.html`. Progress is stored only in the reader's browser (local storage) and can be exported and imported as a JSON file. Nothing is sent to any server.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole application — quizzes, tools, certificate, question bank |
| `og-image.png` | Link-preview card |
| `404.html` | Redirects stray URLs back to the site |
| `robots.txt`, `sitemap.xml` | Search-engine hints |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Hosting it yourself

Upload the files to any static host, or to a GitHub repository with Pages enabled from the `main` branch root. No build step, no dependencies.

## Copyright

© 2026 Hafez Selim, MD, PhD. All rights reserved. The questions, explanations and tools may not be reproduced, distributed or transmitted without the prior written permission of the author, except for brief quotations in reviews and other non-commercial uses permitted by copyright law. The material is provided for general educational purposes and is not legal, regulatory or medical advice; confirm current requirements with the relevant authority before acting on any specific device.
