# Efimov K-theory notes – to-do list

Review of 4 November 2026: see `TODO-review.md` for arguments checked, corrections, and remaining author input. Checked boxes record this review, not independent human verification.

The [26 November Codex report](Review/codex-check-2026-11-26-report.md) follows the numbering in the handoff.

## Talk 10 (Roxanne Huang, 15.12.2026): sheaves on the real line and K-theory of products

1. [ ] Review [Sections 8.5 and 8.6](Chapters/08_Localizing_Invariants.tex), drafted by Claude and revised by Codex from `Talk 10.md`, Roxanne Huang's written notes and Efimov v4, §§8.4–8.5. Both applications follow §8.1 directly. Keep the general theory of sheaves for Chapter 9. (checked by Codex, 16.12.2026, [report](Review/codex-check-talk10-2026-12-16-report.md), Recommendation and §D).
   - [ ] Author review of the revised proofs, especially the pointwise finite sums in `lem:Rational_Graded_K_Equivalence`, chain covers in `prop:Gamma_Pullback`, and the passage from the right to the left orthogonal in `prop:Half_Line_SOD`. The original pair gives a recollement. The inclusion of the right orthogonal fails to be strongly continuous. Also check the reduction to idempotent completions in §8.6 and the example in `rem:K_Theory_Products_History`. (checked by Codex, 16.12.2026, report §§B1–B13).
   - [ ] The revised swindle is on compact objects. `Z` is not strongly continuous, as `rem:Skyscraper_Section` shows. The paragraph following `lem:Gamma_Sheaves` explains continuous stabilization. (checked by Codex, 16.12.2026, report §§A1, B3–B6).
   - [ ] References checked against Efimov v4, SAG, HTT, Kasprowski–Winges and Hebestreit–Lachmann–Steimle. In particular Efimov 8.18 is a proposition and 8.29 uses the opposite adjunctions. The text now points to Corollary 8.30 and gives the special case directly. (checked by Codex, 16.12.2026, report §§A1–A6).
   - [ ] The seminar schedule confirms 15 December 2026. Huang's handout is dated 14 December. (checked by Codex, 16.12.2026, report §A).

## Review before publication (9 December 2026)

- Reviewed the full change set, including Chapters 8 and 10 and Appendices B--C: no blocking mathematical issue found. See [the release review](Review/release-review-2026-12-09.md) for scope, publication fixes, and validation. Existing author-review tasks remain open.

## Talk 9 (Yiming Wang, 08.12.2026): localizing invariants of dualizable categories

