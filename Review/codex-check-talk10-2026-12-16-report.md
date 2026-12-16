# Talk 10 review and revision

Review by Codex on 16 December 2026 of [Chapter 8](../Chapters/08_Localizing_Invariants.tex), §§8.5–8.6, printed pp. 103–113.

The verdicts concern the draft I received. For each problem I explain the revision. Bastiaan authorized substantive changes during the review. I checked the mathematical dependencies of the new sections, without re-auditing results proved elsewhere in the book.

The numbers below refer to the reviewed draft. The subsequent insertion of Remark 8.25 on the skyscraper section shifts the later results in Chapter 8 up by one. In particular, Proposition 8.26 below is now Proposition 8.27.

## Recommendation

1. **Keep the two sections in Chapter 8.** The controlling question is how much a localizing invariant remembers in degree zero. The Calkin construction gives the negative degrees, and the real line gives the positive degrees. The product theorem needs both. Moving only the sheaves to Chapter 9 would interrupt that argument. A separate chapter for the two applications would make sense if more applications of the extension theorem accumulate. For now a short reading route from §8.1 and three unnumbered headings in §8.5 suffice.
2. **The main correction is Proposition 8.26.** The two visible subcategories give a recollement. One of the inclusions actually fails to be strongly continuous. Huang's Proposition 1.8 uses a different embedding of the same abstract category. I restored it and added a counterexample for the original embedding. See B8.
3. **Keep the passage to compact objects.** Huang's later argument with the skyscraper functor has a genuine obstruction. Lemma 8.24 now gives a direct swindle in a small diagram category. It needs no interchange of an inverse limit with K-theory and no forward reference to §8.6. See B4–B6.
4. **For Chapter 9**, refer back to the calculation on intervals as soon as the compact-support formula is stated. Explain that the interval calculation holds for arbitrary localizing invariants, while the general continuity argument needs extra hypotheses. Example 1.13 already points in the right direction. Once the tensor product formula for products of spaces is available, iterate Corollary 8.18 there to recover the Euclidean computation. This also supplies the missing connection with manifolds in the opening of the typed notes.

## A. Sources and dependencies

