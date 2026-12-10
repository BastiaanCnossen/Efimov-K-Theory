# Review before publication, 9 December 2026

Reviewed the uncommitted manuscript changes against 4f0ad79. The scope includes Chapters 8 and 10, Appendices B and C, the additions in Chapters 2 and 5 and Appendix A, the Preface, notation changes elsewhere, and the web adapter and registry. The author confirmed that the entire reviewed change set, including the raw talks and historical review records, should be committed and published.

## Mathematical review

No blocking mathematical issue found in the current manuscript. This is a Codex review, not independent human verification; existing author-review checklist items remain open.

1. Chapter 10: checked the comma-category construction, its adjoint string, the reflection property, the free-middle-vertex comparison, the unstable pointed obstruction, and transport of the actual (AB6) comparison as a mate. Flatness is used for composition, not for existence of individual reflections.
2. Appendix B: checked the categorical-fiber specialization of straightening and the reflection-pasting proof. The right-fibration condition on Hom categories has the correct variance, and fiberwise verification supplies the cocartesian universal property. Checked the cited straightening and adjoint results against [Abellan--Gagna--Haugseng, published version](https://d-nb.info/1382760116/34), Theorem 3.2.8, Propositions 3.2.14--3.2.15, and Theorem 4.3.6/Corollary 4.3.7.
3. Appendix C: checked cartesian restriction of flags, the tuple description of free flags, their Segal presentation and internal univalence, tensoring adjoint strings, preservation of interval and degeneracy restrictions, and identification of the binary compositor with Chapter 10's unit map. The normalization convention agrees with [Abellan, Definition 6.1](https://arxiv.org/pdf/2311.12746).
4. Chapter 8: checked the extension and uniqueness arguments, preservation of filtered colimits, the excision argument, pushouts along fully faithful functors, descent, and the reduction of the right Kan extension to a small category of compact pairs. The weaker hypotheses on the target and invariant in the right Kan extension theorem are supported by the proof.
5. Supporting changes: checked the recollement/strong-continuity criterion, sheaf counterexample, projective-line example, and consistent placement of the suspension in the gluing convention. Checked Appendix A's canonical duality map, tensoring diagram categories, and cube/Cech arguments. Changes in Chapters 3, 4, 6, and 7 are the mapping-anima notation cleanup.

## Corrections made during this review

1. Updated the Preface's Talk 8 attribution for Chapters 2 and 5 and the web README's list of available chapters and appendices.
2. Replaced Chapter 8's two numbered Topos bibliography citations by permanent links, after checking the published statements: [Proposition 6.15](https://animarium.org/tag/028Q/) and [Lemma 6.17](https://animarium.org/tag/028S/).
3. Moved proof-owner and duplicate-variant validation to the complete manuscript inventory. Tamme's statement is in Chapter 2 and its new proof in Chapter 8; the old per-chapter check rejected this legitimate ownership.
4. Updated the web validator to require Tamme's proof instead of forbidding it, added ten missing diagram descriptions, and put planned and written chapters in numerical order in the navigation. The landing page now calls its three appendices “Appendices”.
5. Added conversion of numbered diagram displays to SVGs with their compiled PDF equation numbers. The previous converter only handled unnumbered diagram displays and left raw TeX4ht commands in the two numbered (AB6) squares. Validation still checks both the equation label and its PDF number. A dedicated number class avoids the shared reader's absolute-positioning rule; browser geometry and screenshots confirm that (10.1) and (10.3) appear beside their diagrams.
6. Removed the extra blank line at the end of Chapter 10. No mathematical statement or proof was changed.

## Validation

The final PDF build succeeded without undefined references, unresolved citations, or duplicate labels. ChkTeX ran outside the sandbox on Chapters 8 and 10, Appendices A--C and the main document: warnings remain, but no errors were reported. Inspected PDF pages 103, 107, 128, 132 and 134 (printed numbers); the selected passages are legible, with no clipping. Existing layout warnings elsewhere remain.

- The web build validated 374 pages, 145 proofs, 32 diagrams and 14,776 local links. The final styling-only rebuild reused the verified PDF and cached TeX conversions and passed the same checks.
- The full browser audit checked 73 reading pages, 8,096 formulas and all 32 diagrams without MathJax errors, browser errors, conversion residue or unloaded diagrams. The two numbered diagrams were then checked again after the styling correction.
- Shared reader browser tests passed for pointer, touch, keyboard, persistence, denied storage, light/dark modes and formula copying.
- The manuscript source hashes match the final web build manifest. The committed PDF is the PDF embedded in the validated candidate.
- Publication preflight and installation preserve all 376 locked routes. Allocation added 60 permanent entry tags; the registry check validated all 3,942 tag routes.

## Follow-up correction, 10 December 2026

The author identified a web hierarchy defect missed by the preceding review: the
two numbered subsections in Chapter 10 had been registered and split into separate
reading pages. Section 10.2 consequently contained only its introduction. The nine
unnumbered subsections in Chapters 1 and 5 were unaffected.

The adapter now splits only at section headings, keeps all subsection headings and
content in the parent section, and rejects subsection page registrations. The
chapter page lists only Sections 10.1--10.3. Build validation checks subsection
coverage and anchors within every section. Browser verification finds all seven
results and 316 formulas in the complete Section 10.2, matching the combined formula
count of the three former pages, without MathJax errors. The obsolete URLs and
their fragments are redirected into Section 10.2 through Animarium's address ledger.
