# Telecom analysis project template

A starter for publishing a telecom or network analysis as **one interactive page**, with the data
behind it, ready for GitHub Pages, a Framer embed, LinkedIn images and outside contributions.

It's the structure behind:
- [Urban 5G gap in the Americas](https://gabrielalcedo.com/projects/urban-5g-gap)
- [Direct-to-cell, explained](https://gabrielalcedo.com/projects/direct-to-cell)

Click **Use this template** on GitHub to start a new project.

## The story every page tells
| Section | Question it answers | Where |
|---|---|---|
| 1. Key finding | What's the problem, and what did you find? (headline + 3 numbers) | `index.html` |
| 2. Main chart | What does the evidence look like? | `data/rows.csv`, `data/summary.csv` |
| 3. Scorecard | How do the groups compare? | `data/summary.csv` |
| 4. Detail | What do the averages hide? | `data/detail.csv` |
| 5. Where to act first | So what? Revenue, cost saving, time, better decisions | `index.html` |
| 6. Method and sources | Why should I trust it? | `index.html` |

Problem → Reasoning → Proof → Business outcome. See [docs/PLAYBOOK.md](docs/PLAYBOOK.md) for the
full checklist from idea to LinkedIn post.

## Start a new project
1. **Use this template** → name the repo after the finding (e.g. `fiber-backhaul-gap-latam`).
2. Replace the sample CSVs in `data/` with your figures (keep the column order; empty cell = not published).
3. Replace every `[bracketed]` text in `index.html`.
4. Run `python3 scripts/build.py` → updates the page and writes `embed/framer-embed.html`.
5. Open `index.html` in a browser; check desktop and phone widths.
6. Optional: `python3 scripts/render_images.py` → PNG per section in `images/` for posts and slides.
7. Settings → Pages → *Deploy from a branch* → `main` / root. The page goes live at
   `https://<user>.github.io/<repo>/`.

## Data files
| File | Columns | Drives |
|---|---|---|
| `data/rows.csv` | group, label, value_a, value_b | Dumbbell chart rows (A = orange dot, B = navy dot) |
| `data/summary.csv` | group, sort_value, value_label, chart_label, ratio_label, note | Chart group headers and scorecard |
| `data/detail.csv` | place, leader, leader_value, laggard, laggard_value | Leader vs laggard table |

Each CSV named `data/<name>.csv` replaces the block `/*DATA <name>*/ … /*END <name>*/` in
`index.html`. Add a new dataset by adding both. `python3 scripts/build.py --check` fails if the page
is out of date, which is useful in CI.

## Requirements
Python 3.8+ (standard library) for `build.py`. `render_images.py` needs
`pip install playwright && python3 -m playwright install chromium`.

## License
Code: [MIT](LICENSE). Text and images: [CC BY 4.0](LICENSE-CONTENT.md). Replace the sample data and
keep third-party figures under their owners' terms.

---
By **Gabriel Alcedo Ascencios** · [gabrielalcedo.com](https://gabrielalcedo.com) · [LinkedIn](https://www.linkedin.com/in/gabriel-alcedo)
