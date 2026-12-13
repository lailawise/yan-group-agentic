---
name: word-to-latex
description: Convert Word documents and their equations into LaTeX or preserve LaTeX math in a Markdown conversion of a Word document.
---

# Word to LaTeX

1. Establish whether the output is standalone LaTeX or Markdown with math. Inspect the source's structure, native math (OMML), media, legacy objects, comments, and tracked changes as relevant. Resolve consequential tracked-change ambiguity with the user. Keep sources local. For old .doc, use an approved local conversion to .docx if available and verify the intermediate against the original.
2. Prefer an installed local Pandoc. Record its version. Example from the output directory, using filenames resolved within the authorized workspace:

   ```sh
   pandoc --from=docx --to=latex --standalone --extract-media=assets source.docx --output=converted.tex
   ```

   For Markdown use `--to=markdown+tex_math_dollars` and a .md output. For a combined report, use unique relative media paths per input or omit unneeded images and state that omission. Keep the Markdown deliverable intact if media files are needed. Use the destination's supported math delimiters.
3. Native Word equations should convert into structured LaTeX. Independently inspect consequential expressions against Word, a rendered source, or the OMML. Check signs, primes, subscripts, accents, bounds, matrices, alignment and numbering. Equations in images or old embedded objects may require local visual transcription or conversion. Mark unresolved expressions at their source locations and retain a visible placeholder. Preserve labels and cross-references where supported and list unresolved ones.
4. Verify media paths and compare the equation and structure inventory with the source. Compile LaTeX when a suitable engine is available, with shell escape disabled. Use the actual renderer for Markdown math checks when available. Report what was converted and verified, and list any pending equation or cross-reference checks.
