# Handoff to Codex: turning the proofs of Chapter 10 into full proofs (2 December 2026)

## Goal

`Chapters/10_Flatness.tex` contains your construction from yesterday's report (`Review/codex-flatness-2026-12-01-report.md`). Claude has since done a style pass on it: section layout, an opening paragraph for each section, a new `sec:Accessible_Two_Category`, citations, and light rewording. No mathematical changes were intended. The structure is right, but most proofs are still **dense sketches**. Several sentences carry a whole argument, and key general facts are used without statement or proof.

Bastiaan wants the proofs raised to the standard of the rest of the notes. Use Chapters 3, 4 and 7 as models; `thm:General_Limits_Dualizable` and `prop:Exact_Products_AB6_Dualizable` are good examples.

This time, **edit the chapter directly**. Read the current file first; do not start from your report's text.

## What "the standard of the notes" means

- **Complete proofs.** Every nontrivial step is either argued or cited precisely: work, version, and the exact theorem or lemma number, looked up rather than recalled. Do not write "one checks", "it is easy to see", "by construction" or "these identifications are compatible" for anything a careful reader could not verify in a minute.
- **Precise statements.** Every object and functor is defined before it is used. Statements say exactly what is claimed, including in what sense something is "natural" or "functorial": an equivalence of categories, a functor over $\simp$, an equivalence of cartesian fibrations, and so on.
- **Auxiliary results get their own statements.** General facts used inside proofs become separately stated lemmas with their own proofs or citations. Prefer several short lemmas to one long proof. General higher-categorical facts belong in a new section of the appendix (see below), not in the middle of a proof.
- **Readable prose.** Write full sentences and use standard terminology. Avoid private coinages such as "tagged arrows", "designated vertical arrows", "replete images" (unless defined), "contraction", "free assembly" (unless defined) and "marked" (unless defined).
- **Do not add any of the following:**
  - "proof strategy" or "orientation" paragraphs;
  - labelled sub-paragraphs inside proofs;
  - "In the talk, …" remarks.

  A short opening sentence for a section is fine.
- **Honesty.** If you cannot make a step fully rigorous, do not paper over it. Say so explicitly:
  - in a source comment at that point (`% GAP: ...`);
  - in `TODO.md`;
  - in your report.

  A clearly marked gap is much better than a convincing-looking sketch.

## Specific weak points

The labels below are from the current file. The list is Claude's reading and is not exhaustive. Re-examine every proof.

### `sec:Accessible_Two_Category`

1. **Definition of $\Pr^{\acc}_{\st}$.** It is currently defined informally, and $N_\bullet$ is then said to "present" it. Either define $\Pr^{\acc}_{\st}$ *as* the univalent Segal object $N_\bullet$, or define it intrinsically, for example as a locally full sub-2-category of the 2-category of large categories in the sense of the *Higher category theory* notes, and prove the comparison. Then state clearly what "wide, locally full sub-2-categories $\PrLst$, $\PrR_{\st}$" means in this model.
2. **Morphisms in $N_1$.** "A functor over $[1]^{\op}$ fixing the fibers is a map of mixed mapping bifunctors, and the Yoneda lemma gives natural transformations, also in families." This needs:
   - a precise statement: categories over $[1]$ correspond to correspondences or profunctors; find the reference, for example HTT Section 2.3.1 or a more recent treatment, and check it;
   - a precise identification of the *category*, not just the anima, of such functors with $\Fun(A,C)$.
3. **Segal condition and univalence.**
   - Spell out the colimit decomposition of a cartesian fibration over $[n]^{\op}$ into its edges. Give the exact statement of Ayala–Francis Lemma 2.15 being used, and check that it applies.
   - Explain why this gives the Segal maps as equivalences of categories.
   - Univalence is currently one sentence; expand it.
4. **$B_L$ as a 2-functor.** "Extension is an equivalence of functor categories, natural in the variables; whiskering and composition pass through" is not a construction of a 2-functor. Give one. Possible sources:
   - $\PrL$ as a symmetric monoidal 2-category in the *Higher category theory* notes (`algebra.tex`, `presentable.tex`), with $D\otimes-$ the induced 2-functor;
   - a citable source.
5. **$B_R$.** Construct it via an equivalence $(\PrLst)^{\mathrm{co}\,\mathrm{op}}\simeq\PrR_{\st}$ or similar, and give the reference with its exact variance. Check the claim that $B_R R$ is postcomposition with $R$ in $\Fun^{\lim}(D^{\op},X)$ against HA 4.8.1.17. Only state what is actually needed later.

### `sec:Recollement_Strings`

