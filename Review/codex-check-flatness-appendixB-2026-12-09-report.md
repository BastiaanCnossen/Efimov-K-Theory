# Chapter 10 and Appendices B–C: mathematical and reference audit

Checked by Codex on 9 December 2026 against the working-tree manuscript and the sources identified below. This report follows the numbering of `codex-check-flatness-2026-12-09.md`. **OK** means that the stated check passed, not that the author-review checkbox may be ticked. **problem** distinguishes a defect in the original text or citation from a false mathematical conclusion. During the initial audit, no proof was substantially rewritten. The user-requested additions and rebuild are recorded in §E below. No commit or push was made.

## Findings

1. The universal-arrow construction by straightening works at the level of genuine (∞,2)-categories. The comma-category argument, closure under pasting, and transport of the (AB6) mate give a sound route through Chapter 10. I found no obstruction requiring a presentation of D or a cardinal-dependent model of D.
2. The handoff's claim that AGH Theorem 5.3.6 does not exist in arXiv v1 is false. It is the mate theorem on printed page 68 of v1. The current v2 and published citations are nevertheless correct. I corrected the newly inserted TODO entry and Appendix C's source comment.
3. I corrected the ill-typed adjoint-duality formula in Appendix C, the empty-index sentence in the (AB6) transport lemma, the citation of Efimov 5.5 as a proposition, and a stale promise in Appendix C's section introduction. The complete edit list is in §D.
4. Two background passages deserve an explicit argument before publication: the passage from self-enrichment to the postcomposition 2-functor (§A2), and the passage from global to internal univalence (§B17). Concrete additions are proposed below. These are not counterexamples to the claims.

## A. Source verification

All page numbers below are **printed page numbers**, not PDF offsets. All online sources were accessed on 9 December 2026. A versioned arXiv source is not being silently identified with the journal edition.

### A1. Abellán–Gagna–Haugseng

**OK** for the current mathematical citations; **problem** for the handoff's account of v1.

