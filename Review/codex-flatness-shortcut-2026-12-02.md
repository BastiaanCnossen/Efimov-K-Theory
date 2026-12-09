# Follow-up for Codex: restructure Chapter 10 around the universal-arrow argument (2 December 2026)

This continues your report `Review/codex-flatness-no-presentation-2026-12-02-report.md`. Claude has since integrated your four drafts into `Chapters/10_Flatness.tex`; read the **current** file first.

Bastiaan has decided to follow your "shorter route to the stable theorem". This time, **please edit the notes directly**.

## The plan

### 1. Move the current proof to a new Appendix B

Create a new appendix `Chapters/B_Flatness_Via_Recollements.tex`, entitled for example "The original proof via recollements and flags", and `\input` it after Appendix A in `Efimov K-theory Notes.tex`.

Its opening paragraph should say plainly that this appendix records how the proof of the flatness theorem in Chapter 10 was originally carried out, following Talk 8 and Efimov's third arXiv version. It should also say that it gives the extra information that $D\otimes^{\acc}-$ is a normalized oplax functor for *every* presentable stable $D$, and that this functor is a $2$-functor exactly when $D$ is flat.

Move into it, essentially unchanged, everything that the new Chapter 10 no longer needs. That presumably includes:
- recollements as functors (`lem:Marked_Recollement_Maps`);
- flags, truncations and cartesian restriction;
- free flags, the spine adjunction and `prop:Free_Flags_Present_Accessible_Functors`;
- tensoring free flags and normalization;
- `prop:Accessible_Tensor_Restrictions`;
- `prop:Flatness_Binary_Compositors`.

Also move the string model $\Str_\bullet$ and the appendix A.6 lemmas, if the new chapter no longer needs them.

Keep all existing labels; they are registered in `web/book.json`. Re-register them under the new appendix there, and adapt the cross-references so that Appendix B still reads correctly on its own terms.

### 2. Rewrite Chapter 10 around universal arrows

The new chapter should be:

1. **10.1 Flatness.** Keep it, adjusting the overview and the explanation of strategy where needed. The motivating discussion of the (AB6) square and the "two functorialities" can stay. The idea is now to extend $D\otimes-$ to all accessible exact functors, via a universal property, and to show that flatness makes this extension a $2$-functor.
2. **The two tensor actions.**
   - $D\otimes-$ on left adjoints comes from the symmetric monoidal $2$-category $\PrL$.
   - $D\otimes^{\mathrm R}-$ is postcomposition on limit-preserving functors.
   - State their compatibility, as now in `constr:Tensor_On_Adjoint_Strings`.

   Decide whether the bespoke model $\Str_\bullet$ of $\Pr^{\acc}_{\st}$ is still needed. Prefer working in the general framework of the *Higher category theory* notes, defining $\Pr^{\acc}_{\st}$ as a locally full sub-$2$-category of large categories, if that suffices for the coherence argument below.
3. **Universal arrows.**
   - For an accessible (exact) functor $F$, define the universal map $F\circ a\to F_D a$ into a limit-preserving functor.
   - Construct it via the comma category: $F=q\circ s$ and $F_D=(D\otimes^{\mathrm R}q)(D\otimes s)$.
   - Prove the universal property.
   - Give the examples: presheaf categories, compactly generated $D$, and the identification with the recollement of Chapter 5 in the stable case.
4. **Composition.**
   - The functor $u\colon T_{GF}\to T_{F,G}$ inserting the middle vertex.
   - The comparison map $(GF)_D\to G_DF_D$, which is an equivalence when $D\otimes u$ is fully faithful.
   - Note that for exact $F,G$ between stable categories all these comma categories are presentable stable. This is exactly why stable flatness suffices.
5. **The $2$-functor.**
   - The coherence argument via universal squares.
   - Its restrictions to left adjoints ($D\otimes-$, also on $2$-cells) and to right adjoints (postcomposition).
   - The converse: any extension to a $2$-functor preserves fully faithful left adjoints.
6. **The mate for (AB6).** Keep the current section, with its proofs adapted to cite the new results instead of `prop:Accessible_Tensor_Restrictions` and `prop:Flatness_Binary_Compositors`.
7. **The unstable case.** Avoid proving everything twice. A natural option is to carry out sections 3–5 for presentable categories and accessible functors in general, assuming only that $D\otimes u$ is fully faithful for the relevant $u$. Then deduce both:
   - the stable statement, for flat stable $D$, exact functors and $\Pr^{\acc}_{\st}$;
   - the unstable `rem:Flatness_Unstable`.

   Keep the obstruction example for $\Sp$. Use your judgement on the cleanest arrangement.
8. **A short remark** pointing to Appendix B. It should say that for non-flat $D$ the comparison maps of the composition step are not invertible, and that the construction there organizes them into a normalized oplax functor.

## Particular care: the coherence step

The argument with the $2$-category of lax squares is the most delicate part. Bastiaan wants it done properly. Give:

- a precise definition of the $2$-category of lax squares with the right orientation, using the arrow or lax constructions of the *Higher category theory* notes, with exact references and the revision used;
- a proof that the squares with universal $2$-cell form a sub-$2$-category;
- a precise statement and proof, or an exact reference, of the criterion that a $2$-functor is an equivalence if it is essentially surjective on objects and on Hom categories and has contractible spaces of lifts of $2$-cells, in whatever form you use;
- the identification of the restrictions to left and right adjoints *as $2$-functors*, including on $2$-cells. Only state as much as the (AB6) conclusion needs, but state exactly that.

If a step resists a full proof, mark it with `% GAP:`, record it in `TODO.md`, and explain it in the report.

## Ground rules (as before)

- **Standards.**
  - Full proofs and precise statements, matching the standard of the other chapters.
  - Look up every reference online and give the exact number and version.
  - Mark all AI-drafted material in source comments: `% ... drafted with generative AI (Codex)`.
  - In `TODO.md`, never tick boxes. Write "checked by Codex".
- **Never choose a presentation** of $D$, nor a cardinal $\kappa$ and a small model.
- **Exposition.** Bastiaan reacts strongly to notation-heavy writing.
  - Write out categories and functors instead of introducing abbreviations.
  - Use full sentences and readable statements.
  - No "proof strategy" paragraphs, no labelled sub-paragraphs, no "In the talk, …" remarks.
  - Every section opens with a short paragraph.
  - Never write a presentable category as $X$.
- **Conventions.**
  - $\Hom$ for mapping animae (never `\Map`); $\hom$ for mapping spectra.
  - The notes' macros; sentence-case headers; never `\S`; "Together with" only for genuine structure.
  - Typed labels, registered in `web/book.json`.
- **Do not edit other chapters.** Do not edit the *Higher category theory* notes either; put proposals in `Review/flatness/hct-proposals.md`. Updating `Efimov K-theory Notes.tex` (the `\input` and the Preface paragraph on Chapter 10) is fine.
- **Build.** Lint with `chktex`, and do a full compile (latexmk, pdfLaTeX, Biber). Report the result honestly.

## Deliverables

1. The new `Chapters/10_Flatness.tex` and `Chapters/B_Flatness_Via_Recollements.tex`, plus the updated `Efimov K-theory Notes.tex`, `web/book.json` and `TODO.md`.
2. A short report, `Review/codex-flatness-shortcut-2026-12-02-report.md`, containing:
   - the new structure, with a table of labels kept, moved, added and removed;
   - the references used, each with its exact number and version;
   - the treatment of the coherence step;
   - any remaining `% GAP:`;
   - the compile result.