6. **`lem:Marked_Recollement_Maps`.** Prove an equivalence *of categories*, functorial in $A$ and $C$ as far as needed for degree one of the comparison with $N_\bullet$. The current proof constructs maps in both directions on objects and morphisms and asserts that they are inverse. Compute the mapping animae and show full faithfulness and essential surjectivity properly.
7. **The category of flags over $\simp$.** The construction "cones on $n+1$ discrete vertices, pullback, unstraighten, select" needs to be made precise. Show that the selected objects and morphisms form a subcategory, and say whether the cartesian morphisms of the ambient fibration lie in it.
8. **`lem:Cartesian_Restriction_Of_Flags`.**
   - State precisely what being cartesian means in this total category: the decomposition of mapping animae over $\alpha$.
   - Prove that $T[\alpha]$ is a flag, including for non-injective $\alpha$, and that it is presentable stable.
   - Prove the cartesian property with an honest computation of mapping animae. The current "These identifications … exhibit inverse maps on mapping animae" does not do this.

### `sec:Free_Flags_And_Composition`

9. **The pushout computation.**
   - Identify the right adjoints of the two inclusions of $C$.
   - Compute the pullback, and identify the cocone maps and their adjointness.
   - Give references for "pushouts in $\PrL$ are pullbacks along right adjoints" (the appendix `sec:PrL_Tensor_Products`, HTT 5.5.3.13 and 5.5.3.18). Check the numbers.
10. **Free flags as categories of tuples.** Prove the description by an honest induction, including the marked inclusions, the filtration, the right adjoints $r_j$ and the identification $r_ki_j\simeq F_{k-1,k}\cdots F_{j,j+1}$.
11. **`prop:Free_Flags_Present_Accessible_Functors`.** This is the central structural result, and it needs the most work.
    - Define the functor $T\mapsto E_T$ to $N_\bullet$ precisely. Prove that $E_T\to[n]^{\op}$ is a cartesian fibration with the right fibers and transports exactly when the flag is free.
    - State and prove the "free assembly" adjunction (pushout of the consecutive two-stratum subflags $\dashv$ restriction) as a lemma, with its counit and the criterion for the counit to be an equivalence.
    - Prove that free flags are closed under cartesian lifts.
    - Explain what "the associated simplicial category" of the cartesian subfibration is, and prove that it satisfies the Segal condition.
    - For "equivalence in degrees 0 and 1 plus Segal implies equivalence": state precisely why the comparison is a map of Segal objects, and handle the varying vertices in degree 1 properly; check fiberwise over the core of pairs.

### `sec:Tensoring_Free_Flags`

12. **Applying $B_L$ to flags.**
    - Construct "apply $B_L$ to marked cones" as a functor over $\simp$ from the 2-functor $B_L$.
    - Make the "2-functors preserve adjunctions, full faithfulness and cofiber sequences" facts explicit, as an appendix lemma if general.
    - Check that $B_L$ preserves pushouts in $\PrLst$ together with the markings.
13. **`lem:Normalization_Of_Tensor_On_Flags`.**
    - Check the interval case.
    - For $D\otimes\Fun(K,C)\simeq\Fun(K,D\otimes C)$, give a precise reference (e.g. HA 4.8.1.17 or Remark 4.8.1.24) and compatibility with evaluation.
    - Make the pasting argument for general surjections precise.
    - Check against the *exact* current wording of `def:Normalized_Oplax_And_Lax_Functors` in `../Higher categories/Chapters/normalized-lax-functors.tex`, and explain why the free-flag fibration may be used there, i.e. via `prop:Free_Flags_Present_Accessible_Functors`.
14. **`prop:Accessible_Tensor_Restrictions`.** This is the weakest proof.
    - **The statement.** Make precise what "naturally equivalent as functors on strings over $\simp$" means. The intended meaning is presumably an equivalence of functors over $\simp$ between the restrictions to the subfibrations presenting $\PrLst$ and $\PrR_{\st}$, compatible with the inclusions. State whether this is what the final argument needs.
    - **The "observation" about localizations.** A functor of cartesian fibrations that preserves cartesian morphisms and is fiberwise a localization is a localization. Extract this as a lemma with a full proof or a precise reference, for example Hinich, *Dwyer–Kan localization revisited*, or Lurie, *Kerodon*; look them up. Also state precisely the functoriality "for maps preserving $W$".
    - **The left-adjoint case.** Prove the identification $U_T\simeq E_{P\otimes T}$. Replace the appeal to "straightening for lax transformations and its cartesian dual (HHLN Section 5.3)" by a precise statement with exact numbers.
    - **The right-adjoint case.** Write out the filtration argument for limit preservation, and the identification with the string for $B_R$.
    - **Look for a simpler route first.** For a string of left adjoints, $i_1^R$ preserves colimits, so $i_1\dashv i_1^R$ is internal to $\PrLst$. Then $(B_Li_1)^R\simeq B_L(i_1^R)$ and $B_{\acc}(F)\simeq B_L(F)$ on 1-morphisms; dually for right adjoints. Determine exactly how much coherence the conclusion of the theorem needs. It needs the square, its 2-cell, and the two adjunctions. If a shorter argument suffices for that, prove that instead, and explain in the report what is gained or lost.
