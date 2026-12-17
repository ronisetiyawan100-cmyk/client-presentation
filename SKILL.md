---
name: client-presentation
description: Build a client presentation (pitch, proposal, progress report, or closing/handover deck) as Marp Markdown that exports to PDF, PPTX, or HTML. Use when the user asks for a client deck, pitch deck, proposal slides, progress-report slides, or says "buat presentasi client", "bikin slide proposal", or similar.
---

# Client Presentation

Turn a short brief into a ready-to-present client deck. Output is one
[Marp](https://marp.app/) Markdown file (16:9) that exports to PDF, PPTX, or
HTML. Templates, structure guide, and a labeled fictional example live in
this repo: `slides/`, `guides/`, `template/`.

## 1. Brief — ask only what is missing

Ask in one batch, not one by one. Skip anything the user already gave.
If the user says "just make it", proceed with bracketed placeholders and
list what you assumed at the end.

1. **Type** — pitch (first meeting), proposal (offering work), progress
   report, or closing/handover?
2. **Client** — client/company name, who is in the room, their role?
3. **Goal** — the one decision or action you want at the end, and by when?
4. **Problem** — the client's problem/opportunity, in their words if known.
5. **Offer / status** — what you propose (scope, deliverables) or, for a
   report, what is done / blocked / next.
6. **Numbers** — price, timeline, results so far. Only real numbers the
   user provides; never invent results, testimonials, or client logos.
7. **Presenter** — your name/company, contact for the last slide.
8. **Language & format** — deck language (match the client), export needed:
   PDF, PPTX, HTML, or Markdown only?
9. **Brand** — logo file, accent color, fonts, if any. Otherwise use the
   template default: one accent color, lots of white space.

## 2. Pick the structure

Full slide-by-slide guide: `guides/structure.md`. Short version:

| Type | Flow (keep it short) |
|---|---|
| Pitch (<10 slides) | Title+promise → their world today → problem+evidence → opportunity → solution (1 slide) → how it works (≤3 steps) → honest proof → next step+date |
| Proposal | Title → recap problem+goal → scope (included **and not**) → deliverables table → timeline → investment (2–3 options, one recommended) → terms → risks+mitigation → next steps+decision date |
| Progress report | Title+period → status plainly (on track / at risk / blocked) → done vs. plan → numbers before→now→target → problems+fixes → next period → decisions needed |
| Closing | Title → promised vs. delivered → results before/after → what the client owns now → maintenance/support → one suggested next improvement → thank you+contact |

Start from `slides/client-presentation.md`, delete slides the type does not
need, and pull extra snippets (pricing table, timeline, Q&A) from
`template/blank-slide.md`. `slides/example-filled.md` shows the target
quality — its company and numbers are fictional and labeled as a sample.

## 3. Writing rules

- **One message per slide.** Two headlines = two slides.
- **Headline = takeaway, not topic.** "Checkout drop-off costs ~30% of
  orders" beats "The problem". (Only use numbers the user supplied.)
- Max ~6 short lines of body text per slide; tables over paragraphs for
  deliverables, timeline, and pricing.
- Every number gets a comparison: before/after, vs. target, vs. cost of
  doing nothing. Label source and date on charts.
- Sample, estimated, or fictional data must be labeled as such on the slide.
- Never invent results, reviews, logos, or guarantees. If proof is missing,
  use a demo/sample and say so.
- Last content slide = one clear next step + date + contact.
- Write in the client's language; keep sentences short and concrete.
  Avoid jargon the client would not use.

## 4. Design rules

- 16:9, Marp front matter from the template (`theme`, `size: 16:9`,
  `paginate: true`, header/footer). Title and closing slides: no pagination,
  no header/footer.
- One accent color + neutral text. Change colors only in the `style:` block.
- Left-aligned body text, generous white space, no wall of text.
- One visual idea per slide: a table, a 3-step list, or a simple chart —
  not decoration. Images must be relevant and rights-cleared; no stock
  clichés, no fake screenshots.
- Consistent slide titles, numbering, and footer (date · Confidential).
- Check contrast: dark text on light background (or the reverse) on every
  slide, including tables.

## 5. Workflow

1. Collect the brief (section 1).
2. Choose the type and outline the slides; show the outline first if the
   deck is longer than ~10 slides or the user asked to approve structure.
3. Copy `slides/client-presentation.md` to `<client>-<type>.md`
   (e.g. `acme-proposal.md`) and fill every `[bracket]`. No placeholder may
   survive into the final deck — search for `[` before exporting.
4. Run the checklist in `guides/checklist.md` (content, design, delivery).
5. Export what the user asked for (section 6) and report the file paths,
   slide count, and any placeholders/assumptions left for the user.

## 6. Export (Marp)

```bash
# PDF (best for sending to the client)
npx @marp-team/marp-cli <deck>.md --pdf

# PowerPoint (editable by the client)
npx @marp-team/marp-cli <deck>.md --pptx

# HTML (present in a browser)
npx @marp-team/marp-cli <deck>.md --html
```

No CLI? Use the **Marp for VS Code** extension: open the `.md`, preview,
then export PDF/PPTX from the command palette. If Marp is unavailable,
deliver the Markdown deck and give the user these exact commands — do not
hand-convert slides into another format and claim it is the same deck.

## 7. Example prompts

- "Buat presentasi proposal untuk client PT Contoh, jasa redesign website,
  budget Rp15–25 jt, timeline 6 minggu, ekspor PDF."
- "Make a 8-slide pitch deck for a bakery chain: problem is slow online
  ordering, we propose a pre-order system, decision needed this Friday."
- "Progress report deck: 70% done, payment gateway blocked, launch target
  moved from 1 Dec to 15 Dec."

For each, ask only the missing brief items, then build, check, export.
