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
3. **A reference-manager export** you supply with `--references`: BibTeX
   (`.bib`), RIS, CSL-JSON, EndNote XML, or PubMed/MEDLINE `.nbib`.
4. **Hand-typed text** — a plain numbered or author-year reference list with no
   structured data. Each entry is **reconstructed via
   [Crossref](https://www.crossref.org/)** (matched by title/author/year with a
   confidence score) to recover its DOI.

The result is always a `references.bib` with DOIs where available, plus in-text
`\cite{}` links.

## Supplying a reference library (recommended when you have one)

If you export your reference manager's library and pass it with
`--references`, LaTeXtify matches each typed reference against it **first** —
authoritative and fully offline — and only falls back to Crossref for entries
the library doesn't cover:

```bash
latextify convert paper.docx -j revtex4-2 --references library.ris --pdf
```

In the [[Web GUI]], drop any supported library in with the other files and give
it the **references** role.

## The Crossref email

When LaTeXtify has to reconstruct hand-typed references online, Crossref asks
callers to identify themselves (their "polite pool", which is faster and more
reliable). Provide a contact email:

```bash
latextify convert paper.docx -j revtex4-2 --crossref-mailto you@example.org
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

## Online validation and correction review

Reconstruction finds metadata for hand-typed references; the separate online
check can validate **every** resulting entry against Crossref:

```bash
latextify convert paper.docx -j revtex4-2 --check-references
```

It resolves existing DOIs, compares title/authors/year/journal/volume/pages,
flags dead DOIs, and suggests a DOI where possible. Findings go to
`report.md`. Network failure marks entries unchecked instead of failing the
conversion.

Add `--review` in an interactive terminal to walk through flagged entries and
approve Crossref's version, keep yours, or edit it before the optional PDF
compile:

```bash
latextify convert paper.docx -j revtex4-2 --pdf --review
```

The GUI enables checking by default and presents the same choices as review
cards, followed by **Apply corrections & recompile**.

## Citation style

Numeric (`[1]`) vs author-year (`(Smith, 2020)`) is journal-dependent; override
with `--citation-style numeric|authoryear` where the journal supports both.
The GUI tracks the journal's default and asks for confirmation before using a
nonstandard override. See [[Journals]].

## Formatted bibliographies are dropped

If your `.docx` contains a reference manager's *formatted* bibliography (the
visible, styled reference list it generates), LaTeXtify removes it from the
body — the LaTeX bibliography is rebuilt from `references.bib` instead, so you
don't get a duplicated, non-editable list. This is reported as an
informational warning, not an error.