15. **`prop:Flatness_Binary_Compositors`.**
    - Justify "the vertical factor is exactly $\gamma_{G,F}$" against the definition of the compositor in the *Higher category theory* notes.
    - Check that `prop:Normalized_Functor_Recognition` says what is used.
    - In (3)⇒(1), spell out why the image of $L\dashv R$ is $D\otimes L\dashv B_R R$ with invertible unit.

### `sec:Flatness_AB6_Mate`

16. **`lem:Flatness_AB6_Mate`.** Write out the mate computation in full, componentwise, including the empty product.
17. **Comparison of the squares for $\Sp$ and $D$.** This paragraph currently ends "extension under colimits gives precisely $\theta_D$". Turn it into a lemma: tensoring the square for $\Sp$, with its 2-cell, gives the square for $D$, with its 2-cell.
18. **Conclusion of the proof.** Make explicit how the restriction identifications for $\PrLst$ and $\PrR_{\st}$ are used *simultaneously* on the mixed composite, i.e. the pasting of a unit, the cell and a counit. Make explicit why uniqueness of adjoints with their adjunction data transports $\eta_U$ and $\varepsilon_V$.

## Where things go

- **`Chapters/10_Flatness.tex`.** Rewrite proofs freely. Keep all existing labels: they are registered in `web/book.json` with permanent slugs. New labels must be typed (`\label[lemma]{lem:...}`) and registered in `web/book.json`.
- **`Chapters/A_Categorical_Background.tex`.** You may add one new section, for example "Fibrations, localizations and 2-functors", for general facts such as:
  - categories over $[1]$ as correspondences;
  - fiberwise localization of cartesian fibrations;
  - 2-functors preserving adjunctions and fully faithful left adjoints;
  - $D\otimes\Fun(K,C)$.

  Do not change existing appendix sections beyond adding cross-references.
- **The *Higher category theory* notes** (`../Higher categories/`). Read them, do not edit them. If a general result would better live there, for example in `normalized-lax-functors.tex`, write the proposed statement and proof in `Review/flatness/hct-proposals.md`. Cite the notes as `\cite[...]{Cnossen_Higher_Category_Theory}`, and record in a source comment the revision whose numbering you used.
- **Bibliography.** New entries go in `Main_Bibliography.bib`; see `AGENTS.md` for its location. Note that it uses CRLF line endings. Every entry must be verified online.
- **Do not edit other chapters.** If something in Chapters 2, 4 or 5 needs fixing, for example `def:Recollement`, `prop:SOD_As_Gluing` or `def:AB6`, report it instead.

## Conventions (unchanged)

- Use the notes' macros and sentence-case headers. Never use `\S` (it is the sphere spectrum); write "Section~".
- Gluing convention (Chapter 5): $C\oplus_F D$ has objects $(x,y,u\colon x\to\Sigma F(y))$, inclusions $i_C(c)=(c,0,0)$ and $i_D(d)=(0,d,0)$, and $i_C^Ri_D\simeq F$.
- $\hom$ denotes mapping spectra and $\Map$ mapping animae.
- Reserve "together with" for genuine extra structure.
- Mark AI-drafted material in source comments: `% ... drafted with generative AI (Codex)`.
- In `TODO.md`, never tick boxes; ticks are reserved for Bastiaan's own verification. Write "checked by Codex" where appropriate.
- Follow `AGENTS.md`:
  - lint with `chktex`;
  - compile the full document before declaring the work done;
  - do not claim it compiles unless you ran the compile.

## Deliverables

1. The revised `Chapters/10_Flatness.tex`, plus the new appendix section if used, with `web/book.json` and `TODO.md` updated.
2. A report `Review/codex-flatness-proofs-2026-12-02-report.md` containing:
   - for each of points 1–18 above, and anything else you changed: what was done, and the references used, with URL, version and number;
   - a list of every remaining `% GAP:` with an assessment of how serious it is;
   - the outcome of the "simpler route" question in point 14;
   - any problems found in other chapters or in the *Higher category theory* notes;
   - the result of the compile.
