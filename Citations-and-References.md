# Citations and References

LaTeXtify turns your manuscript's references into a real `references.bib` and
links every in-text citation to a `\cite{}` command. How it does that depends
on *how the citations were authored*.

## Where citations come from

LaTeXtify recognises, in rough order of reliability:

1. **Reference-manager field codes** — Zotero, Mendeley, and EndNote embed
   structured citation metadata in the `.docx`. This is the richest source and
   needs no network access.
2. **Word's built-in citation manager** — the References → Insert Citation
   feature.
3. **A `.bib` library** you supply with `--references` (see below).
4. **Hand-typed text** — a plain numbered or author-year reference list with no
   structured data. Each entry is **reconstructed via
   [Crossref](https://www.crossref.org/)** (matched by title/author/year with a
   confidence score) to recover its DOI.

The result is always a `references.bib` with DOIs where available, plus in-text
`\cite{}` links.

## Supplying a `.bib` library (recommended when you have one)

If you export your reference manager's library as BibTeX and pass it with
`--references`, LaTeXtify matches each typed reference against it **first** —
authoritative and fully offline — and only falls back to Crossref for entries
the library doesn't cover:

```bash
uv run latextify convert paper.docx -j revtex4-2 --references library.bib --pdf
```

In the [[Web GUI]], just drop the `.bib` in with the other files and give it
the **references** role.

## The Crossref email

When LaTeXtify has to reconstruct hand-typed references online, Crossref asks
callers to identify themselves (their "polite pool", which is faster and more
reliable). Provide a contact email:

```bash
uv run latextify convert paper.docx -j revtex4-2 --crossref-mailto you@example.org
```

It is optional but **recommended** whenever the document has no field codes.
If every citation came from field codes or a `.bib`, no network call is made
and the email is unused.

## Verify the matches — `report.md`

Reconstructed citations can be wrong (two papers with similar titles, a
mangled author list). LaTeXtify **never hides that uncertainty**: `report.md`
lists every reference with its match confidence and flags low-confidence ones
with a "verify me" marker. Always skim this section before submitting —
correct any mismatch in `references.bib`, which is yours to edit.

## Citation style

Numeric (`[1]`) vs author-year (`(Smith, 2020)`) is journal-dependent; override
with `--citation-style numeric|authoryear` where the journal supports both.
See [[Journals]].

## Formatted bibliographies are dropped

If your `.docx` contains a reference manager's *formatted* bibliography (the
visible, styled reference list it generates), LaTeXtify removes it from the
body — the LaTeX bibliography is rebuilt from `references.bib` instead, so you
don't get a duplicated, non-editable list. This is reported as an
informational warning, not an error.
