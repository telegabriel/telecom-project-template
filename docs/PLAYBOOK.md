# Playbook: from question to published project

## 1. Frame it (30 minutes)
- [ ] **Decision:** who would act on this, and what would they decide? (operator, investor, regulator)
- [ ] **Problem in one line:** what's hidden or misunderstood today?
- [ ] **Comparison rule:** what makes it like for like (same place, same month, same method)?
- [ ] **Outcome type:** revenue, cost saving, time efficiency, or better decision?

## 2. Gather the data
- [ ] Prefer primary sources (Ookla, Opensignal, GSMA, regulators, operator filings).
- [ ] Record every figure in `data/*.csv` with its source and date in the Sources section.
- [ ] Check the data owner's terms (e.g. Ookla: attribution, non-commercial).
- [ ] Never mix measurement methods in one comparison.

## 3. Build the page
- [ ] Headline states the finding, not the topic.
- [ ] Three KPI numbers, each with its context.
- [ ] One main chart; one scorecard; one "what averages hide" table.
- [ ] "Where to act first": ranked, each with evidence → action → outcome.
- [ ] Method and caveats: say what the data does **not** show.
- [ ] `python3 scripts/build.py`, then check desktop and phone.

## 4. Publish
- [ ] **GitHub:** README with Problem / Reasoning / Proof / Business outcome; enable Pages.
- [ ] **Website (Framer):** Embed component → Type HTML → paste `embed/framer-embed.html`;
      set heights per breakpoint; add a Library entry with cover image and *External link*.
- [ ] **Search:** request indexing for the new page in Google Search Console.
- [ ] **LinkedIn:** one image from `images/`, the finding in the first line, link in the post.

## 5. Keep it alive
- [ ] Add a "Status as of" date; revisit when new data is published.
- [ ] Welcome issues and PRs (templates are in `.github/`).
