# Handoff to Codex: Chapter 10 without a presentation of $D$ (2 December 2026)

## Goal

Chapter 10 (`Chapters/10_Flatness.tex`, rewritten by Claude this morning) currently chooses an accessible localization $q\colon\PSh(A)\to D$ in order to build the $2$-functors $D\otimes-$ (on left adjoints) and $D\otimes^{\mathrm R}-$ (on right adjoints). See `constr:Tensor_On_Adjoint_Strings` and the paragraph before it.

Bastiaan wants:

1. $D\otimes-\colon\PrLst\to\PrLst$ to be taken from the structure of $\PrL$ as a **symmetric monoidal $2$-category**. A construction is in his *Higher category theory* notes: `con:Monoidal_Two_Category_PrL` in `../Higher categories/Chapters/projection-formula.tex`.
2. **Never** to choose a presentation of $D$ as a localization of a presheaf category, anywhere in the chapter. The same goes for choosing $\kappa$ and a small model of $(D^\kappa)^{\op}$, as in Section 10.7.

The central difficulty is to still prove the comparison with $D\otimes^{\acc}-$ (`prop:Accessible_Tensor_Restrictions`), together with everything downstream of it.

This is a **research and planning task**. Do not edit `Chapters/`.

## Where the presentation is currently used

Check this list against the file; it may not be complete.

1. **`constr:Tensor_On_Adjoint_Strings` and the paragraph before it, including `eq:Tensor_Presheaf_Square`.**
   - $D\otimes-$ on strings of left adjoints is a fiberwise localization of $\Fun_{[n]}(A^{\op},E)$, via `lem:Localization_Of_Cartesian_Strings`.
   - The formula $(D\otimes\tau)_{d\otimes x}\simeq d\otimes\tau_x$ for natural transformations is derived from this model.
   - $D\otimes^{\mathrm R}-$ is postcomposition on $\Fun^{\lim}(D^{\op},-)$. That part needs no choice, but its adjointness to $D\otimes L$ is proved using local diagrams in $\Fun(A^{\op},-)$.
2. **`prop:Accessible_Tensor_Restrictions`.**
   - The left-adjoint case identifies $\operatorname{str}(D\otimes T)$ with the fiberwise localization of $\Fun_{[n]}(A^{\op},\operatorname{str}(T))$.
   - The right-adjoint case identifies postcomposition with $D\otimes H$ on local diagrams, for $H$ preserving limits and colimits.
3. **`lem:Tensor_Of_AB6_Square`.** It uses the formula for $D\otimes\tau$ on elementary tensors.
4. **Section 10.7 (`sec:Flatness_Without_Stability`).** It uses $\kappa$, a small model $K$ of $(D^\kappa)^{\op}$, local diagrams, the reflection $q_C$, and $F_D := q_E\circ(F\circ-)$.

## What to work out

### A. $D\otimes-$ from the symmetric monoidal $2$-category

- Read `con:Monoidal_Two_Category_PrL`, together with whatever it relies on, in the *Higher category theory* notes. Determine:
  - what is constructed there and what is only imported;
  - whether it gives $D\otimes-$ as a $2$-functor $\PrL\to\PrL$;
  - how to get the stable version on $\PrLst$, for example as a full sub-$2$-category closed under $\otimes$, or as modules over $\Sp$.
- Give a precise and citable statement of the result we need.
- State and prove the characterization of $D\otimes-$ on $2$-cells that the chapter uses: $(D\otimes\tau)_{d\otimes x}\simeq d\otimes\tau_x$, and $D\otimes\tau$ is determined by this. This should follow from full faithfulness of restriction along $D\times C\to D\otimes C$ on colimit-preserving functors and their natural transformations (`thm:Lurie_Tensor_Product`, or the multilinear universal property in `con:Monoidal_Two_Category_PrL`).
- Decide whether, for the chapter's purposes, $D\otimes-$ is needed only on the $(\infty,2)$-category $\PrLst$, or as a functor $\Str^L\to\Str^L$ over $\simp$. Explain how to pass between the two descriptions.

### B. $D\otimes^{\mathrm R}-$ without choices

There are two candidates:

- **(i)** postcomposition on $\Fun^{\lim}(D^{\op},-)$, which is already choice-free;
- **(ii)** the conjugate of $D\otimes-$ under $(\PrLst)^{\mathrm{co}\,\mathrm{op}}\simeq\PrR_{\st}$. See `Abellan_Gagna_Haugseng_Straightening`, Theorem 5.3.6, and the mates material in the *Higher category theory* notes, `mates-and-spans.tex` and `gray-tensor-product.tex`.

Pick the one that makes the later proofs easiest. If both are used, prove the compatibility. In particular, prove $D\otimes^{\mathrm R}R\simeq(D\otimes L)^R$ without local diagrams. You will need the identification $D\otimes C\simeq\Fun^{\lim}(D^{\op},C)$ and its naturality; check exactly what HA 4.8.1.17 provides.