1. [ ] [Chapter 8](Chapters/08_Localizing_Invariants.tex) written by Claude (08.12.2026) from Talk 9, Yiming Wang's written notes (`Notes/2026 December - Talk 9 - Yiming Wang.pdf`) and Mathew's fifth Bonn lecture. It proves `thm:Efimov_Continuous_Extension` (as `thm:Continuous_Extension_Equivalence` + `rem:Continuous_Extension_Accessible`) and Tamme excision (`thm:Tamme_Excision`, proof now in Section 8.2, for all localizing invariants, no accessibility). Cubes and Čech conerves went to a new appendix section `sec:Cubes_Cech`, as suggested in the talk notes. (checked by Codex, 09.12.2026; [report](Review/codex-check-talk9-2026-12-08-report.md), A1 and B1–B10).
   - [ ] AI-drafted, to check (Bastiaan): `lem:Pushout_Fully_Faithful_Cartesian` (pushouts along fully faithful functors are pullbacks; this answers the "I don't get this" in the talk notes), `prop:Localizing_Excision_Dualizable` and the proof of `thm:Tamme_Excision`, the reduction to κ-compact objects and the local surjectivity argument in `thm:Continuous_Extension_Right_Kan`, and the proofs of `lem:Cartesian_Cube_Faces` (via the mapping-cylinder decomposition of $\Pp_{\neq\varnothing}(S)$) and `lem:Cech_Conerve_Tot` (generalized to a class $W$ of morphisms, so that it also covers $\Cat_{\perf}$ and $\Pr^{\dual}$). (checked by Codex, B1–B5 and B7–B8; two minimal corrections made).
   - [ ] `rem:Continuous_Extension_Kan_Hypotheses` (Claude's observation): the right Kan extension theorem seems to need neither presentability of $\Ee$ nor accessibility of $F$ (Wang assumes both), since $\kappa$ can be chosen with $C$ $\kappa$-compact. Please check this. (checked by Codex, B6: the weaker hypotheses suffice).
   - [ ] References (checked by Codex, A1–A6; precise citation proposals in the report): Efimov, Theorem 3.6 for `thm:Dualizable_Kappa_Compact` (number taken from Wang's notes; check against v4); Efimov, Proposition 8.11 for `prop:Localizing_Excision_Dualizable`; HTT Section 6.2.3 for sheaves on a pretopology with single-morphism covers and for locally surjective maps being effective epimorphisms (pin down the exact statements); HTT Theorem 4.1.3.1 (Quillen's Theorem A); HA Lemma 1.2.4.17 (initiality of $\Pp_{\neq\varnothing}([n])\to\simp_{\le n}$, number from Wang's notes); Ayala--Francis, Example 2.4 (mapping cylinders, used for posets).
   - [ ] Transcription points resolved: the face criterion for cubes needs the subset $T$ to be nonempty (the talk notes say "strict subset"); the closure of short exact sequences under filtered colimits is `prop:Filtered_Colimits_Fully_Faithful`(2); the Ramzi--Sosnilo--Winges reference for pushouts of fully faithful functors is replaced by `prop:Pushouts_Fully_Faithful`. (checked by Codex, B1, B7–B8 and B10; nonempty T is a sufficient restriction, not a necessary one).
   - [ ] Changed in Chapter 1: the Eilenberg swindle kills $F(C^{\omega_1})$ for *every* localizing invariant (the text said "for many"); the extension theorem is now proved in Chapter 8 rather than only cited. (checked by Codex, A1, B9–B10).
   - [ ] Codex's report applied (Claude, 09.12.2026): Ramzi Theorem 3.1 added; "cf." for Efimov Proposition 8.11 (Efimov assumes accessibility); HTT Section 6.2.3 replaced by Topos notes Proposition 6.15 and Lemma 6.17 and HTT Corollary 6.2.3.5; Efimov Theorem 8.16 cited and wording made definite in `rem:Continuous_Extension_Kan_Hypotheses`. AI-drafted additions to check (Bastiaan): the basis argument for sieves in `constr:Fully_Faithful_Topology` (from Codex's report, A2); the fiber-diagram argument for initiality in `thm:Continuous_Extension_Right_Kan` (B5); the canonical-map sentence in `prop:Localizing_Invariants_Descent` (B4); the split-sequence step in `lem:Eilenberg_Swindle` (B9). The Topos notes' numbering is from the 19.11.2026 version.
   - [ ] Bonn material deliberately not included here: Efimov's Lecture 9 on localizing motives of dualizable categories and internal Homs (`Notes/24 37`, Lecture 9) — could become a later section; Efimov's Lecture 6 on sheaves belongs in Chapter 9.

## Talk 8 (Marc Hoyois, 01.12.2026): recollements and flatness

- Section B.4 exposition (10.12.2026), following Bastiaan: introduced the individual reflection functors before Theorem B.10 and shortened its statement to their assembly into a 2-functor under closure under pasting. Moved compatibility with preserved subcategories and its justification to `rem:Reflections_And_Subfunctors` immediately after the proof; updated the use in Chapter 10. The mathematical hypotheses and existing author-review tasks are unchanged.

- Exposition revision (10.12.2026), following Bastiaan: Section 10.2 works directly in `\Fun^{\lim}(E\catop,C)`, writes `F_E(a)` for the reflection of `F\circ a`, and introduces tensor-product notation after the composition argument. Proposition 10.7 now states only the stable result, directly in terms of `E\otimes^{\acc}-`; the limit-preserving functor model appears in its proof, and the unstable result remains in the subsequent remark. Removed the inclusion symbols `j_C`, `j_E`, etc. from this section. Lemma 10.3 and its applications now use `i_C`, `i_C^R`, `i_C^{RR}`, `i_D` and `i_D^R`, matching the gluing notation; the proof spells out `i_D` for general accessible `F` and its full faithfulness when `F` preserves the initial object. The composition proof writes `u^R` for the right adjoint of `u`. Throughout Chapter 10, the fixed tensor coefficient is now `E`; composable functors are `B --G--> C --F--> D`, with comma category `T_{G,F}` and comparison `(FG)_E -> F_E \circ G_E`. The existing author-review tasks remain open.

0. [ ] **Restructuring (Claude, 09.12.2026): Chapter 10 no longer depends on the higher categories notes.** New [Appendix B](Chapters/B_Presentable_Two_Category.tex) (`app:Presentable_Two_Category`): 2-categories, Pr^acc, straightening for fibrations of 2-categories (Abellán–Gagna–Haugseng), tensoring right adjoints as a 2-functor by postcomposition, and the universal-arrow principle `thm:Universal_Arrows_Two_Functor` with a new coherent proof by straightening (AI-drafted, author review needed). Chapter 10 rewritten: no 2-functor on left adjoints, mate transported via right adjoints and conjugates (`lem:Tensor_Of_AB6_Square`). Old Appendix B is now [Appendix C](Chapters/C_Flatness_Via_Recollements.tex), with the left-adjoint 2-functor and `lem:Tensor_Adjoint_Compatibility` moved there; `prop:Flatness_Binary_Compositors` now only states (1)⇔(2), with (2)⇒(1) via Chapter 10. `lem:Two_Functors_And_Adjunction_Data` moved from Appendix A to Appendix B.
   - [ ] Mathematical and reference audit (checked by Codex, 09.12.2026, [report](Review/codex-check-flatness-appendixB-2026-12-09-report.md), §§A1–A7 and B1–B20). The coherent universal-arrow argument and Chapter 10 pass the checks after the local corrections listed in §D; author review remains open. Full build passed; validation is recorded in §C.
   - [ ] Citation history corrected: AGH Theorem 5.3.6 DOES exist in arXiv v1 (p. 68). Theorem 4.3.6 / Corollary 4.3.7 are the correct numbers in arXiv v2 (p. 63) and the published Selecta version (pp. 78–79). (checked by Codex, 09.12.2026, report §A1).
   - [ ] To check (references written from memory by Claude): Gepner–Haugseng Section 7 for self-enrichment of Cat and Fun(K,–) as a 2-functor; HTT Proposition 5.2.4.2 (partial left adjoints); Ayala–Francis Lemmas 4.1–4.2 (mapping bifunctor of a cocartesian fibration over [1]); AGH Theorem 3.2.8 and Propositions 3.2.14–3.2.15 (numbers checked online in arXiv v2, content of the value on 1-cells and of morphisms of fibrations not verified); naturality of AGH Corollary 4.3.7 in 2-functors (used in Appendix C). (checked by Codex, 09.12.2026, report §§A1–A6; the additional argument proposed in §A2 has now been inserted into Appendix B).
   - [ ] Appendix C, `lem:Accessible_Segal_Presentation`: the passage from global to internal univalence is now justified using the internal category of coherent equivalence data. (Added by Codex, 09.12.2026, from report §B17; author review remains open.)
   - [ ] Author review of the internal-univalence argument added in Appendix C (09.12.2026), checked again in report §F2. The model-specific postcomposition argument and its recheck in §§A2 and F1 are superseded: Appendix B now uses the intrinsic enriched adjunction $K\times-\dashv\Fun(K,-)$, following Bastiaan. The $2$-categories use `\bbCat`, `\widehat{\bbCat}`, `\bbPrL`, `\bbPrR` and related notation; underlying categories keep the ordinary notation.
   - Reflowed the long Hom-equivalence display in `lem:Right_Tensor_As_Postcomposition` onto two aligned lines (Codex, 09.12.2026); see report §E for the rebuild and layout check.
   - [ ] Apply the same model-independent exposition convention to the two earlier passages found in the notes: the size-of-diagram definition in Appendix A and the filtered-colimit explanation in Chapter 7. These are outside the current Chapter 10 / Appendix B exposition pass.
   - The items below about citing the higher categories notes by label, refreshing their numbering and replacing them by Animarium tags are obsolete since 09.12.2026: those notes are no longer cited.

- [ ] Author review of the revised universal-arrow exposition (09.12.2026): former Sections 10.3–10.5 are now Section 10.3, with three subsections. The notation is `D\otimes^{\acc}F`; its introduction explicitly postpones functoriality in `F`. The new comma-category lemma and universal-arrow proposition separate presentability from the construction of the natural transformation and its universal property. The diagram depicts a partial left adjoint to `j_E`, defined at `F\circ j_C(a)`, and does not assert a global reflection. The mathematical construction is unchanged; the rewritten proofs remain AI-drafted pending author review.

- [ ] Author review of the coherent tensor identifications in Section 10.2 (09.12.2026): the right action is now defined by transport across adjoint duality. `lem:Right_Tensor_As_Postcomposition` constructs its equivalence with postcomposition by transporting and currying the entire family of elementary-tensor transformations. `lem:Tensor_Adjoint_Compatibility` identifies the restricted 2-functors on `Pr^{LR}` using adjunctions internal to `PrL` and naturality of adjoint duality. The cited input is Abellán–Gagna–Haugseng, arXiv v1, Theorem 5.3.6 (statement checked against the source). The restriction argument in Subsection 10.3.3 now uses transport of 2-functors explicitly. This replaces the earlier formulation that compressed coherent identifications into pointwise statements; the new proofs are AI-drafted and the independent review of the full flatness proof remains open.

0. [ ] **Citations of the *Higher category theory* notes by label (Claude, 03.12.2026).** The five citations of `Cnossen_Higher_Category_Theory` in Chapter 10 and Appendix B now give the HCT label (`def:Normalized_Oplax_And_Lax_Functors`, `prop:Normalized_Functor_Recognition`, `lem:Universal_Arrows_And_Pasting`, `prop:Completeness_For_Enrichment_In_n_Categories`, `con:Monoidal_Two_Category_PrL`) instead of a number, because Chapter 2 of the HCT notes is being reorganized. Replace them by Animarium tags once those are allocated for the HCT notes. After the reorganization, check that the universal-arrows lemma still has the form used in `prop:Flatness_Universal_Extension` (2-functor, lax transformation with universal cells, uniqueness). The new HCT chapter will also show that universal arrows give a normalized oplax functor without the pasting hypothesis; this may shorten Appendix B and the remark after the proof.
1. [ ] Bastiaan’s independent review of the flatness proof remains open. The [nine-page Chapter 10](Chapters/10_Flatness.tex) uses universal arrows, and [Appendix C](Chapters/C_Flatness_Via_Recollements.tex) gives the original recollement proof. The stable and unstable hypotheses, the orientation of squares, the modifications over a given cell, and the identification of the flag compositor with the last vertex of the comma unit were checked by Codex on 2 December. [Restructuring report](Review/codex-flatness-shortcut-2026-12-02-report.md)
   - Exposition pass on the universal-arrow version (Claude, 02.12.2026): restored the chapter overview and the explanation of why one cannot simply tensor the (AB6) comparison map; added a paragraph on the original recollement proof (Appendix B) and Efimov v3/v4; opening paragraphs for Sections 10.3 and 10.5; restated `prop:Flatness_Universal_Extension` with explicit hypotheses for the unstable and stable cases; made explicit in the conclusion why flatness gives the hypothesis (the insertion $u$ is between stable categories). No mathematical changes.
   - [x] Updated the reference to `lem:Universal_Arrows_And_Pasting` against the compiled higher categories notes after their chapter reorganization (03.12.2026): Lemma 2.10. The AI-drafted proof still awaits author review, now also recorded in the higher categories `TODO.md`.
   - Style pass (Claude, 01.12.2026): tab indentation and label layout as in the other chapters; opening paragraphs for every section; chapter introduction rewritten; added the explanation from the talk why one cannot simply tensor the (AB6) square (two unrelated functorialities); split off `sec:Accessible_Two_Category` (the 2-category $\Pr^{acc}_{st}$, its Segal presentation $N_\bullet$, and $B_L$, $B_R$, moved from the tensoring section); Efimov citation in the theorem header; references to the higher categories notes now via the new bib entry `Cnossen_Higher_Category_Theory`; (mapping animae: since 02.12.2026 always $\Hom$, never $\Map$, throughout the notes); added `rem:Flatness_Unstable` (Marc's remark that stability is inessential; transcription uncertain, not proved). Proofs only lightly reworded, no mathematical changes intended.
   - [ ] Full proof revision checked by Codex on 2 December. The [point-by-point report](Review/codex-flatness-proofs-2026-12-02-report.md) covers the flag presentation, both adjoint restrictions, normalization and the (AB6) mate. The stable argument awaits Bastiaan’s review.
   - The unstable criterion and the interval obstruction were checked by Codex. The common proof for the stable and unstable cases is now Proposition 10.6.
   - [ ] Corollary A.32: replaced the incorrect mapping-anima copower with spectral Yoneda on compact generators and the pointwise adjunction for the action of spectra (checked by Codex).
   - Readability rewrite (Claude, 02.12.2026): whole chapter rewritten without changing the mathematics. $N_\bullet$ renamed to $\Str_\bullet$ (new `def:Accessible_Strings`, "accessible strings"); $B_L$, $B_R$, $B_{acc}$ replaced by $D\otimes-$, $D\otimes^{\mathrm R}-$, $D\otimes^{acc}-$; $U_M(E)$ by $\Fun_{[n]}(M,E)$; $E_T$ by $\operatorname{str}(T)$ ("the string of $T$"); $T[\alpha]$ by $\alpha^*T$; $P_r$, $Q_r$ by $\tau_{\le r}$, $\tau_{>r}$; $\mathcal F$ by $\mathrm{Flag}$; presentable categories no longer called $X$. The (AB6) square is now displayed in Section 10.1 (new `eq:Flatness_AB6_Square`) with all corners and functors written out, also in Section 10.6; the misleading sentence about obtaining the square for $X$ by tensoring is replaced by an explanation of what can and cannot be tensored. The appendix section `sec:Cartesian_Strings_And_Tensors` was rewritten in the same way afterwards (AI-drafted proofs, to check).
   - [ ] No presentation of $D$ any more (Claude, 02.12.2026, from Codex's [report](Review/codex-flatness-no-presentation-2026-12-02-report.md) and drafts in `Review/flatness/no-presentation/`): $D\otimes-$ on left adjoints now comes from the symmetric monoidal 2-category $\PrL$ (`Cnossen_Higher_Category_Theory`, Construction 5.5), $D\otimes^{R}-$ is postcomposition on limit-preserving functors (Haine, Recollection 1.14), and their compatibility is proved via $\Hom(d\otimes e,Y)\simeq\Hom(e,Y(d))$. Rewrote `constr:Tensor_On_Adjoint_Strings`, the proof of `prop:Accessible_Tensor_Restrictions` (left case: tensor the lax cone $\operatorname{str}(T)\to T$ in $\PrLst$; right case: postcomposition) and Section 10.7 (now via the universal arrow \eqref{eq:Tensor_Universal_Arrow}, built from the comma category as $F_D=(D\otimes^R q)(D\otimes s)$). Removed `eq:Tensor_Presheaf_Square` and the now unused appendix lemma `lem:Localization_Of_Cartesian_Strings`. The integrated drafts were the starting point for the restructuring above.
     - Haine’s Recollection 1.14 and Observations 2.9–2.10 were checked by Codex in the published JPAA version, now specified in the text.
     - The main proof works directly in the locally full Hom categories of accessible functors. Appendix B uses the Segal presentation for the additional oplax structure. The comparison with the adjoint subcategories is explained there (checked by Codex).
   - [x] Refreshed the numerical citations to the higher categories notes against their compiled labels (03.12.2026): Definition 2.1, Proposition 2.3 and Construction 6.5. Proposition 1.39 is unchanged.
   - [ ] Replace the numerical citations to the higher categories notes with permanent Animarium references once tags are assigned.
2. [ ] Chapter 2, recollements (Claude, 01.12.2026): `def:Recollement`, `lem:Recollement_Strong_Continuity` (AI-drafted proof), `ex:Recollement_Sheaves` (the counterexample to strong continuity of $i_*$ on $\R$ with $Z = \{0\}$ is AI-drafted), `ex:Beilinson_P1`.
   - [ ] Terminology: the notes' "recollement" is an SOD whose inclusion $i_C$ need not be strongly continuous; compare with HA A.8 and BBD (not checked).
   - [ ] `ex:Beilinson_P1`: find a reference for generation (Beilinson; for a general qcqs base, e.g. Thomason's projective bundle theorem). Written from memory.
   - [ ] `ex:Recollement_Sheaves`: full faithfulness of $i_*$ and $j_!$ and the cofiber sequence for sheaves of spectra on an arbitrary topological space (no hypercompleteness): add a reference (e.g. HTT 7.3.2), not checked.
3. [ ] Chapter 5, shift switch: the gluing $C \oplus_F D$ now uses arrows $x \to \Sigma F(y)$, so that $i_C^Ri_D \simeq F$ (as in Talk 8 and, up to the identification $(x,y,u) \mapsto (\Omega x,y,\Omega u)$, Efimov's Definition 1.1). Adjusted `prop:Gluing_Dualizable` and `prop:SOD_As_Gluing`; the latter is now stated for recollements (accessible $F$), proof adapted by Claude. Check that DKSS, Propositions 2.2.11(1a) and 2.3.3(a), cover recollements and not only semiorthogonal decompositions with colimit-preserving gluing functor (now cited with "cf.").

## Talk 7 (24 November 2026)

1. [x] Incorporated Christoph Winges’s lecture in Chapter 7 (Codex). Checked the limit addendum against Efimov, Theorem 2.91, the two product formulas for ind-objects against Proposition 2.99 and Corollary 2.100, and the dual localization argument against Lemma 2.104 and Proposition 2.105.
2. [x] Style-and-merge pass (Claude, 25.11.2026): cite `lem:Compact_Iff_Yhat_Is_Y` instead of reproving it; notation and spacing as in the rest of the notes; stated the duality facts (`lem:Duality_Localizations`) and Efimov's Lemma 2.104 (`lem:Dual_Product_Embedding`) explicitly; citation of Efimov Prop 2.103 for `cor:Products_Dualizable_Calkin`; added Kasprowski–Winges to the bibliography (publication details checked online); removed "In the talk, ..." remarks that only recorded omissions of a talk.
3. [ ] AI-drafted proofs in Sections 7.5–7.6 to check (Bastiaan), in particular:
   - [ ] `prop:Exact_Products_AB6_Dualizable`: the commutation of the square via the mate (Efimov's Lemma 2.104(2) only shows that the image lands in the right place; this resolves the "canonical functor" question from the talk), in particular the identification of `α_ψ` with the counit map. (checked by Codex, B2).
   - [ ] `thm:General_Limits_Dualizable`, Step 3: fully faithfulness of `Ind(lim B_i) → lim^dual Ind(B_i)`. (checked by Codex, B4).
   - [ ] `lem:Dual_Product_Embedding`: homological epimorphisms are self-dual (`p` homological epi ⇒ `p^op` homological epi) via "homological epi = epi in Cat_perf". (checked by Codex, B3).
4. [ ] References from memory, not yet checked against the source: HTT Proposition 5.5.7.10 (PrL_κ ≃ small categories with κ-small colimits) and the claim that limits there are computed in Cat (`thm:General_Limits_Dualizable`, Step 1); Kasprowski–Winges, Lemma 5.2 (number taken from Efimov). (Efimov, Proposition 1.4(3), for compact generation of Cat_perf: checked in v4.) (checked by Codex, A1–A2).

## Bonn lectures 5 and 7 added to Chapters 5 and 7 (26.11.2026)

- [ ] AI-drafted, to check: `prop:SOD_As_Gluing` (in particular the 'direct check' that Φ induces the identification on maps from the image of C to the image of D); `prop:Calkin_Mapping_Spectra`; `prop:Pushouts_Fully_Faithful` and `cor:Pushout_Short_Exact`; `prop:Ind_Compact_Adjunction`; `cor:Dualizable_Limit_Generators`; `rem:Dualizable_Limits_Further`. (checked by Codex, B1 and B5–B7).
- [ ] References: DKSS, Section 2.2 for SOD = gluing (section number from the arXiv table of contents; exact statement not checked; journal volume of Math. Z. not recorded). Ramzi, Theorems 3.4 and 3.7 checked in v1. (checked by Codex, A3–A4).
- [ ] Added Mathew’s rational generators to `cor:Dualizable_Limit_Generators` and full faithfulness for finite diagrams as `cor:Finite_Dualizable_Limits_Fully_Faithful`, both with proofs (checked by Codex, A6–A7).
- [ ] Item 6 (Clausen's construction (C,S)^dual) deferred.

## Comments of 25.11.2026

- [ ] `thm:K_Unit_Day_Convolution`: explanation and proof sketch rewritten (Claude, AI-drafted) – please check; uses without reference that tensoring with a fixed object of Cat_perf preserves short exact sequences. (checked by Codex, B9, conditional on the non-finitary universal property).

- [ ] Prove `thm:Tamme_Excision` in Chapter 8 via `prop:Dualizable_Pullbacks`(2) and the continuous extension (Efimov, Prop 8.11), once the continuous extension is set up there for accessible targets (Efimov, Thm 8.10). Chapter 2 now only sketches this and summarizes Tamme's lax-pullback proof in `rem:Tamme_Lax_Pullback_Proof`; the statement in Chapter 2 is Tamme's general one. (checked by Codex, A5, references only).

## Whole-manuscript review

The consecutive reading is recorded in [Review/README.md](Review/README.md), with a [claim ledger](Review/claim-ledger.md) and [forward-reference inventory](Review/forward-references.md). The subsequent repairs and chapter moves are recorded in [Review/repair-and-restructuring.md](Review/repair-and-restructuring.md). The original audit is historical; current statuses are in the ledger and `Review/resolutions.json`. Chapter numbers in the older checklist below refer to the pre-restructuring edition; result labels remain stable.

1. [x] Read all written chapters and Appendix A, and inspect the Preface and planned chapters.
2. [x] Inventory theorem-like statements, explicitly assigned proofs, narrative segments, citations and explicit dependencies, with source hashes.
3. [x] Record correctness issues, missing explanations, density problems and a proposed reading order.
4. [x] Repair C01–C10, including the Verdier-localization distinction, module handedness, omega_1-generation argument and rigidification universal property.
5. [x] Resolve C11–C13 by supplying explanations, correcting hypotheses or explicitly qualifying imported claims. The h-unital converse now includes surjectivity on pi_0. The lecture-only formulas and non-finitary universal property retain the source limitations recorded in the ledger.
6. [x] Implement S01–S03, update the Preface and web registry, and reread the moved blocks and transitions. Keep omega_1-generation in Chapter 3 because Chapter 4 depends on it.
7. [x] Complete the broader exposition pass E01–E07: proof strategies, a localization terminology table, shorter previews, reordered technical remarks, and more evenly structured analytic examples. See [the exposition report](Review/exposition-pass.md). This is an editorial pass, not renewed verification of all claims.

## Use of generative AI
- [x] Integrate the account of AI assistance into the Preface, distinguishing conversion and reorganization of lecture notes from added exposition and proofs. The chapter-by-chapter source notes identify additions from the literature, and the Preface states that some added arguments still require checking.

## Claims to verify or soften (Chapter 1)
- [x] `Shv(ℝⁿ; Sp)` has no nonzero compact objects: now cites Neeman (Doc. Math. 2001), Thm 0.1, and Efimov, *Large categories*, Prop 10.17.
- [x] "Every dualizable category is of the form `D(A → B)`": no reference found in Efimov's papers; added a proof (`prop:Every_Dualizable_Kernel`, Chapter 4, AI-drafted – please check).
- [x] Description of `Nuc(R)` in Chapter 1: replaced by Efimov's presentation Nuc^CS(R^∧_I) ≃ D(End_R(P) → Calk^top_R(P)) (*Inverse limits*, Cor 7.7).
- [x] Kerz–Strunk–Tamme: replaced the purported derivation by motivation and explicitly separated pro-descent from the missing formal-gluing argument.

## Citation numbers to check
- [x] HTT: all numbers checked against the version on Lurie's webpage; fixed 5.5.3.18 (a Theorem), compact-unit reference is Cor 7.3.4.12.
- [x] HA: checked; 1.1.3.7 is a Corollary (fixed); 7.1.2.1 (Schwede–Shipley) added.
- [x] Nikolaus–Scholze: Theorem I.3.3 and Proposition I.3.5 checked.
- [x] Kelly–Street: now cites Section 2.2, Propositions 2.1 and 2.2.
- [x] Hermitian K-theory II: now cites Lemma A.1.8 / Prop A.1.9 (Verdier sequences) and Thm A.5.1 / Cor A.5.10 (Tate classification).
- [x] Efimov: Sections 1.4, 1.9, 1.13 – replaced by exact numbers from arXiv v4 (all `Efimov_Large_Categories` numbers in the chapters now refer to v4; consider adding `version = {4}` to the bib entry).

## Bibliography
- [x] Gaitsgory–Rozenblyum: numbers checked (Ch. 1, Def 9.1.2, Lemma 9.1.5, Cor 9.1.7, §9.2.1).
- [x] Use 2026 for the two Clausen–Scholze arXiv postings and record the original lecture dates in note fields, as agreed by Bastiaan.
- [x] `Johnstone_Joyal_Continuous_Categories`: page numbers added (255–296).
- [x] Publication details of all bib entries added in this project checked online (Crossref, publisher pages, library catalogues): Krause, Gabber–Ramero, Thomason–Trobaugh, Suslin–Wodzicki, Kerz–Strunk–Tamme, Borel–Serre, Thomason, Barwick, Johnstone–Joyal, Gierz et al., Tamme, Land–Tamme, Keller, Milnor, Neeman, Hennion.
- [x] `Cnossen_StableHomotopy`, Section "Symmetric monoidal duality": checked; the criterion used in Appendix A is Corollary 11.1.13 (`cor:Characterization_Dualizable_Objects`) in the current draft. Cited by section name since the draft numbering may still change.

## Chapter 2 – parts to read closely
- [x] Checked `prop:SOD_From_Short_Exact`; corrected the coreflective-localization terminology in the dual argument.
- [x] Added the comma-category proof of cofinality in `rem:Calkin_Mapping_Spectra`.
- [x] Tamme excision: replaced the continuous-K-theory argument with Tamme's lax-pullback proof, which applies to invariants valued in any stable category. See C08 in the repair report.
- [x] Added Ramzi’s thesis, p. 115, footnote 19, for the non-finitary universal property. This explicitly states the generalization but does not prove it; a self-contained proof remains optional future work.

## Chapter 3
- [ ] Alternative kernel proof of `thm:Compactly_Assembled_Omega_1` (checked by Codex, B10).
- [x] Reviewed the Tate-extension and nondualizable-extension proofs against the cited results. Corrected the preceding setup: ordinary semiorthogonality does not imply that both inclusions are strongly continuous. See `TODO-review.md`.

## Chapter 5 (Talk 4) – to check
- [x] Reviewed the four flagged compact-morphism, Milnor-sequence, identity, and counit arguments. No further gap found; details in `TODO-review.md`.
- [x] Added a proof of (AB6) in sets and animae, including the use of choice and the reduction to homotopy groups. (checked by Codex, B8, the adjacent diagonal remark).
- [x] Retained the established notation `\colim` for `Ind(C) → C`; changing it to the talk’s `k` would add no mathematical content.
- [x] Reviewed rational interpolation and the compact-middle-object hypothesis in `prop:Nuclear_Rigid`; made the sequential-limit coherence argument explicit.

## Talks 5 and 6 (Anton Zakrewski, 10.11.2026; Jacopo Mazzei, 17.11.2026)

Reviewed on 19 November 2026. See [the proof and reference report](Review/talks-5-6-proof-checks.md). These checks are a critical reading, not formal verification.

1. [x] Check Chapter 7 and Chapter 4's automatic-dualizability section. Reviewed the proofs and their dependencies; expanded the coherent filtered-colimit construction, the canonical cocone and compatibility with adjunction units.
2. [x] Supply the higher coherences of continuous Calkin functoriality using mates and functorial cofibers.
3. [x] Check semiorthogonal decompositions, strong continuity of projections, both functor-category decompositions and dualizable pullbacks. Made the general stable-category setting explicit; no presentability assertion about Fun^LL is needed. The order of the pieces and the suspension in the gluing convention are correct.
4. [x] Verify HTT: use Remark 5.4.7.13 for limit closure of categories with specified colimits and colimit-preserving functors, rather than Proposition 5.4.7.11 alone.
5. [x] Verify Ramzi's Lemma A.21, Addendum A.22 and Proposition A.26. The arXiv history still lists only v1; no renumbering was found.
6. [x] Verify Efimov's cited results against v4, including the set-generation assertion at the end of Section 1.3.
7. [x] Explain finite-limit/filtered-colimit commutation in Cat_perf, preservation of filtered colimits by the core, and conservativity of the core on stable categories. Added the shear/retract argument for the latter.
8. [x] Keep prop:Q_Exhaustion as the left-continuous refinement needed for the largest dualizable subcategory. Its proof uses prop:Compact_Interpolation(3), without repeating the interpolation construction.
9. [x] Speaker of Talk 6: Jacopo Mazzei. The raw notation Cat^pnt is interpreted as small stable categories; the precise size-independent version used in the proofs is now explicit in rem:SOD_Small.

## Later chapters
- [x] Mathew’s almost, perfect-field, and sheaf examples are already present in Chapter 4; supplied the missing homological-epimorphism references.
- [x] Added the dualizability criterion and gluing construction in Chapter 2, with the strong-continuity hypothesis explicit (Efimov, Propositions 2.76–2.77).
- [x] Located the existing Bonn transcription in `Notes/24 37 - Dualizable categories.tex`, covering ten lectures and three exercise sessions. Checked the endings against both scans; this was not a new page-by-page audit.
- [x] Bonn speakers checked against the handwritten scan and Chowdhury’s notes by content: Mathew gave Talks 1, 2, 3, 5, 7; Efimov gave Talks 4, 6, 8, 9, 10. Corrected the erroneous Efimov attribution for Talk 5. No speaker ambiguity remains; evidence in `TODO-review.md`.
- [ ] Resolve the substantive mathematical/transcription uncertainties in the Bonn notes listed in `TODO-review.md`.

## Chapter 4 (Talk 3) – to check
- [x] Reviewed `prop:Nuclear_Basics` and both interleaving lemmas under the stated hypotheses, including the retract/telescope argument.
- [x] Retain the tensor-closure hypothesis in `prop:Nuclear_Basics`(1)(c), as agreed by Bastiaan. This characterization is added exposition, not a stronger statement recorded in Talk 3.
- [x] Replaced “glued from localizations” by the precise smashing-kernel assertion (Neeman); added Bhatt–Scholze references for perfect and perfectoid surjections.
- [x] `prop:Almost_Derived_Category`: Serre quotient vs Verdier quotient now cites Krause, *Localization theory for triangulated categories*, §7.7.
- [x] Equivalence of the rigidity definitions in Chapters 1 and 4: short argument added to the remark after `def:Rigid_Category_Detailed`.
- [x] `rem:Trace_Class_Basics`(3): proof added (`lem:Identity_Trace_Class`, idempotent-splitting argument).
- [x] `thm:Rigid_Trace_Class`: Ramzi references for the hard implications added; (3) ⇒ (1) holds with the dualizability hypothesis (noted in the text).
- [x] Ramzi, *Locally rigid ∞-categories*: numbers checked against v1 and v2 PDFs; the notes now cite v2 numbering. Consider `version = {2}` in the bib.
- [x] `ex:Shv_Compact_Hausdorff_Rigid`: references complete (KNP Prop 2.8.7, HTT Cor 7.3.4.12).
- [x] Section 4.5 (nuclear modules): exact numbers from Efimov's *Localizing invariants of inverse limits* (v2) added; fixed "Section 6" → Section 7.2, added the Noetherian hypothesis for lim K(R/I^n).
- [x] Andreychev's thesis: checked. Efimov's "Satz 3.8" is Lemma 3.8 (C(S,R) nuclear); Korollar 3.14 correct. Rational descent in Chapter 1 now cites Satz 4.2 (Nuk) and Satz 5.12 (Nisnevich descent for F^cont), with the sheafy analytic hypothesis added.
- [x] Added the Hochschild-homology obstruction to compact generation for `Nuc^CS(Z_p)`, following Efimov, Corollary 7.20(i) and the discussion after Remark 7.21.
- [x] `ex:Nuclear_Banach`: rewritten with references (Andreychev Lemma 3.8; Clausen–Scholze, *Analytic geometry*, Thm 14.10).
- [x] Keep the liquid operator-algebra formula in Chapter 6 with direct attribution to Clausen’s third lecture (19 July 2023). The independent proof question is recorded below.

## Lecture-model proof checks (19 November 2026)

1. [x] Prove the intrinsic compact-operator model, including stable closure, module handedness and strong continuity of its monoidal structure. The [proof-check report](Review/lecture-model-proof-checks.md) preserves the complete former Chapter 5 argument. (checked by Codex, B11, archived argument).
2. [x] Prove that the all-Schatten ideal is flat and idempotent, and construct its kernel and Hilbert telescope model with strongly continuous multiplication. (checked by Codex, B11, archived argument).
3. [ ] Prove that realization of the all-Schatten kernel in derived liquid modules is fully faithful with essential image the rigidification. The precise missing statements and an invalid shortcut are recorded in [the proof-check report](Review/lecture-model-proof-checks.md).

- Animarium release of 26 November 2026. The former Chapter 5 operator-ideal entry, its section anchor, and [tag 11BC](https://animarium.org/tag/11BC/) carry withdrawal notices directing readers to the compact-operator and liquid-module examples. The release also updates the Chapter 5 numbering.
- The same release preserves the former Chapter 6 section fragments for `ex:Nuclear_Solid`, `ex:Nuclear_Banach`, `ex:Nuclear_Liquid_Gaseous`, `rem:Nuclear_Descent`, and `rem:Rigidification_Via_Idempotent_Ideals`. The old Chapter 3 localization-sequences section links to its proposition in the section on dualizable categories.
