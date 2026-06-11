---
name: math-latex-notebook
description: 将用户上传的数学手写笔记图片整理为 ElegantBook 风格 LaTeX，并生成 PDF。
---

# Math LaTeX Notebook

Use this skill when the user uploads handwritten or photographed math notes and wants them turned into a clean ElegantBook-style LaTeX notebook with a compiled PDF. The goal is not only transcription: the notes should become a readable review document with corrected reasoning, clear problem direction, and verified PDF layout.

## Project Assumptions

- Prefer working inside the existing math notebook project when available.
- Expected project layout:
  - `main.tex` is the entry file.
  - `chapters/` stores chapter `.tex` files.
  - `handwritten/` stores source note images.
  - `output/` stores compiled PDF and build artifacts.
  - `ElegantBook_Template/` stores the local ElegantBook template assets.
- Keep the original ElegantBook visual style.
- Do not edit `ElegantBook_Template/elegantbook.cls` unless the user explicitly asks.
- Keep `\cover{cover.jpg}` and other ElegantBook mechanisms unless the user explicitly asks for a different cover workflow.
- For cumulative notebooks, append new topic types into the existing notebook unless the user explicitly asks for a separate PDF.

## Workflow

1. Inspect the current directory before editing:
   - list the project structure;
   - read `main.tex`;
   - read relevant files under `chapters/`;
   - check whether uploaded images are accessible.

2. Import handwritten notes:
   - put usable note images under `handwritten/` when a file copy is needed;
   - if an image is unreadable, ask for a clearer upload before guessing mathematical content;
   - preserve original mathematical meaning over cosmetic compactness.

3. Convert notes into chapter content:
   - write chapter files under `chapters/`;
   - keep one main topic per chapter file;
   - do not force unrelated problems into the same topic; split them into separate numbered topic groups when the knowledge points are clearly different;
   - use ElegantBook environments already supported by the template, especially `definition`, `theorem`, `example`, and `solution`;
   - split long derivations across aligned equations rather than one overlong line;
   - keep explanations concise and suitable for later review.
   - when organizing a topic group, prefer this order:
     1. compact problem list;
     2. each problem with a short colored "解题方向" box before the formal solution;
     3. a colored "方法总结" box after the problems are solved.
   - avoid putting final answers in the compact problem list; keep answers in the formal solutions.
   - reserve "definition" for strict mathematical definitions only. Use "解题方向", "解题思路", or "方法总结" for solution strategy.

4. Update `main.tex` only as needed:
   - include new chapter files with `\input{chapters/<file>}`;
   - keep metadata such as title, author, project/institute, and cover consistent with the user's latest request;
   - avoid changing global style unless needed for compilation or readability.

5. Compile and verify:
   - compile with XeLaTeX into `output/`;
   - render or inspect the PDF after compilation;
   - check that pages are readable, math is not cut off, and chapter headings are not stranded awkwardly.

## Compile Command

From the project root:

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=output main.tex
```

If the PDF needs a forced rebuild:

```bash
latexmk -g -xelatex -interaction=nonstopmode -halt-on-error -outdir=output main.tex
```

## Quality Rules

- Prefer correctness and review usability over decorative layout changes.
- Preserve derivation logic when breaking formulas across lines.
- Check the handwritten reasoning before typesetting it. If a step is invalid, explicitly remove or correct it instead of polishing the wrong argument.
- If a simpler or more standard method is useful, add it as an additional method, but keep the user's intended method when it is correct.
- For mean-value or existence problems, do not silently treat different intermediate points as the same point.
- For derivative-definition methods, show the actual quotient transformation instead of only naming "equivalent infinitesimal".
- Avoid editing unrelated files.
- Do not remove user work or generated chapters unless the user asks.
- After changes, summarize:
  - files changed;
  - compile result;
  - PDF path;
  - any remaining warnings or visual issues.