### C. The comparison with $D\otimes^{\acc}-$

This is the core task: reprove `prop:Accessible_Tensor_Restrictions` without a presentation. Some ideas to try; they are suggestions, not verified.

- **Left adjoints via a universal property.**
  - For a string of left adjoints, the free flag (`lem:Free_Flag_Tuples`) is the category of tuples $(x_j, F_jx_j\to x_{j+1})$, i.e. a lax limit of the string. It is plausibly also the oplax colimit, or some other weighted colimit, of the string in the $2$-category $\PrL$.
  - The inclusions $i_j$ and the right adjoints $r_j$ are all colimit-preserving in this case.
  - If $D\otimes-$ preserves this weighted colimit in the $2$-categorical sense, then $D\otimes T$ is the free flag of the tensored string, naturally in morphisms of strings including non-invertible $2$-cells. This would hold, for instance, because $D\otimes-$ is a $2$-categorical left adjoint, with right adjoint $\FunL(D,-)$ given by the internal Hom.
  - The string $\operatorname{str}(D\otimes T)$ would then be recovered $2$-functorially.
  - Check this against the *Higher category theory* notes, `lax-limits.tex` (`def:AHM_Lax_Limit`, `thm:lax_limits_exist`, `cor:Agreement_Of_Cones_In_Two_Categories`), and against Abellán–Haugseng–Martini.
- **Right adjoints.**
  - Either compare directly in the $\Fun^{\lim}(D^{\op},-)$ model, or deduce the case from the left-adjoint case via conjugation, if that is possible.
  - Note that the recollement $T_R$ of a right adjoint $R$ is *not* simply the recollement of its left adjoint, so a direct conjugation argument may not exist. Investigate this.
- **Minimal coherence.** Determine exactly what the final argument needs, namely the conclusion of `thm:Dualizability_And_Flatness` via `lem:Flatness_AB6_Mate`, `lem:Tensor_Of_AB6_Square` and `lem:Two_Functors_And_Adjunction_Data`. If a weaker comparison than a full equivalence over $\simp$ suffices, for example on a specific square with its $2$-cell and the two adjunctions, say so. Prove the weaker statement, and explain what is lost.

### D. Section 10.7 without choices

- Reformulate the unstable construction without $\kappa$, $K$, local diagrams or $q_C$.
- One natural idea, as in the stable case and in Talk 8: factor an accessible $F$ through its comma category $T_F$, as a left adjoint followed by a right adjoint, and define $F_D$ as $(D\otimes^{\mathrm R}\text{right part})\circ(D\otimes\text{left part})$. Check which functors out of and into the unstable comma category are left or right adjoints. There are possible issues with initial objects, for example whether $F(\varnothing)$ is initial.
- Then redo `lem:Flat_Tensor_Comma_Comparison` and the proof of `rem:Flatness_Unstable` in these terms.
- If this does not work cleanly, report why.

## Ground rules

- **Write only in `Review/`.** The report goes in `Review/codex-flatness-no-presentation-2026-12-02-report.md`. Put LaTeX drafts of replacement text for each affected piece of the chapter in `Review/flatness/no-presentation/`, so that they can later be swapped in.
- **Do not edit** `Chapters/`, `TODO.md`, `web/book.json`, or the *Higher category theory* notes. If something should be added to those notes, for example "tensoring preserves weighted colimits" or the characterization of $D\otimes\tau$, write the proposed statement and proof in `Review/flatness/hct-proposals.md`.
- **Same standards as the previous handoffs.**
  - Give full proofs or clearly marked gaps (`% GAP:`), never sketches presented as proofs.
  - Look up every reference online and give the exact version and number.
  - Clearly separate claims that are (i) verified in a source, (ii) proved by you, (iii) believed but unproved, and (iv) doubtful.
  - Mark everything as AI-drafted (Codex).
- **Conventions.**
  - $\Hom$ for mapping animae (never $\Map$); $\hom$ for mapping spectra.
  - The notes' macros; sentence-case headers; never `\S`.
  - "Together with" only for genuine extra structure.
  - Gluing convention of Chapter 5: objects $(x,y,u\colon x\to\Sigma Fy)$, and $i_C^Ri_D\simeq F$.
  - Readable prose with minimal temporary notation. Bastiaan dislikes abbreviations for categories and functors that could simply be written out.

## Deliverable

`Review/codex-flatness-no-presentation-2026-12-02-report.md`, containing:

1. A verdict: can the presentation be eliminated everywhere? What is the cost in length and in reliance on the *Higher category theory* notes?
2. The precise statements imported from the *Higher category theory* notes and the literature, with exact numbers and the commit or revision used.
3. Points A–D: the approach, full proofs or marked gaps, and the claim-type labels.
4. The drafts in `Review/flatness/no-presentation/`, with a list of which labels of the chapter they replace, which they add, and which they remove.
5. Proposed additions to the *Higher category theory* notes, if any.