Sources: [arXiv v2](https://arxiv.org/pdf/2404.03971v2), revised 12 October 2026; [published Selecta Mathematica 31 (2025), article 85](https://link.springer.com/content/pdf/10.1007/s00029-025-01084-z.pdf), published online 13 September 2025; and [arXiv v1](https://arxiv.org/pdf/2404.03971v1), submitted 5 April 2024, title-page date 8 April 2024.

| Input | v2 | Published |
|---|---|---|
| Cocartesian Hom pullback | Definition 3.2.1, pp. 33–34 | Definition 3.2.1, pp. 41–42 |
| Fibers and their composition | Observation 3.2.2, p. 34 | Observation 3.2.2, p. 42 |
| Straightening and base naturality | Theorem 3.2.8, p. 36 | Theorem 3.2.8, p. 44 |
| Morphisms of fibrations | Definition 3.2.5, p. 35 | Definition 3.2.5, p. 43 |
| Category-valued specialization | Propositions 3.2.14(1), 3.2.15, p. 38 | Same numbers, p. 47 |
| Mate equivalence | Theorem 4.3.6, p. 63 | Theorem 4.3.6, p. 78 |
| Adjoint duality | Corollary 4.3.7, p. 63 | Corollary 4.3.7, p. 79 |

Right fibrations make preservation of cartesian 2-cells automatic. Thus the remaining morphism condition is preservation of cocartesian 1-cells, corresponding to strong natural transformations. Restriction to an edge gives transport; base naturality is explicit. Universe enlargement is legitimate, with the size convention explained in §B6. Observation 3.2.2 supplies exactly the Hom-fiber and composition formulas used in Appendix B. The mate theorem is natural, supporting the restriction argument in Appendix C.

In v1, **Theorem 5.3.6 exists on p. 68**. Its specialization at the terminal source yields adjoint duality. There is no Corollary 5.3.7 there: 5.3.7 is a definition, p. 69. The handoff confused editions.

### A2. Gepner–Haugseng and postcomposition

**problem: the citation supports self-enrichment, but does not by itself supply every identification asserted in the paragraph.** The mathematical claims admit the following concrete justification.

Checked [arXiv:1312.3178v4](https://arxiv.org/pdf/1312.3178v4), 14 November 2019, including its erratum. Example 7.2.11, p. 81, treats closed monoidal self-enrichment; Theorem 7.4.7 and Remark 7.4.8, p. 85, construct the associated categorical algebra but explicitly leave its underlying-category/completeness identification unproved; Corollary 7.4.10 and Example 7.4.11, p. 86, give self-enrichment and categories of enriched categories. Section 7 is relevant, not a wrong reference, but one should not attribute a proved completeness identification to Remark 7.4.8.

Proposed addition, without changing the manuscript in this audit: choose the usual model of categories by quasicategories, with mapping category `Fun(A,B)`. Its composition maps are the actual composition maps of functor simplicial sets, with their units and associativity; this gives the category-enriched model of the 2-category of categories (followed by completion if using a model with a discrete object collection). The same construction, at the larger size, gives the 2-category of large categories. For fixed K, the map

\[
\operatorname{Fun}(A,B)\longrightarrow
\operatorname{Fun}(\operatorname{Fun}(K,A),\operatorname{Fun}(K,B))
\]

is adjoint to evaluation followed by composition. These maps preserve the enriched units and composition, since composition of functors does. They therefore define the required enriched functor, hence a genuine (∞,2)-functor, with the stated action on natural transformations. Equivalences are preserved, so it descends to the completed model. This supplies all coherences at once; no homotopy-2-category replacement is involved. Alternatively, state explicitly that this is the enriched representable functor at K in the self-enrichment. AGH's discussion of enriched and scaled models in Section 2.1 (v2, pp. 4–6; published, pp. 5–7) supplies the model context.

### A3. HTT Proposition 5.2.4.2

**OK, by taking opposites.** Checked the [author's HTT PDF](https://www.math.ias.edu/~lurie/papers/HTT.pdf), revision header 9 April 2017, printed pp. 350–351 (PDF pages 368–369). The proposition states the representability criterion for a **right** adjoint. Applied to `j^op`, it gives the left adjoint to `j:B→C'`: for every c, the functor `Hom_C'(c,j−)` is corepresented by its universal-arrow target. Fullness of C' makes these the same Hom animae as in C. No presentability or global reflection of C is needed. The manuscript's citation is correct, though “the dual of Proposition 5.2.4.2” would be more explicit.

### A4. HA Proposition 4.8.1.17

**OK.** Checked [Higher Algebra](https://www.math.ias.edu/~lurie/papers/HA.pdf), 18 September 2017, printed p. 714; Lemma 4.8.1.16 begins on p. 713. Proposition 4.8.1.17 gives `D⊗C ≃ Fun^lim(D^op,C)`. The evaluation adjunction is the consequence of its proof, rather than a separately displayed formula in its statement: the passage from a bilinear functor to its right adjoint is currying the adjunction in the C-variable. Applying this to the universal bilinear functor `(d,x)↦d⊗x` gives `Hom(d⊗x,Y)≃Hom_C(x,Y(d))`, naturally in all variables. This uses the tensor-product theorem as an input; it does not introduce a chosen presentation of D into the present proof.

### A5. Ayala–Francis

**OK with a more direct citation added.** Checked [arXiv:1702.02681v4](https://arxiv.org/pdf/1702.02681v4), 23 June 2020. Lemma 4.1 is stated on p. 67 and proved on pp. 67–72; Lemma 4.2 is stated on p. 72. They encode correspondences by bimodules of variance `A^op×B→An`. They give the two-variable naturality framework, but do not alone state the specialized cocartesian transport formula. **Example 2.4, pp. 29–30**, states the cylinder formula `Hom((0,x),(1,y))≃Hom(Fx,y)` and its cocartesian property. I added Example 2.4 and specified arXiv v4 in Appendix B's citation. With cocartesian lifting, the equivalence is natural contravariantly in x and covariantly in y, as required.

### A6. Abellán's normalized oplax functors

**OK.** Checked [arXiv:2311.12746v1](https://arxiv.org/pdf/2311.12746v1), 21 November 2023. Definition 6.1, p. 91, uses `I`-oplax transformations of the Segal objects. Definition 4.38 and Lemma 4.40, p. 69, identify the marking generated by interval inclusions and surjections. The introductory fibrational formulation, p. 4, uses functors of cartesian unstraightenings over Δ preserving cartesian arrows over these maps. Thus Appendix C has the correct variance and normalization condition. Definition 6.1 is a correct citation; adding Definition 4.38 would make the marking easier to locate.

### A7. Existing Chapter 10 references

1. **OK:** HTT Corollary 5.5.2.9, same 9 April 2017 PDF as §A3, printed p. 466. Accessibility plus preservation of small limits is exactly the criterion for having a left adjoint. It applies to both comma projections. Their accessibility follows from the accessible pullback construction, while their limit preservation is established in the proof.
2. **OK:** Haine, [published JPAA 229 (2025), article 107993](https://peterjhaine.github.io/files/basechange-published.pdf), available online 15 May 2025. Recollection 1.14, p. 9, explicitly describes the right-adjoint action as postcomposition and permits taking it as the definition. Observation 2.9, p. 13, gives the compact-object model and its right-adjoint functoriality; Observation 2.10, pp. 13–14, gives postcomposition for left exact **left adjoints**. The notes' assertion for arbitrary accessible left exact F is a further consequence of their universal-arrow construction: use the right-Kan-extension mapping property and the fact that the restricted composite already preserves finite limits. It is not literally the full statement of Observation 2.10.
3. **OK after a citation-type correction:** Efimov [arXiv v4](https://arxiv.org/pdf/2405.12169v4), 5 October 2026: Theorem 5.2, p. 87; Proposition 5.3, p. 88; Proposition 5.4, p. 90; **Lemma** 5.5, p. 91; Proposition 5.6, pp. 92–93; Corollary 5.7, pp. 93–94. The theorem's final assertion is precisely stable flatness iff dualizability. The construction in this edition uses the homotopy categories of Hom categories, explicitly visible in the definition and proof. Corrected “Propositions 5.3–5.6” in Chapter 10 and Appendix C to distinguish Lemma 5.5.
4. **OK:** Efimov [arXiv v3](https://arxiv.org/pdf/2405.12169v3), 6 February 2025, Proposition 2.3, p. 58, proof pp. 59–60. This is the oplax extension via recollements and its flat specialization. It is formulated with κ-presentability; it is a precedent for the construction, not a substitute for the notes' cardinal-free coherence argument.

## B. Mathematical checks

### B1. Preservation of adjunction data

**OK.** `lem:Two_Functors_And_Adjunction_Data` applies a genuine 2-functor to the unit, counit and their pastings. Triangle identities remain invertible 3-cell identifications. Mates are the specified pastings, so they are preserved, with the functor's identity and composition equivalences inserted. The statement concerns preservation of existing adjunctions; it does not try to construct a 2-functor from a functor of homotopy 2-categories. The full-faithfulness criteria have the correct unit/counit orientation.

### B2. Subfunctors

**OK.** An equivalence in the total category projects to an equivalence e in the base. Factoring it through a cocartesian lift of e leaves an equivalence in the target fiber. Preservation under V(e), together with repleteness of the fiber subcategories, therefore makes the chosen object collection replete. Restricting to a full sub-2-category leaves its Hom categories unchanged. An ambient cocartesian arrow whose target is selected still satisfies the Hom pullback test for every selected z. The inclusion preserves all cocartesian arrows, since any such arrow differs from the displayed lift by a fiber equivalence.

### B3. Tensoring right adjoints

**OK.** The chain in `lem:Right_Tensor_As_Postcomposition` is natural in d, x and Y, not merely an objectwise identification. Yoneda in x identifies `(GY)(d)` with `R(Y(d))`, and full faithfulness of the pointwise Yoneda embedding makes this an equivalence of diagrams in d, natural in Y. Thus postcomposition is the right adjoint to the ordinary tensor of L. Accessibility follows because the source and target are presentable.

### B4. The right tensor 2-functor

**OK**, using the background construction discussed in §A2. The replete full subcategories of limit-preserving diagrams are invariant under right adjoints. B3 proves that each restricted 1-cell is accessible and limit-preserving. Consequently the 2-functor factors through the locally full sub-2-category PrR, including all natural transformations. For stable C, the diagram subcategory has pointwise zero objects, fibers and cofibers: arbitrary limits commute with finite limits, and hence with finite colimits in a stable category. The stable restriction follows.

### B5. Universal arrows in functor categories

**OK.** The subcategory C' is full and replete, contains the image of j, and the dual representability criterion of §A3 constructs `ℓ⊣j` there. Postcomposition gives the adjunction on functor categories. For another pointwise universal pair, use the end over the twisted-arrow category of T: the maps `Hom_B(f(t),g(t'))→Hom_C(H(t),jg(t'))` are equivalences at every pair occurring in that end. Taking the limit proves the global mapping property and contractible uniqueness. This is not a claim that arbitrary pointwise choices automatically form a natural transformation.

### B6. Universal arrows give a 2-functor

**OK**, with a useful explicit size clarification.

1. **Cocartesian lifts.** The candidate arrow lies in the full selected sub-2-category even though its factorization in X may pass through an unselected object. Both Hom objects in the test are right fibrations over `A(b,c)`. On the fiber over q, the map is precomposition with `V(q)η`. Composing it with precomposition by ν gives precomposition by `νV(q)η`. Universality of ν and of the pasted arrow makes these last two maps equivalences, so the first map is an equivalence by two-out-of-three. Fiberwise detection for right fibrations then proves the full Hom pullback, including the noninvertible 2-cells of the base.
2. **Part (2).** Restriction along `[1]→A` has an ordinary category as total category: the Hom fibers over the discrete Hom categories of `[1]` are animae. Its mixed mapping bifunctor is contravariant in x and covariant in y, as in §A5. The natural equivalence between the two descriptions sends the identity of `U(p)x` to `η_p(x):V(p)x→j_bU(p)x`. Naturality in x is supplied by the mixed bifunctor, and the mapping equivalence proves universality. No inverse variance has been introduced.
3. **Part (3).** After restriction to B, both constructions use the same full sub-2-category of the same pulled-back unstraightening. Ambient cocartesian lifts have selected targets there. All cocartesian lifts agree up to fiber equivalence, so the straightened 2-functors agree coherently by base naturality.
4. **Size.** Fix the universe relative to which “presentable” and “small limits” are meant. Enlarge sufficiently for D, the full diagram categories `Fun(D^op,C)`, the category of the relevant large categories, and the base Pr^acc to be legitimate objects. If necessary use a further enclosing universe for the collection of large categories. The selected full subcategories impose preservation of the **original** small limits, not all limits of the enlarged universe. This explains the manuscript's shorthand “in a larger universe”; no κ-compact skeleton or presentation of D is chosen.
5. **Equivalences.** The explicit hypothesis on V(e) is sufficient for repleteness of the selected total object collection. Applying it also to an inverse of e gives invariance in both directions. The hypothesis is satisfied in the application because equivalences of categories preserve limits.

### B7. Accessible tensor universal arrows

**OK.** A diagram into T_F is exactly a pair of diagrams with a transformation `F a→b`. Since the comma projections jointly detect limits and limits are computed at the two vertices, its limit-preserving diagrams are exactly the stated triples. For `s⊣p⊣r`, the functors p and r are right adjoints, so their adjunction is internal to PrR. Tensoring that adjunction gives `P⊣R`, with R fully faithful by postcomposition. The left adjoint of P is the ordinary `D⊗s`; the adjoint-triple lemma makes it fully faithful. The unit identifies its first vertex with a, naturally. The third vertex consequently gives a natural η_F, and the fiber over `id_a` of the adjunction equivalence is precisely the fiber over h of the desired universal-arrow map. Contractibility for every h proves the mapping equivalence. Accessibility is preserved under composition of these adjoints.

### B8. The comma comparison and stability

**OK.** The insertion u is left adjoint to composition r, with invertible unit. In a map out of an inserted tuple, the middle component and its compatibility are forced by the first structure map. Iterated pushout formulas give presentability. In the tensored tuple category the two successively universal arrows corepresent maps from a at the first vertex. Applying the left adjoint of postcomposition by r therefore identifies its value with that tuple. The comparison is the last component of the **unit**, so its direction is `D⊗^acc(GF)→(D⊗^acc G)(D⊗^acc F)`. Full faithfulness of `D⊗u` makes it invertible. For exact F,G, zero objects and finite limits/colimits are pointwise; the tuple categories are stable and the accessible tensor is exact.

### B9. The extension proposition

**OK.** The equivalence-invariance, existence and pasting hypotheses are proved, respectively, by preservation of limits under equivalence, B7, and B8. Accessibility of every U(F) gives the locally full factorization into Pr^acc. Part (3) of the universal-arrow theorem identifies the restriction to PrR as a 2-functor, rather than merely matching its objects and arrows. For `L⊣R`, uniqueness of a left adjoint to the identified image of R gives the value `D⊗L`. The stable case uses only exact F,G. Conversely, an invertible unit for a fully faithful L remains invertible under the given 2-functor, so its image `D⊗L` is fully faithful. No extra assumption about the image of R is needed for this converse.

### B10. Conjugation of the (AB6) commutation

**OK.** Write `A=∏colim`, `B=colim_J`, `S=(p_i!)`, and `Δ` for the four left adjoints. Then `θ:ΔB→AS` conjugates to `S^R A^R→B^R Δ^R`. This is exactly the displayed `∏p_i* ∏const→const_J ∏`. Componentwise, the inverse of `colim_i p_i!→colim_J` is conjugate to `p_i*const_i→const_J`, as asserted. This checks both the reversal of composition and the reversal of the transformation.

### B11. Tensor transport of (AB6)

**problem in the original empty-index sentence; otherwise OK.** The sentence was corrected locally.

The exponential-law equivalence is valid because the condition of preserving small limits can be checked at each K-object, and `D⊗Sp≃D`. To include the product-shaped corners, regard `∏Fun(J_i,Sp)` as `Fun(⨿J_i,Sp)` and `∏Sp` as `Fun(I,Sp)`. These identifications send restriction, constants and pointwise products to the identical constructions with values in D. They also send the specified canonical right-adjoint transformation to `θ_D^R`.

The identified right adjoints determine the image adjunctions **with their units and counits**: the space of left-adjoint data for a fixed right adjoint is contractible. Thus one may identify all four adjunctions compatibly with the given right-adjoint identifications. Preservation of conjugation and of the vertical mate pasting gives `Φ(β_Sp)≃β_D`. Equality of left adjoints as bare functors alone would not have justified this step, but uniqueness of adjunction data does.

For `I=∅`, J is terminal, the two top corners are terminal, and the bottom corners are C, not terminal in general. Both functors in the (AB6) transformation are the zero functor `*→C`, and its component is `id_0`. This is preserved by the right-adjoint action and preservation of identities. The original “all categories in the right column ... are terminal” was false.

### B12. Conclusion of the flatness theorem

**OK.** Flatness applies to u because B8 proves it is a fully faithful left adjoint between presentable stable categories. The resulting 2-functor carries the invertible `β_Sp` to `β_D`. Chapter 4's `prop:Dualizable_AB6` has exactly the needed hypothesis and conclusion. This checks the dependency at that proposition; it is not a new whole-chapter audit of Chapter 4.

### B13. The unstable criterion

**OK.** The forward construction tests u among arbitrary presentable categories, and the converse again uses the image of an invertible unit. In the obstruction, a limit-preserving diagram `D^op→[1]` is forced to be constant at 1 because the zero object is terminal and also maps to every object. Consequently tensoring p is an equivalence. A 2-functor sends the two sections to inverses of that equivalence, whereas their composites with H must become the initial-object functor and the identity on D. These are distinct for nonzero D. Stability was not smuggled into this argument; pointedness suffices.

### B14. Left tensor action and its formula on transformations

**problem in the displayed definition, fixed locally; the formula on elementary tensors is OK.** With `α:(PrL)^coop→PrR`, the well-typed transport is

\[
T_L=(\alpha^{coop})^{-1}\,T_R^{coop}\,\alpha^{coop}.
\]

The original expression used α where α^coop was required at both ends. After this correction, let `σ:R'→R` be conjugate to `τ:L→L'`. For Y, precomposition by the transported transformation on `d⊗x` corresponds under the evaluation adjunctions to

\[
\operatorname{Hom}_C(x,R'Y(d))\xrightarrow{\sigma}
\operatorname{Hom}_C(x,RY(d)).
\]

The same is true of precomposition by `d⊗τ_x`. Yoneda in Y identifies the two transformations, naturally in d,x. Thus the one-line justification can be expanded exactly as claimed.

### B15. Compatibility on functors with both adjoints

**OK after B14's variance correction.** The subcategory B is the internal-left-adjoint subcategory of PrL; PrLR is its internal-right-adjoint subcategory. In particular, every limit- and colimit-preserving functor between presentable categories has a left adjoint, so this identification uses no hidden existence assumption. Naturality of adjoint duality for T and for the inclusion in the 2-category of categories gives the two coherent identifications used in the proof. Cancelling β is legitimate because it is an equivalence. The result includes the action on natural transformations and proves that the common values preserve both limits and colimits.

### B16. Binary compositors detect flatness

**OK.** In rotated coordinates, the outer-strata inclusion is the same u as in B8. For `H=D⊗u` and `Hi≃i'`, taking right adjoints gives `(i')^R≃i^R H^R`. The induced map on arrows out of i is `i^R→i^R H^R H`, obtained from the unit of `H⊣H^R`. At the free first-vertex object this is precisely B8's last-vertex comparison, with the same direction. If all these comparisons are invertible, the chosen pasted arrows are universal. Contractible uniqueness of universal arrows extends this to all choices. The extension proof uses full faithfulness only to obtain that pasting property, so it can then be applied directly. Its converse proves flatness. This does not claim that the original oplax functor has already been identified with the constructed 2-functor.

### B17. Internal univalence of the string model

**problem: an unreferenced implication is compressed into the last sentence. The claim is correct; here is a short argument to add.** I did not rewrite the proof.

For a Segal object X in categories with X_0 an anima, consider the internal category of equivalence data, defined using the walking isomorphism: a 1-cell, an inverse, and their coherent inverse identifications. A morphism between two such data has invertible components at the two vertices, since X_0 is an anima. Its cells on a 1-cell and its inverse are forced to be invertible by compatibility with the two inverse identifications. Concretely, after transporting the vertex equivalences to identities, the cell on the inverse arrow, whiskered with the two equivalence arrows, is the inverse of the cell on the forward arrow. Thus this internal category of equivalence data is itself an anima. Forgetting the inverse data identifies it with the core of the full subcategory of X_1 on equivalence 1-cells, because inverse data have contractible choice. Both it and X_0 are therefore animae, and the global-sections functor reflects equivalences between them. The global univalence calculation in the manuscript proves internal univalence.

Applied to Str, the inverse data are precisely inverse functors and natural isomorphisms. **Do not** replace the internal category of equivalence data by the full category of equivalence functors with all natural transformations: that category can have noninvertible morphisms. The manuscript correctly takes its core; the argument above explains why that core computes the relevant internal object. This also supplies the missing reference-independent justification requested in the handoff.

### B18. Appendix C and Chapter 10

**OK after the local introduction correction.** The restrictions proposition treats the left action by applying the genuine 2-functor to the entire lax cone and its morphisms. This includes the counits and the action on noninvertible transformations. For right-adjoint strings, limits of tuples are pointwise, stratum inclusions preserve limits, and a morphism of flags preserves limits by its finite filtration into limit-preserving graded-piece functors. B15 consequently identifies the action with postcomposition. These arguments give the claimed equivalences over Δ, compatibly with restriction.

The final paragraph correctly says that the recognition principle for normalized oplax functors is not proved here and sends the reader to Chapter 10's independently constructed 2-functor. An earlier section introduction still promised to prove that the oplax functor itself is a 2-functor precisely for flat D. I changed this to the statement actually proved, namely invertibility of its binary comparison maps. The historical account in the final paragraph remains consistent.

### B19. Removed references and filename

**OK.** Searched all of `Chapters/` and the main TeX file for `Cnossen_Higher_Category_Theory`, `sec:Tensoring_Accessible_Functors`, and `sec:Flatness_Universal_Squares`: no occurrences. Appendix B has a provenance comment mentioning the higher-category notes, but no citation or mathematical dependency on them.

The repository search outside `Review/`, `tmp/`, and `.git/` found one old filename occurrence, in TODO.md. It now links to `Chapters/C_Flatness_Via_Recollements.tex` and calls it Appendix C. No script, README or web configuration needed a filename change. Historical audit files were left alone.

### B20. Web configuration

**OK.** Parsed `web/book.json`. For Chapter 10 and Appendices B–C, the source paths exist, chapter/appendix labels match, the registered section lists agree exactly with the corresponding TeX section labels and order, and all typed result labels are registered as entries. Appendix B is inserted between A and C, and the main document inputs agree. This checks the configuration, not a regenerated or published website.

## C. Validation

### C1. Chktex

**OK for regression comparison; existing warnings remain.** Ran `chktex -q` outside the sandbox on each changed TeX file, before and after this audit. Warning-header multisets agree, with 111 warnings for Chapter 10, 50 for Appendix B and 108 for Appendix C. Chktex exits with status 2 because of those warnings; this is not a warning-free lint result. Many diagnostics concern the custom typed-label syntax and mathematical punctuation. A new warning caused by the inverse notation during editing was eliminated by grouping the inverse. Baseline and final logs are in `tmp/flatness-audit-2026-12-09/`.

### C2. Full build

**OK.** Ran the requested command outside the sandbox, directly in the project directory:

```text
latexmk -pdf -g -interaction=nonstopmode -halt-on-error "Efimov K-theory Notes.tex"
```

It completed with exit status 0, including Biber, and produced the 157-page PDF. The final log has no undefined references, unresolved citations or multiply defined labels. The regenerated PDF remains in the working tree. Build output is saved in `tmp/flatness-audit-2026-12-09/build.txt`.

The build still reports overfull boxes. These must not be confused with failed mathematical or cross-reference checks; the specific visible Appendix B issue is recorded below.

### C3. Rendered-page inspection

**problem: one overwide display remains.** Rendered and inspected all of Chapter 10 (printed pp. 105–113; PDF pages 111–119) and Appendix B (printed pp. 128–133; PDF pages 134–139), plus the opening of Appendix C (printed p. 134). Text, diagrams and references render legibly. The corrected empty-index sentence and adjoint-duality formula appear in the PDF.

In Appendix B, printed p. 131, the chain of Hom-equivalences in the proof of `lem:Right_Tensor_As_Postcomposition` extends beyond the right edge of the text block by 40.83493 pt. It is not clipped, but should be split across two aligned lines. This layout change is proposed rather than applied, keeping the direct TeX edits restricted to the clear local slips requested in the handoff. No comparable content overflow was identified in the inspected Chapter 10 pages. The manuscript also has pre-existing global header/rule and other overfull-box warnings; this audit is not a whole-book layout cleanup.

### C4. Source and configuration checks

**OK.** The removed citation key and removed section labels are absent from the chapter sources and main file. The old appendix filename has been updated outside the historical review material. The Chapter 10 and Appendix B–C records in `web/book.json` agree with the source paths, labels, section order and result entries. No website rebuild or publication was performed. TODO.md and all three edited TeX files retain CRLF line endings; no checkbox was ticked. No commit or push was made.

## D. Direct edits

1. Added the requested restructuring entry at the beginning of TODO.md's Talk 8 section; preserved CRLF and unchecked boxes. Corrected its false assertion about AGH v1 once the source was checked, and updated the obsolete Appendix B filename link.
2. Appendix C, `constr:Tensor_On_Adjoint_Strings`: inserted `coop` on the two occurrences of α used to transport the right action to the left action; grouped the inverse to avoid introducing a chktex warning.
3. Chapter 10, `lem:Tensor_Of_AB6_Square`: replaced the false assertion that the right-column categories are terminal for empty I with the identity transformation of the zero functor.
4. Chapter 10 and Appendix C introductions: distinguished Efimov's Lemma 5.5 from Propositions 5.3, 5.4 and 5.6.
5. Appendix B, proof of `thm:Universal_Arrows_Two_Functor`: added Ayala–Francis Example 2.4 to the existing citation and specified arXiv v4.
6. Appendix B's AGH source comment records the verified published numbering. Appendix C's source comment records the correct v1/v2/published relationship.
7. Appendix C, introduction to tensoring free flags: replaced the promise to prove recognition of the oplax functor as a 2-functor with the binary-compositor statement actually proved.

No bibliography entry, theorem label, web configuration, or unrelated chapter was edited. The background arguments in §§A2 and B17 remain proposals in this report for author review.


## E. Requested additions and rebuild (9 December 2026)

At the user's request, the two arguments proposed in §§A2 and B17 have now been inserted into the manuscript. This supersedes their status as unapplied proposals in the initial audit.

1. Appendix B, Section B.1: made the quasicategory-enriched construction explicit and explained how the postcomposition maps preserve enriched composition and units and induce a genuine 2-functor on the associated univalent models. The construction acts on all higher simplices.
2. Appendix C, proof of `lem:Accessible_Segal_Presentation`: added the argument using the internal category of coherent equivalence data. Its morphisms are invertible because the vertex components are equivalences and compatibility with the inverse identifications forces the cells on the forward and inverse functors to be invertible. This identifies the internal equivalence object with the relevant core and justifies detection of internal univalence on global sections.
3. Split the Hom-equivalence display in `lem:Right_Tensor_As_Postcomposition` across two aligned lines. It now fits within the text block; the former 40.83493 pt overflow is absent from the log.
4. Added source comments, expanded the Preface's attribution, and updated TODO.md. The new proofs remain marked for author review; no checkbox was ticked.

The full `latexmk -pdf -g -interaction=nonstopmode -halt-on-error` build succeeded, followed by a successful incremental build after the final citation-spacing correction. The final log has no undefined references, unresolved citations or multiply defined labels. Chktex was run on both appendices and the main file. For Appendices B and C, the warning-header multisets agree with the audit baseline (50 and 108 warnings respectively); existing lint warnings remain.

Inspected the rendered postcomposition argument (printed pp. 128–129), the reflowed display (p. 131), and the string-model proof (pp. 137–138). The additions are legible, with no overflow in these passages. Existing unrelated layout warnings elsewhere in the manuscript remain. Build and lint output, and rendered review images, are under `tmp/flatness-audit-2026-12-09/`. CRLF is preserved in the edited TeX files and TODO.md. No bibliography or web configuration was changed.


## F. Coherence recheck of the two additions (9 December 2026)

Rechecked the actual inserted text, including its construction of the objects and its treatment of higher coherence. **Both arguments are OK.** No TeX correction is needed. This is a second check by Codex, not an independent human review. Only this report and TODO.md were changed in this pass, so no rebuild was required.

### F1. Postcomposition as a coherent 2-functor

**OK.** The relevant object is the category enriched in quasicategories whose objects are quasicategories and whose Hom objects are the functor quasicategories. To put this literally in the marked-enriched model used by AGH, mark the equivalences in every Hom quasicategory. Composition preserves these markings. AGH, [arXiv v2](https://arxiv.org/pdf/2404.03971v2), submitted 12 October 2026, title-page date 14 October 2026, Definition 2.1.6 (printed p. 5) and Definition 2.1.9 and its following paragraph (p. 6), give the marked-enriched model and its relation to scaled simplicial sets. The relevant Section 2.1 discussion is on pp. 5–7; the broader pp. 4–6 locator in §A2 should be read with this correction.

For fixed K, the map on Hom objects is the simplicial map adjoint to composition. Explicitly, an n-simplex `f:Δ^n×A→B` is sent to the family of postcomposition functors with value

\[
(t,H,k)\longmapsto f(t,H(k)).
\]

This formula commutes with every simplicial operator. With two composable families, both ways of applying the enriched composition diagram give `(t,H,k)↦g(t,f(t,H(k)))`. Identity families give identity functors. These are equalities in the strict enriched model, so the construction supplies the entire enriched functor, not just its object map, Hom functors and binary compatibility. The Hom maps also preserve marked edges, since an invertible natural transformation remains invertible after postcomposition with a diagram.

Passage to univalent models is functorial. For a precise completion reference, see Gepner–Haugseng, [arXiv v4](https://arxiv.org/pdf/1312.3178v4), submitted 14 November 2019, title-page date 15 November 2019: Theorem 5.6.2 (printed p. 65) makes the completion map fully faithful and essentially surjective; Theorem 5.6.6 (p. 68) gives completion as a left adjoint. Thus completion preserves the Hom categories and sends the already constructed enriched functor to a genuine functor of the completed objects. This justifies the manuscript's passage to the associated univalent model. Preservation of equivalences by an object assignment alone would not suffice, but that is not what the proof uses: it has already constructed the enriched functor.

The equivalences between objects in this enriched category are exactly equivalences of categories, with inverse functors and invertible unit and counit. The Hom maps are postcomposition also on noninvertible natural transformations. Taking a larger universe accommodates all the categories and functor categories involved. No presentation of D or cardinal-dependent model is selected.

### F2. Internal univalence of the string model

**OK.** The walking isomorphism specifies *coherent* inverse data, rather than merely two inverse equations without their higher compatibility. More explicitly, if E is its nerve and X is the Segal object, the internal category of these data is the limit of `X_n` over the opposite of the simplex category of E. This construction already supplies all coherence data and their morphisms. Evaluation at the simplices jointly detects equivalences in this limit.

After transporting a morphism of inverse data along its vertex equivalences, write its forward and inverse components as

\[
\alpha:F\longrightarrow F',\qquad
\beta:G\longrightarrow G',
\]

where F and F' are equivalences from A to C and G and G' are their respective inverse functors. The inverse to α described in the manuscript is the composite

\[
F'\simeq FGF'
\xrightarrow{F\beta F'}FG'F'
\simeq F.
\]

Here the first identification uses `FG≃id_C`, and the last uses `G'F'≃id_A`. Compatibility of the morphism with both inverse identifications, and the triangle coherences, show that the two composites with α are identities. For example, with units `η:id_A→GF` and `η':id_A→G'F'`, the unit compatibility is `(βF')∘(Gα)∘η≃η'`; this gives the composite on F. Counit compatibility gives the composite on F'. The same argument applies to β.

Thus the vertex and edge components of a morphism of coherent equivalence data are invertible. The Segal equivalences identify the component on any longer string with its edge components, so every simplex component is invertible. Equivalences in the defining limit are detected componentwise, proving that the internal category of equivalence data is an anima. This step is essential: the full category of equivalence functors with arbitrary natural transformations need not be an anima.

Forgetting the inverse data now maps between animae, onto the core of the subcategory of X_1 on equivalence arrows. Its fibers are contractible because they are the animae of coherent inverse data for a fixed equivalence. Hence it is an equivalence of animae. Finally, the global-sections functor on categories is the core functor. Its restriction to animae is the identity, so it detects the desired equivalence between X_0 and the internal category of equivalence data. This proves internal univalence from the calculation already made for the underlying Segal anima.

There is also a direct external confirmation of the resulting criterion: AGH, the same arXiv v2, Observation 2.1.13 (printed p. 7), describes the Segal-object model by the Segal condition, X_0 being an anima, and completeness of the underlying levelwise core. All three conditions have been verified for Str. The inverse formulas above only verify invertibility inside the coherently defined object; they do not attempt to reconstruct that object from a homotopy 2-category.


## G. Intrinsic exposition and 2-category notation (9 December 2026)

At Bastiaan's direction, removed the quasicategory and strict-enriched-model argument from Appendix B. The proposed construction in §A2 and its endorsement in §F1 are superseded for the manuscript: they violate Animarium's intrinsic, model-independent exposition convention. The replacement uses the enriched adjunction `K×− ⊣ Fun(K,−)`, following Bastiaan's explanation. The exponential equivalence of Hom categories identifies the induced enrichment on the right adjoint and its action by postcomposition. No model-specific construction or completion is used.

Adopted `\bbCat` and `\widehat{\bbCat}` for the 2-categories of small and large categories, and `\bbPrL`, `\bbPrR`, `\bbPr^{\acc}` and their variants for 2-categories of presentable categories. The notation has been applied in Chapter 10 and Appendices B–C, with ordinary notation preserved for underlying categories, pushouts, slices and categories of cones. `\bbCat` already existed; the new presentable-category macros were added to both preambles. Shared conventions record both decisions.

There are no remaining quasicategory-model arguments in Chapter 10 or Appendices B–C. Two earlier occurrences, in Chapter 7 and Appendix A, are recorded in TODO.md for the same exposition cleanup.

Theorem B.4 now has a preceding definition of `\bbCocart(\bbA)` as the locally full 2-category of cocartesian fibrations with small categorical fibers and cocartesian-preserving functors over the base, with natural transformations over the base as 2-cells. The theorem displays `\Fun(\bbA,\bbCat) ≃ \bbCocart(\bbA)`. Its label and numbering are unchanged. The `\bbCocart` macro is defined in both preambles.

Validation after these edits: `latexmk -pdf -interaction=nonstopmode -halt-on-error` completed successfully. The final log has no undefined references, unresolved citations or multiply defined labels. The ChkTeX warning-header multisets for Chapter 10 and Appendices B–C agree with the audit baseline. The revised opening and Theorem B.4 were inspected in the PDF (printed pp. 128 and 130); the new notation and displayed equivalence fit the text block. Existing unrelated layout warnings remain.