The [seminar schedule](https://hoyois.app.uni-regensburg.de/WS27/efimov/index.html) confirms 15 December 2026 for Roxanne Huang, following Yiming Wang on 8 December. **OK.** Huang's [written notes](../Notes/2026%20December%20-%20Talk%2010%20-%20Roxanne%20Huang.pdf) are dated 14 December 2026, pp. 1–11. The [live notes](../Talk%2010.md) are unpaginated and break off during the swindle. The written source supplies the end of §1 and all of §2. Dates for the sources below refer to the editions checked. Page numbers are printed pages of those editions.

### A1. Efimov

I read the full text of §§8.4–8.5 in the local v4 source and checked the numbering and pagination in [arXiv:2405.12169v4](https://arxiv.org/pdf/2405.12169v4#page=109), 5 October 2026, pp. 109–118. The bibliography uses the original posting year, 2024.

1. **Problem, corrected.** 8.18 is a **proposition**, p. 109, proved on p. 113. It computes the universal finitary invariant on the line and half-line. Remark 8.22, p. 113, extends the conclusion to accessible invariants using Proposition 8.31. The paper does not state the unrestricted claim here. The proof in the notes gives it, since the argument with exact endofunctors uses only split additivity and the remaining steps only require localization. Compare Huang, Theorem 1.2, p. 2.
2. **OK.** The topology is described on p. 110. Proposition 8.20, pp. 111–112, uses any dense subset and dualizable coefficients. The kernel embedding uses stalks. The section-value embedding lands in the other orthogonal, as in B3. Part (2) is finitary. Proposition 8.21, p. 112, treats compactly generated stable coefficients on the ordinary line and describes the image by singular support. The half-line formulas occur in the proof of 8.18, p. 113. The elementary interval argument follows Huang, Lemma 1.5 and Proposition 1.8, pp. 4–7. I separated those attributions.
3. **OK.** Proposition 8.26 and Corollary 8.27, p. 115, give Heller's criterion and products for the triangulated Grothendieck group. See B11 for the convention needed in this book.
4. **Problem, corrected.** [Theorem 8.28](https://arxiv.org/pdf/2405.12169v4#page=115), pp. 115–116 and 118, assumes an accessible stable target with nondegenerate t-structure and accessible localizing invariants. It gives detection and both product statements. Its last shift uses the kernel of a localization of the one-sided sheaf category. The manuscript uses the ordinary real line as in Huang, p. 11. The two versions have different scopes. An infinite power of K is accessible, although it need not be finitary. The history remark now states the hypotheses and avoids a priority claim. Appendix B, Corollary B.9, p. 158, is about exact categories.
5. **Problem, corrected.** [Proposition 8.29](https://arxiv.org/pdf/2405.12169v4#page=116), pp. 116–117, starts with a small idempotent complete stable category with an ordered semiorthogonal decomposition $\langle A_0,A_1,\ldots\rangle$. Write $B_n$ for the stable subcategory generated by the first $n+1$ pieces. The transition $B_{n+1}\to B_n$ is **left** adjoint to inclusion. The projection $p_n:B_n\to A_n$ is **right** adjoint to inclusion. The K-equivalence from the inverse limit to $\prod_n A_n$ has components $p_n$ after evaluation at stage $n$. The draft used restriction right adjoint to left Kan extension and a left projection to the kernel. These give the opposite version. One can apply 8.29 to the increasing union of the opposite finite stages under opposite left Kan extensions and pass back to opposites. With right Kan extensions as inclusions instead, the right projection is a fiber toward the next larger old element. Either way the object classes suffice.
6. **OK.** Corollary 8.30, p. 117, identifies $K_0$ of a sequential limit with the limit of the groups if each transition admits a fully faithful right adjoint. Finite restrictions meet this condition. Proposition 8.31, pp. 117–118, uses it with countable density, representables and the K-equivalence on compact objects. It gives the one-sided vanishing for the universal invariant at every regular cardinal. The revised manuscript gives the relevant swindle directly. Definition 8.4, p. 105, is the source for K-equivalence. Section 2.4, in particular Proposition 2.33 on p. 40, and the discussion on p. 110 explain continuous stabilization, as asked in the live notes.

### A2. SAG · OK, citation sharpened

[Lurie, *Spectral Algebraic Geometry*](https://www.math.ias.edu/~lurie/papers/SAG-rootfile.pdf#page=117), draft of 3 February 2018, pp. 116–117. Proposition 1.3.1.7 compares a small site with its topos for coefficients admitting small limits. Remark 1.3.1.6 gives the tensor product for presentable coefficients, and Corollary 1.3.1.8 specializes to a topological space. For general presentable $C$ use sheaves of animae tensored with $C$. Starting with sheaves of spectra requires $\mathrm{Sp}\otimes C\simeq C$, as holds for the stable coefficients here.

### A3. HTT · OK, citation sharpened

[Lurie, *Higher Topos Theory*](https://www.math.ias.edu/~lurie/papers/HTT.pdf#page=597), 2009, pp. 579–583. Construction 6.2.2.9 and Remark 6.2.2.12 give the operation and formula. Lemma 6.2.2.14 gives the universal mapping property of one step against sheaves. The transfinite iteration occurs in the proof of Proposition 6.2.2.7, pp. 582–583. For spectra use levelwise sheafification and left exactness. See B7 for the separate issue with limit ordinals.

### A4. Kasprowski–Winges · OK

[Journal of Topology 12 (2019), 442–462](https://doi.org/10.1112/topo.12093), first published 13 February 2019. I checked the statements and printed pages in [arXiv:1805.06175v2](https://arxiv.org/pdf/1805.06175v2), 29 January 2019. Theorem 1.3, p. 2, treats products of arbitrary small stable categories, for both connective and nonconnective K-theory. Lemma 2.12, p. 4, is Heller's criterion. Lemma 5.1, p. 16, gives the product result for the ordinary Grothendieck group. Lemma 5.3, p. 17, commutes idempotent completion with products. Journal metadata was checked separately from the preprint pagination.

### A5. Hebestreit–Lachmann–Steimle · OK

[ArXiv:2205.06104v2](https://arxiv.org/pdf/2205.06104v2#page=5), 14 March 2023, pp. 5–6. Definition 2.3 uses $K_0$ of exact functor categories. Proposition 2.4 equates three conditions for a reduced functor on small stable categories with target admitting finite limits. They are preservation of binary products and inversion of universal K-equivalences, splitting extensions, and being additive and group-like. The manuscript proves the stable-target implication it needs directly. This source alone would not justify an assertion about strongly continuous functors on large categories.

### A6. Internal references · problem in the application, corrected

I checked the following statements against their TeX sources and the compiled numbering.

1. Definitions 2.21 and 2.24, Proposition 2.22, Lemma 2.25 and Example 2.26, pp. 17–19, distinguish the two notions and give the open–closed recollement. Only the rotated pair in B8 meets Definition 2.21. Example 2.38, p. 22, with Remark 2.27, p. 19, gives exactly the small split additivity in B5.
2. Proposition 3.19, p. 34, applies with dualizable middle term. Proposition 4.26, p. 48, applies to extension by zero. Proposition 5.22, p. 57, applies to the corrected pair. Example 5.30, p. 62, rules out deducing dualizability of an arbitrary extension from the two outer terms.
3. Proposition 7.29(1), p. 90, gives restriction along Ind. Proposition 7.34(1), p. 92, Corollary 7.35, p. 93, and Proposition 7.38, p. 94, give exact products on small categories, preservation of products by Ind and exact products on dualizable categories.
4. The formula just before Proposition 8.3 (p. 97) and part (2) of that proposition give both identities in B12. Theorem 8.5 (p. 98) states a filtered-colimit version. Its proof identifies $G$ naturally with $(G\circ\mathrm{Ind})^{\mathrm{cont}}$ without any such hypothesis. This is what B13 uses. The easy implication of Theorem 10.2 (p. 115) gives flatness independently of this chapter. Theorem A.15(3) on the universal property of Ind (p. 128, $\kappa=\omega$) applies with target $\mathrm{Ind}(A)$ in B6.
5. The remaining cross-references in §§8.5–8.6 are to the results reviewed below. Example 1.13 only invokes the one-dimensional instance of Corollary 8.18. The overview, Chapter 8 introduction, Preface and web entries agree on the scope. The chapter introduction now distinguishes the unrestricted argument from the accessible version in Theorem 1.10.

## B. Mathematical checks

### B1. The coarser sites · OK

Huang, pp. 3–4. A covering downset of $[0,b]$ either contains $b$ or contains every smaller element. Include the empty cover at zero. In the opposite indexing category the positive terms are initial for $b>0$. The two initial-segment frames coincide, and reflection identifies the third. The paragraph on continuous stabilization now answers the question in the live notes without making the argument depend on that construction.

### B2. Rational restriction · OK

Huang, p. 7. At irrational $b$ the right Kan extension takes the limit over rational numbers below $b$. At rational $b$ it evaluates at $b$, which equals the same strict limit by the condition on $X$. Initiality after taking opposites proves continuity of the extension in both cases. I included the converse.

### B3. Skyscrapers · OK

For $P^{\mathrm{op}}$ one takes a cofiber from larger indices for $Z^L$ and a fiber toward smaller indices for $Z^R$. This corrects the inequalities printed in Huang, Proposition 1.9, p. 8. The representable and corepresentable computations give the adjunctions. A strictly decreasing rational sequence tending to $\alpha$ from above computes the relevant colimit of the zero-transition diagram, so it vanishes. The counit $Z^L Z\to 1$ is invertible. The right adjoints of the two arrows of the localization sequence are the fiber of the unit and $Z$, both colimit-preserving. The cofiber of the counit and fiber of the unit give inverse equivalences between the orthogonals. Applied to the section diagram the latter gives the stalk diagram, as in Huang, Remark 1.10.

### B4. Strong continuity of Z · OK, the doubt was justified

Fix $\alpha$. Evaluation of $Z^R$ at $\alpha$ kills $h_\beta$ for every $\beta<\alpha$, but on their filtered colimit it gives $\Omega\mathbb S$. The draft was right to change Huang's Theorem 1.13, pp. 9–10. In fact $ZZ^L$ cannot be strongly continuous either. It sends the compact $h_\alpha$ to the noncompact skyscraper at $\alpha$ with sphere value, as witnessed by the same diagram. I added the calculation to §8.5.

### B5. Inversion · OK

Huang, pp. 8–9. The order is $\langle e_2(B),e_1(B)\rangle$. Evaluation at the source gives vanishing of maps from $e_1$ to $e_2$. The cofiber of the canonical map from the identity arrow on the source is $e_2$ of the cofiber. Restricting the two maps from the arrow category along both summands proves additivity on natural cofiber sequences. Composition is exact separately, so the resulting map on classes respects composition.

### B6. The rational K-equivalence · problem in the citation, repaired directly

The representable section is exact and $qg\simeq1$ on every summand. The universal property here is freeness of spectral presheaves on $P$, followed by restriction to compact objects. Thick generation alone would not imply it. The diagrams for $1$ and $gq$ agree on objects, and all strict transitions of the second factor through zero under the grading. There is no need to specify a coherent diagram from a list of zero arrows.

For each finite stage the old left Kan extension and the kernel give the two pieces. Evaluation of the cofiber of the counit at the new point subtracts the old predecessor, with zero used when absent. In the draft both graded classes were therefore correct. For the new proof take the cofibers of successive approximations to $W$. Their tails vanish at each enumerated point. This gives one actual cofiber sequence with middle term $W\oplus R$ and last term $R$. Canceling $[R]$ gives a class of a single sum. Expressing the sum of successive differences as another cofiber makes the dependence on values alone explicit. No infinite sum in an abelian group is used. This is the opposite orientation of the swindle in Efimov, pp. 116–117. Remark 8.27 separately proves inversion by finitary invariants, a weaker conclusion than K-equivalence.

### B7. Pullback · problem in the justification, corrected

1. **OK.** The smallest coarse open containing a nonempty interval of supremum $b$ is $[0,b)$. This is final in the indexing category for the presheaf pullback. The empty open already has value zero.
2. **OK, expanded.** Subdivide a locally finite chain of compact subintervals using a Lebesgue number separately on each one. Thicken each closed piece within a covering open, limiting the amount by the lengths of its neighbors. This yields a chain subordinate to the given sieve. Finite intersections of covering sieves admit such refinements too, so the poset of chain refinements is nonempty and filtered.
3. **OK, expanded.** In the opposite sieve, for each nonempty open the chain members and consecutive intersections containing it have a smallest one by inclusion. For the empty open the indexing category is the entire contractible zigzag. This proves initiality. The overlap on the right of $U_i$ has the same supremum as $U_i$. Condition (a) identifies that leg with an identity, and (b) evaluates the remaining tower.
4. **Problem, corrected.** Filtered colimits do not generally commute with the infinite limit in (b). Here every successor map is already invertible on every interval. At limit ordinals the restrictions to intervals are consequently constant diagrams up to isomorphism. This proves precisely the required preservation.
5. **OK.** The counit can be checked on the interval components of an open, because sheaves send disjoint unions to products. On the open line one uses chains infinite at both ends and then reflects. No assumption of hyperdescent or general stalkwise detection is needed. Compare Huang, pp. 4–6.

### B8. Recollement and semiorthogonality · problem, corrected

The Mayer–Vietoris square is correct. Its converse uses stability, since a pullback is also a pushout. The zero stalk condition and the restriction criterion give $B=\ker(\varphi_*)=D^\perp$ for $D=\mathrm{im}(\varphi^*)$. Thus $\langle B,D\rangle$ has the right order for a recollement. Colimit closure makes the projections $i_D^R$ and $i_B^L$ colimit-preserving. It says nothing of this kind about $i_B^R$.

In fact $i_B^R$ fails on the sum of sphere skyscrapers at $1-1/n$, $n\ge2$. The support is closed discrete in the half-open interval. Any final-segment neighborhood of $1/4$ contains every point of the support. Thus taking that stalk after $\psi_*j^*$ gives the map from the sum of spheres to their product. It already fails on $\pi_0$.

Huang, Proposition 1.8, pp. 5–7, uses the **left** embedding of the quotient for the decomposition. The interval restriction criterion makes $D$ closed under limits. Its inclusion therefore has a left adjoint. The left orthogonal $A$ is the kernel of that adjoint, and the inclusion of $A$ has colimit-preserving right adjoint given by the fiber of the unit. The two orthogonals are equivalent by the same argument as for the rational diagrams. We now use $\langle D,A\rangle$, with vanishing of maps from $A$ to $D$, and both inclusions strongly continuous. This proves dualizability without importing the general locally compact theorem.

### B9. Open and closed intervals · OK

Tensoring preserves cofibers and, by flatness, fully faithful functors. It preserves adjunctions internal to the stable presentable 2-category, hence strong continuity. For the closed interval, test the extension-by-zero cofiber sequence by mapping into any sheaf and use binary descent. Extension from the overlap factors through either of the two larger opens. Reflection and generation now suffice. See Huang, pp. 1–2.

### B10. Vanishing · OK after B8

The coefficient reduction uses precisely the preservation just described, independently of the vanishing conclusion. Hence there is no circularity. The split sequence produces two copies of the invariant of the one-sided site. Each vanishes by applying the restricted invariant to the K-equivalence. There is no accessibility assumption.

### B11. Products on the Grothendieck group · problem, corrected

The relation in Huang, p. 10, is correct. For transitivity the new common summand is $v\oplus y\oplus v'$. For compatibility with adding $t$, add $0\to t\to t$ to both witnesses. Comparing a sequence to the split one enforces the triangle relation, and suspension gives additive inverses. Thus the quotient group has the universal property of the ordinary Grothendieck group.

By Chapter 1 the notes take nonconnective K after idempotent completion. Before completion the claim that every class is represented can fail. For example, the full stable subcategory of perfect complexes over a field with even Euler characteristic has completion all perfect complexes, but its objects miss the odd classes. We now pass to completions first, also in Corollary 8.30. Every tuple of retracts is a retract of a tuple, which proves the required product identity.

### B12. Detection · OK

The Calkin formula sends degree $n$ on the continuous extension to degree $n+1$ on a small category. Starting at $-1$ and using Ind gives all negative degrees. If $S(C)$ denotes sheaves on the line, then degree $n$ on $C$ is degree $n-1$ on $S(C)$. Thus $n+1$ applications reduce degree $n\ge0$ to $-1$. Both identifications come from natural fiber sequences, so they apply to the given transformation. The quantifier now explicitly ranges over idempotent complete inputs.

### B13. Products · OK after B11

Both powers are localizing by A6 and exactness of products in spectra. The natural identification in the proof of Theorem 8.5 identifies the transformation itself as the one induced by the projections. For a varying family use the retract in the category of families, then apply naturality of the map of products. I spelled this out. The new example in Remark 8.31 shows the obstruction for an infinite power of K by the family of standard basis vectors with no common finite support.

## C. Validation

1. **OK.** Ran `latexmk -pdf -g -interaction=nonstopmode -halt-on-error "Efimov K-theory Notes.tex"` with MiKTeX and Biber outside the sandbox. The final build succeeded (167 PDF pages). The final log has no undefined references, unresolved citations or multiply defined labels. The body of §§8.5–8.6 has no overfull boxes. Elsewhere in the book there are existing typesetting warnings.
2. **OK with warnings.** Final `chktex -q` on Chapter 8 reported 346 warnings and no errors (exit 2), with 234 warnings in the new sections. The master-file lint including the inputs reported 2,105 warnings and no errors before the final paragraph move. Half-open intervals trigger the delimiter diagnostics, including the two final count mismatches. Other warnings include typed labels, spacing, and ! in the six-functor notation. I checked the new sections for unmatched environments, untyped labels, missing proof ownership, unresolved placeholders, display dollars, CD, local operator declarations and nonstandard reference commands.
3. **OK.** Inspected printed pp. 103–113 (PDF pages 109–119), including the six arrows on p. 103 and the Mayer–Vietoris square on p. 110. Corrected the protruding theorem statement and moved the example about the right orthogonal after Proposition 8.26. Re-rendered the final pages and checked the two changed pages again.
4. **OK.** The local web build validated 389 pages, 156 proofs, 34 diagrams and 15,447 local links. The source check found a matching description for all 34 diagrams in the converted chapters, including `c459ee4329398a27c489` and `a1951fc9f894a7652b63`. The two sections and all 15 results have unique web entries. All 11 proofs have ownership markers.

## D. Changes made

1. Updated the Preface attribution, the Chapter 8 reading route and source comments. Kept all chapter, section and result labels and web identifiers. Broke a long formula at the end of §8.4 across two lines on the page shared with §8.5.
2. In §8.5 corrected the 8.18 references, distinguished the scope of the sources, adjusted the theorem display, specified the 2-category for tensoring adjunctions and the factorization for the overlap, and added three unnumbered headings. Sharpened the SAG and HTT citations.
3. Explained continuous stabilization, rational extension, the failure of strong continuity of $Z$, the order in the arrow category, freeness of the spectral presheaf category, and the pointwise finite proof of Lemma 8.24. Clarified the weaker finitary observation.
4. Expanded the proof of Proposition 8.25 and replaced the decomposition in Proposition 8.26 by Huang's rotated pair. Added the counterexample for the right orthogonal and applied the split sequence in the proof of Theorem 8.17.
5. In §8.6 clarified completion, Heller's criterion, compatibility with sums, the range of the detection theorem, naturality of the product map, the family retract and the scope of the historical remark. Added the infinite-power example.
6. Regenerated the root PDF and updated the Talk 10 items in `TODO.md` without ticking boxes. No bibliography edits, commits, pushes or public deployment.
