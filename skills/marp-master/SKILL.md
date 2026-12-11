---
name: marp-master
description: >
  Create and revise Marp (Markdown) slide decks, focused on research talks with
  equations, graphs, schematics, and experimental conditions. Use when the user
  asks for Marp slides, Markdown slides, or edits to an existing Marp deck. For
  natively editable PPTX, use ppt-master.
---

# Marp Master Skill

Derived from PPT Master: its planning and quality discipline, with Marp CLI in place of the SVG-to-PPTX pipeline.

`SKILL_DIR` is the absolute directory containing this file. `PROJECT` is the absolute deck directory; in this repository, `projects/<name>/`.

## 1. Plan

1. Read every source. For a format you cannot read, convert it with uv (§7).
2. Read [`references/revision-rules.md`](references/revision-rules.md). It governs all slide text, in new decks and revisions.
3. Outline the deck before writing: one line per slide, stating its single claim and the form that carries it (§3).
4. Ask the user only for a fact the sources lack and the argument needs. Never invent data.

---

## 2. Author

- New deck: copy `templates/slides.md` to `PROJECT/slides.md` and replace all its content. It is a syntax example; none of its text, values, or figures may remain.
- Existing deck: edit in place and keep its theme.
- Style comes from [`templates/research.css`](templates/research.css). Put a deck-specific override in the front matter `style:`, never in per-slide font sizes.
- Match the language of the user and the sources.

---

## 3. Choose the Form

Consider each form before writing bullets.

| Content | Form |
|---|---|
| Model or derivation | `$$` equation, with every symbol, its unit, and the validity conditions on the same slide |
| Measured or simulated data | Graph as SVG: labelled axes with units, legend, and sample count or error bars when known. Plot only from real source data |
| Apparatus, mechanism, signal flow | Schematic as SVG in `PROJECT/figures/` |
| Conditions, comparison | Table with units in the header |
| Claim with one figure | `![bg right:45% contain](figures/x.svg)` beside the text |

---

## 4. Render

Delete old PNGs in `PROJECT/preview/`, then render every page:

```bash
npx @marp-team/marp-cli@latest "PROJECT/slides.md" --theme-set "SKILL_DIR/templates/research.css" --allow-local-files --images png -o "PROJECT/preview/slides.png"
```

`--allow-local-files` lets the deck read local files: use it only on a deck you wrote or the user trusts.

---

## 5. Inspect and Repair

**Hard rule**: a successful build is not completion. Open every PNG and check:

- [ ] Nothing is clipped, overlapping, or running off the page
- [ ] All text is readable at presentation size, including inside figures
- [ ] Every equation and image rendered; no raw `$` or broken image
- [ ] Symbols, units, axes, and conditions are present and agree across slides
- [ ] One clear claim per slide; no repeated claim across slides
- [ ] Every rule in `revision-rules.md` holds

Fix by regrouping or splitting the slide, not by shrinking text. Re-render and re-inspect until every item passes. If rendering is impossible, report the deck as unverified.

---

## 6. Deliver

Rerun the §4 command with `--pdf -o "PROJECT/slides.pdf"` in place of `--images png -o ...`. Use `--pptx` only on request, and say that its slides are images, not editable objects.

---

## 7. Convert Sources

Python runs only through `uv`, never a system `python` / `python3`:

```bash
uv run --no-project --with-requirements "SKILL_DIR/../ppt-master/requirements.txt" python "SKILL_DIR/../ppt-master/scripts/source_to_md.py" "<file_or_URL>"
```
