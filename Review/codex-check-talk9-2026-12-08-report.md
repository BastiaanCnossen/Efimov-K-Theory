# Talk 9: reference and proof checks

Checked by Codex on 9 December 2026, following [the handoff](codex-check-talk9-2026-12-08.md). The filename follows the handoff date. This is a mathematical review, not formal verification or Bastiaan's independent verification.

Read Chapter 8 in full, the appendix section `sec:Cubes_Cech`, the relevant internal dependencies, `Talk 9.md`, Wang's supplied PDF (Section 7, printed pp. 23–26), and the Bonn transcription's Lecture 5. Existing unrelated working-tree changes were left in place. Only the two clear mathematical slips listed below were corrected in the manuscript. Citation refinements and optional explanations are proposed here, not inserted.

## A1. Efimov and Ramzi

**Verdict: OK, with a distinction between the cited hypotheses and the stronger statements proved in these notes.**

**Sources checked online:** [Efimov, arXiv:2405.12169v4](https://arxiv.org/html/2405.12169v4), 5 October 2026, Theorem 3.6(1), (2)(i)–(iv), Theorem 8.10, Proposition 8.11, and Theorem 8.16; [Ramzi, arXiv:2410.21537v1](https://arxiv.org/html/2410.21537v1), 28 October 2024, Theorem 3.1.

1. **Theorem 3.6:** Correct number. Part (1) is the stated aleph-one presentability. Part (2)(i)–(iv) gives exactly the four conditions recorded in `thm:Dualizable_Kappa_Compact`, including a short exact sequence *in the category of dualizable categories*. Omitting its additional condition (v) is harmless. Ramzi's **Theorem 3.1**, specialized to spectra and κ = aleph one, supplies the presentability assertion.
2. **Proposition 8.11:** Correct number and pullback/localization assertion. Efimov states it for the continuous extension of an **accessible** localizing invariant. The notes prove the more general assertion for arbitrary localizing invariants on dualizable categories; their proof supports that generalization (B2).
3. **Theorem 8.10:** Chapter 1 matches its accessible stable target and λ-filtered-colimit hypotheses. Chapter 8 proves a stronger version, and `rem:Continuous_Extension_Accessible` correctly recovers Chapter 1.
4. **Right Kan extension:** The result is **Theorem 8.16**. It assumes an accessible localizing invariant and an accessible stable target, not a presentable target. The notes' different, weaker hypotheses are checked in B5–B6.

**Proposed changes:** Add `Theorem~3.1` to the Ramzi citation; optionally use “cf.” for Proposition 8.11 to distinguish the stronger statement proved here. The provisional comment above Theorem 3.6 can now be removed. No citation number needs correction.

## A2. Sheaves, local sections, and effective epimorphisms

**Verdict: OK mathematically; the two section-level citations should be made precise.**

**Sources checked online:** [HTT, author's downloadable 2009 text](https://www.math.ias.edu/~lurie/papers/HTT.pdf), Definition 6.2.2.6, Lemma 6.2.3.18, Proposition 6.2.3.4 and Corollary 6.2.3.5; [Cnossen–Hoyois, *Lectures on Higher Topos Theory*](https://bastiaancnossen.com/notes/topos-theory.pdf), version dated 19 November 2026, Definition 6.14, Proposition 6.15 and Lemma 6.17 (printed pp. 116–117). All accessed 9 December 2026.

1. **Čech descent:** Cnossen–Hoyois **Proposition 6.15** identifies descent for a covering family with locality for its generated sieve; Definition 6.14 identifies the Čech terms with the actual iterated pullbacks when these exist. HTT **Lemma 6.2.3.18**, together with **Proposition 6.2.3.4** and **Definition 6.2.2.6**, gives the same route. There is a small basis argument in applying this to the singleton pretopology; Proposition 6.15 alone does not state that argument.
2. **Local surjectivity:** Cnossen–Hoyois **Lemma 6.17**, using Definition 6.16, is the exact local-sections criterion for effective epimorphisms. A local lift of each section is precisely a section after the corresponding representable base change, so the criterion applies to the proof's pushout construction.
3. **Čech realization:** HTT **Corollary 6.2.3.5(2)** is the exact assertion that the augmented Čech nerve of an effective epimorphism is a colimit diagram.

For completeness, here is the basis argument needed in (1). Work on the small opposite category used in the notes. For a generating cover, let R be its image sieve. Proposition 6.15 makes Čech descent equivalent to locality for R → h_X. The same holds for all pullbacks of this inclusion, since covers are stable under pullback. If a sieve S on X contains R, then S ×_{h_X} R → S is a colimit of those pullbacks, by expressing S as a colimit of representables. Since R is contained in S this is R → S. A presheaf local for the generating inclusions is consequently local for R → S and R → h_X, hence for S → h_X. Every covering sieve contains such an R. This proves the claimed equivalence with the sheaf condition.

**Proposed replacements:** In `constr:Fully_Faithful_Topology`, cite Cnossen–Hoyois Proposition 6.15 and explicitly mention the singleton-cover basis criterion, or use the three precise HTT references above with that argument. In the Kan-extension proof, cite Cnossen–Hoyois Lemma 6.17 for the effective epimorphism and HTT Corollary 6.2.3.5 for its Čech realization. The bibliography already contains `Hoyois_Cnossen_Lectures_Topos`.

Do not substitute SAG Proposition A.3.3.1 without checking its additional assumptions: its formulation concerns a topology also involving finite coproducts and requires disjoint coproducts. The direct sieve argument above fits this site without those extra assumptions.

## A3. Quillen's Theorem A

**Verdict: OK.**

**Source checked online:** [HTT](https://www.math.ias.edu/~lurie/papers/HTT.pdf), 2009 downloadable text, **Theorem 4.1.3.1** (printed p. 236).

This is the infinity-categorical cofinality criterion. Applying it to opposite categories gives initiality from contractibility of the categories of arrows *from the smaller category to a fixed object*. Those are exactly the categories of κ-compact pairs over `(A,φ)` used here. The classical ordinary-category statement is Corollary 4.1.3.3, which is not the appropriate replacement.

**Proposed change:** None to the citation. See B5 for a precise formulation of the fiber argument.

## A4. Truncated simplex category

**Verdict: OK.**

**Source checked online:** [HA](https://www.math.ias.edu/~lurie/papers/HA.pdf), **18 September 2017**, **Lemma 1.2.4.17**, printed p. 75.

The source category in the lemma is the full subcategory of `(Δ_{≤n})_{/[n]}` consisting of injections. Taking images identifies it with the poset of nonempty subsets of `[n]`, and the projection sends a subset to its inherited ordinal. Lurie calls this functor **right cofinal**, meaning **initial/coinitial** in the terminology of these notes. His proof tests diagrams `[m] ← [k] → [n]`, so the variance agrees with the use for limits.

**Proposed change:** None. In particular, do not change “initial” to “final”.

## A5. The mapping cylinder

**Verdict: OK.**

**Source checked online:** [Ayala–Francis, arXiv:1702.02681v4](https://arxiv.org/pdf/1702.02681v4), **23 June 2020**, **Example 2.4**, printed pp. 29–30.

The first cylinder in the example is precisely `(E_s × [1]) ⊔_{E_s × {1}} E_t`. It is cocartesian, with mixed Hom animae from s to t given by `Hom_{E_t}(f(e_s),e_t)` and no arrows backwards. The reversed cylinder discussed afterwards is the cartesian variant. Taking `E_s = P_{≠∅}(S')` and `E_t = P(S')` gives exactly the punctured-subset poset in the proof, including its mixed arrows.

**Proposed change:** None; no alternative reference is needed. The projection slip in the subsequent limit argument is separate (B7).

## A6. Compact generation of small stable categories

**Verdict: OK.**

**Source checked online:** [Efimov v4](https://arxiv.org/html/2405.12169v4), **Proposition 1.4(3)**.

Its specialization to κ = ω explicitly includes compact generation of `Cat_perf`. The number in the proof is correct.

**Proposed change:** None.

## B1. Pushouts along fully faithful functors

**Verdict: OK.**

**Sources checked:** `lem:Pushout_Fully_Faithful_Cartesian` and its internal dependencies `prop:Localization_Sequences_PrL`, `prop:Pushouts_Fully_Faithful`, `prop:Prdual_Colimits`, `prop:Dualizable_Pullbacks` and `prop:Ind_Compact_Adjunction`; external comparison: [Efimov v4](https://arxiv.org/html/2405.12169v4), Proposition 2.86.

In `PrL_st`, full faithfulness of j makes the ordinary categorical pullback the full inverse image of C in A. Pasting identifies the quotients `A/B` and `P/C` compatibly with `A → P`. The kernel of the quotient `A → A/B` is exactly B, since B is presentable and its inclusion preserves colimits. Thus that inverse image is B, with its given maps to A and C.

For `Pr^dual`, B is already dualizable and both given projections are strongly continuous. It is therefore the whole subcategory selected by `prop:Dualizable_Pullbacks(1)`.

For `Cat_perf`, Ind takes the proposed square to a pushout and hence a pullback in `Pr^dual`. A fully faithful functor reflects a limiting cone whenever its image is limiting: test the cone against objects in its source. This does not require Ind to preserve arbitrary limits. Reflection of full faithfulness also gives the assertion about j.

**Proposed change:** None.

## B2. The two excision propositions

**Verdict: OK.**

**Sources checked:** `prop:Localizing_Pushout_Fully_Faithful`, `prop:Localizing_Excision_Dualizable`, `lem:Strong_Continuity_Localization_Sequence`, `prop:Localization_Sequence_Dualizable`, `cor:Pushout_Short_Exact`, and `prop:Dualizable_Pullbacks`; external comparison: [Efimov v4](https://arxiv.org/html/2405.12169v4), Proposition 8.11 (scope qualified in A1).

For the pushout statement, strong continuity of `B → A` implies strong continuity of the quotient and dualizability of `A/B`. The pushout lies in `Pr^dual`, so its maps are strongly continuous; its fully faithful map from C has the same quotient. These really are two short exact sequences of dualizable categories.

For the pullback statement, `A_1 → A_3` is a strongly continuous localization by the pullback proposition. Its kernel is the full subcategory of triples with third component zero, hence is canonically `ker(p)`. The null identification with zero contributes no extra choice. Strong continuity of the localization gives strong continuity of the kernel inclusion, and the kernel is dualizable as a retract of the middle category. The map between the two sequences is the identity on this identified kernel. The fiber-sequence argument in the stable target is valid.

**Proposed change:** None.

## B3. Tamme excision for arbitrary localizing invariants

**Verdict: OK.**

**Sources checked:** `thm:Tamme_Excision`, its Chapter 8 proof and `def:Localizing_Invariant`; [Tamme, arXiv:1703.03331v3](https://arxiv.org/pdf/1703.03331v3), **28 May 2018**, Definition 16 and Theorem 18, printed pp. 9–10; B2 above.

The proof uses the construction and localization property of `F^cont`, not its accessibility or Kan-extension characterization. These require only stability of the target. Thus there is no hidden accessibility or presentability assumption.

Transposition exchanges the two middle vertices: `(A_1,A_2,A_3,A_4) = (Ind(A),Ind(C),Ind(B),Ind(D))`. Consequently the bottom map `Ind(g)` of the original square is the right vertical map p to which the proposition applies. The additional hypothesis on `Ind(f)` is redundant, as stated.

The theorem permits non-idempotent-complete small stable categories. This causes no gap: `def:Localizing_Invariant` explicitly extends F by idempotent completion, and Ind is unchanged by that completion. Tamme's “weakly localizing” terminology is the appropriate comparison for the absence of colimit assumptions.

**Proposed change:** None.

## B4. The whole cosimplicial descent diagram

**Verdict: OK.**

**Sources checked:** `prop:Localizing_Invariants_Descent`, `prop:Localizing_Pushout_Fully_Faithful` and the appendix definition of the Čech conerve; Wang's supplied Section 7, Proposition 7.15, printed p. 26; [HA 2017](https://www.math.ias.edu/~lurie/papers/HA.pdf), Lemma 1.2.4.17 for the subsequent totalization step.

Preservation of just an unlabelled list of objects would not suffice, but that is not what the argument supplies. There is a canonical map from the Čech conerve of `F^cont(C) → F^cont(D)` to the image of the original conerve, induced by its augmented diagram. Iterated pushout preservation shows this map is an equivalence in every degree. Its construction by the universal property of pushouts is natural for maps of finite indexing sets, including the folds defining codegeneracies. It is therefore an equivalence of augmented cosimplicial objects.

**Proposed change:** No correction needed. Optionally add the preceding canonical-map sentence if the coherence point should be explicit.

## B5. The right Kan extension proof

**Verdict: problem, a variance slip, corrected; the mathematical argument otherwise works.**

**Sources checked:** `thm:Continuous_Extension_Right_Kan`, `lem:Ind_Kappa_Compact`, the descent and pullback lemmas; [HTT 2009](https://www.math.ias.edu/~lurie/papers/HTT.pdf), Theorem 4.1.3.1; [Cnossen–Hoyois, 19 November 2026](https://bastiaancnossen.com/notes/topos-theory.pdf), Lemma 6.17; [Efimov v4](https://arxiv.org/html/2405.12169v4), Theorem 3.6 and Proposition 1.4(3). Wang's corresponding argument is Theorem 7.17, printed p. 26.

1. **Initiality.** Put `J = ((Cat_perf)^κ)_{/A}`. It is κ-filtered and presents A. The category of small pairs over `(A,φ)` is the total category of the left fibration over J with fiber
   \[
   \operatorname{fib}_{\varphi}\bigl(\Hom(C,\Ind(A'))\longrightarrow\Hom(C,\Ind(A))\bigr).
   \]
   Its classifying anima is the colimit of these fibers. Colimits of animae commute with pullback along a fixed map, so this is the fiber over φ of the displayed colimit equivalence in the manuscript, hence contractible. The dual cofinality criterion applies. The proof's phrase “left fibration classifying the left-hand side” is imprecise: the left-hand side is an anima, while the left fibration classifies the diagram. The formula just given supplies the precise reading; this is not a failure of initiality.
2. **Čech terms.** The colimit in presentable categories is computed by the limit of right adjoints. Projections to the D vertices are jointly conservative (the C component is recovered by the right adjoints to the maps from C). Strong continuity preserves compact objects. A set of compact generators of each D therefore maps to compact generators of `D^n`. Finite colimits of κ-compact objects are κ-compact; this applies since C and D are κ-compact. The Ind lemma then gives κ-compactness of `(D^n)^ω`.
3. **Local surjectivity.** For κ-compact A, the pushout `P = Ind(A) ⊔_C D` has the same compact-generation argument, using both compactly generated outer vertices. It is κ-compact for the same finite-colimit reason. The map `Ind(A) → P` is fully faithful because it is the pushout of `C → D`. Writing `P = Ind(A')` gives an allowed cover `A → A'`, and its pushout cocone gives the required local lift, with its homotopy. No compact generation of C is needed.
4. **Representable-colimit variance.** Write `I = (C ↓ Ind)^κ`. A morphism `(A,φ) → (A',φ')` induces `Hom(A',−) → Hom(A,−)`. Thus
   \[
   \Phi_C\simeq\colim_{I^{\mathrm{op}}}\Hom(A,-),
   \qquad \Nat(\Phi_C,H_x)\simeq\lim_I H_x(A).
   \]
   The manuscript said the first colimit was over I. Changed it to **“over the opposite of this category”**. The subsequent displayed limit already has the correct variance. The category-of-elements terminology there is read as the left fibration associated to the covariant functor on `(Cat_perf)^κ`; the right-fibration convention for presheaves on its opposite instead gives `I^op`.
5. **Čech nerve of sheaves.** Sheaf limits are computed in presheaves, so the iterated fiber products are pointwise the mapping animae out of the iterated pushouts `D^n`. Full faithfulness of Ind then identifies them with representables. The Čech realization is a colimit **in sheaves**, which is enough since `H_x` is a sheaf and the sheaf inclusion is fully faithful. It need not be a pointwise colimit of presheaves.
6. **Canonical cone.** A map `x → F^cont(C)` gives the natural transformation whose component at `(A,φ)` is its composite with `F^cont(φ)`. Pulling this transformation back to the representable cover and its Čech nerve gives exactly the maps induced by the augmented conerve `C → D^•`. The descent equivalence uses those same maps. Thus the resulting equivalence is induced by the stated cone, not merely an abstract equivalence between its source and target. Initiality supplies compatibility with all A from the small subcategory.

**Proposed change beyond the correction made:** If desired, replace the imprecise left-fibration sentence by the explicit fiber-diagram argument in (1). No change of hypotheses is required.

## B6. Hypotheses for the right Kan extension

**Verdict: OK.**

**Sources checked:** `rem:Continuous_Extension_Kan_Hypotheses`, B5; [Efimov v4](https://arxiv.org/html/2405.12169v4), Theorem 8.16 (see A1 for its actual hypotheses); Wang, Theorem 7.17 and footnote 12 in the supplied PDF, printed p. 26.

The proof with a separate κ for each C does not use accessibility of F. Initiality of the small indexing category depends only on C, Ind, and compact generation of `Cat_perf`. Small limits in the target provide the pointwise small limit used in the argument. All remaining operations take place either in the stable target or in the small sheaf topos of animae, whose existence does not depend on presentability of the target.

Thus the theorem as stated, for a locally small stable category with small limits and an arbitrary localizing invariant F, is justified. The κ chosen for C need not work uniformly in C or be a cardinal of accessibility for F. This is a different argument from imposing accessibility to reduce the entire functor at once. Wang's footnote already says presentability is for convenience and accessibility suffices in his formulation.

**Proposed change:** None required. The tentative wording “does not seem to use” can be made definite after author review. The claim that restriction determines a localizing invariant also follows directly from the natural Calkin sequence and swindle, with no small-limit hypothesis.

## B7. Cartesian cube faces

**Verdict: problem, a projection typo, corrected; the formula and induction are correct.**

**Sources checked:** `lem:Cartesian_Cube_Faces`; [Ayala–Francis v4](https://arxiv.org/pdf/1702.02681v4), Example 2.4; Wang, Remark 7.11, printed p. 25.

The cylinder decomposition gives the displayed pullback of limits. More explicitly, mapping into that pullback parametrizes a cone on `X_0` over the nonempty subsets of S', a cone on `X_1` over all subsets of S', and the compatibility over the nonempty subsets. These are exactly the data of a cone on the punctured S-cube. The latter full-subset cone is determined by its map to `X_1(∅)`.

If `X_1` is cartesian, the map `X_1(∅) → lim X_1|_{P_{≠∅}(S')}` is an equivalence. Therefore the pullback's projection **to its first factor**, `lim X_0|_{P_{≠∅}(S')}`, is an equivalence. The text called it the right-hand projection. Changed this to **“the projection to the first factor”**.

The equivalence is compatible with the cone from `X(∅)`. The induction on `|S \ T|` then works: both slices have cartesian T-faces and satisfy the induction hypothesis. The nonempty-T assumption covers all the intended cases. Allowing T empty would also give a true but unhelpful statement (all vertices would have to be terminal); its exclusion is not itself a necessary mathematical repair.

**Proposed change:** Only the correction made.

## B8. Čech conerve totalization

**Verdict: OK.**

**Sources checked:** `lem:Cech_Conerve_Tot`, `lem:Cartesian_Cube_Faces`; [HA, 18 September 2017](https://www.math.ias.edu/~lurie/papers/HA.pdf), Lemma 1.2.4.17; Wang, Lemma 7.12, printed p. 25.

Each displayed two-dimensional face adjoins two separately indexed copies of y to z over x. The left vertical arrow is the pushout of f along `x → z`; the right vertical arrow is its further pushout along the top arrow, and hence is also a pushout of f. Pushout closure puts these arrows in W, and the stipulated pushout/pullback property makes the face cartesian. Fixing any pair `{i,j}` is possible because n ≥ 1 and `[n]` has n+1 elements.

The ordered-subset functor carries inclusions to the corresponding order-preserving injections, so the identification is one of diagrams, not just of vertices. Initiality from A4 computes the truncated totalization by the finite punctured cube. Finite limits and pushouts consequently suffice, even though the nerve of `Δ_{≤n}` itself is not a finite simplicial set.

The comparison cones identify every truncated totalization for n ≥ 1 with x, compatibly with restriction. They therefore give the full totalization. In fact these particular totalizations exist even without a general assumption of countable limits: apply `Hom(t,−)` and use the limit of the resulting constant tower of animae to verify the universal property of x. The cautious clause “if D admits these limits” is harmless, and there is no missing completeness assumption in the use for an arbitrary stable target in `prop:Localizing_Invariants_Descent`.

**Proposed change:** None. The last observation could be added if the later use without general completeness seems too implicit.

## B9. Eilenberg swindle

**Verdict: OK.**

**Sources checked:** `lem:Eilenberg_Swindle`, `ex:Localizing_Additive`, `ex:Localizing_Calkin`; Wang, Remark 7.2, printed p. 23. External comparison for the underlying notion of additivity: [Tamme v3](https://arxiv.org/pdf/1703.03331v3), Definition 16 and the split-exact-sequence step in the proof of Theorem 18.

The deduction does follow from the cited additivity. Apply it to the split sequence `A → A ⊕ A → A`. The resulting decomposition is compatible with the inclusions and projections. Hence F sends the diagonal to the diagonal and the direct-sum functor to the fold map. Expressing `u ⊕ v` as the composite of the diagonal, `u × v`, and the fold proves `F(u ⊕ v) = F(u) + F(v)` in the homotopy category of the stable target. Countable coproducts make T an exact functor. Cancellation then gives `id_{F(A)} = 0`, which implies `F(A) ≃ 0`.

**Proposed change:** No repair needed. An optional sentence is: “Apply additivity to the split sequence `A → A ⊕ A → A`, using the diagonal and fold functors.”

## B10. Remaining Chapter 8 material

**Verdict: OK, with explanatory points already recorded above.**

**Sources checked:** The whole chapter, especially `prop:Continuous_Extension_Localizing`, `prop:Continuous_Extension_Filtered_Colimits`, `thm:Continuous_Extension_Equivalence`, `lem:Ind_Kappa_Compact`, and their internal dependencies; Wang, Corollary 7.4, Propositions 7.5–7.6 and Theorem 7.7; [Efimov v4](https://arxiv.org/html/2405.12169v4), Theorem 8.10, for the comparison of scope in A1.

1. The localization and compactly generated comparison for the continuous extension use only the functorial Calkin sequence and the swindle. No accessibility is introduced there.
2. The filtered-colimit proof correctly uses the already established localizing property of `F^cont`; it does not assume the conclusion. Colimits of the Calkin sequences are short exact by the quoted internal proposition. In a stable target, the colimit functor on any existing diagram category preserves finite colimits and hence finite limits, so the top row is a fiber sequence under the stated assumptions.
3. The inverse identification in the extension theorem is natural both in the category and in the invariant, because it comes from the natural Calkin sequence and the zero middle term. Thus it proves an equivalence of functor categories, not just a bijection on objects. It actually establishes the unrestricted localizing-invariant equivalence before adding the λ-filtered condition.
4. `lem:Ind_Kappa_Compact` uses the full faithful adjunction and preservation of filtered colimits by `(-)^ω` correctly in both directions. No condition on κ beyond the stated regularity is being silently used there.
5. Pushout closure of κ-compact objects and full faithfulness supplies the singleton pretopology. Subcanonicity is tested in the ambient category, where the relevant conerve has the claimed limit; it does not require all ambient limits to stay κ-compact.

I found no further incorrect statement in Chapter 8. The weak wording and citation scope, the fiber-diagram explanation, and the automatic existence of these particular totalizations are the review points in A1–A2 and B5–B9. None calls for a rewritten proof.

## Minimal fixes made

1. `Chapters/08_Localizing_Invariants.tex`, proof of `thm:Continuous_Extension_Right_Kan`: changed the representable-colimit index to the **opposite** of the category of pairs.
2. `Chapters/A_Categorical_Background.tex`, proof of `lem:Cartesian_Cube_Faces`: identified the equivalence as the projection **to the first factor**.
3. `TODO.md`: marked the reviewed Talk 9 items “checked by Codex”, with references to this report. No checkbox was ticked. The deferred Bonn material was not marked checked.

## Validation

1. **ChkTeX:** Ran `chktex -q` on both changed TeX files. Both returned exit code 2 with existing diagnostics. Repeating the checks on pre-edit snapshots and comparing diagnostic kind, number, line and message gave exactly the same diagnostics: 108 in Chapter 8 and 187 in Appendix A. No new diagnostic was introduced. These include ChkTeX's complaints about the project's typed-label syntax; this review did not rewrite unrelated source to silence them.
2. **Full build:** Ran `latexmk -pdf -g -interaction=nonstopmode -halt-on-error "Efimov K-theory Notes.tex"` outside the sandbox, in the project directory. It completed successfully (exit code 0), running Biber once and pdfLaTeX three times, and produced the 149-page PDF. The final log has no undefined references, unresolved citations or multiply defined labels; Biber reports no warning or error. The two remaining package warnings concern memoir with fancyhdr and titlesec.
3. **Rendered output:** Inspected PDF pages 107 and 131 (printed pages 102 and 126), containing the two corrections. Both passages and their surrounding formulas render correctly.
4. **Change scope:** Compared the TeX files with snapshots taken before this review: exactly one line changed in each. `git diff --check` passes. All TODO checkbox states are unchanged.
