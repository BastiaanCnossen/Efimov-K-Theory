# Handoff to Codex: the higher-categorical part of "dualizable = flat" (1 December 2026)

## Goal

Talk 8 (Marc Hoyois, 1.12.2026; raw notes in `Talk 8.md`) proved Efimov's theorem that a presentable stable category is dualizable if and only if it is flat. The proof was given via an **oplax 2-functor**
$$D \otimes (-)\colon \Pr^{\mathrm{acc}}_{\mathrm{st}} \to \Pr^{\mathrm{acc}}_{\mathrm{st}},$$
built from recollements (correspondences). Bastiaan wants this $\infty$-categorical construction in the notes, done properly and with all gaps filled. The by-hand check in the homotopy 2-category is **not** what we want, though it may be used as a sanity check.

Your job is to work out the remaining mathematics and propose how to fit it into the notes. This also includes deciding which general higher-categorical parts belong in Bastiaan's *Higher category theory* notes rather than in the Efimov notes. **This is a research and planning task. Do not edit chapter files.**

## Ground rules

- Write only in `Review/`. Your output goes in `Review/codex-flatness-2026-12-01-report.md`. You may add scratch files under `Review/flatness/`.
- Do not edit:
  - `Chapters/*.tex`: Claude is editing Chapters 2 and 5 concurrently.
  - `TODO.md`, `web/book.json`, and anything in the *Higher category theory* repository (`../../Higher categories/`; on Windows `C:\Users\LocalAdmin\Documents\GitHub\Notes\Higher categories`). Read that repository, but only propose changes to it.
- Everything you write is AI-drafted, so say so. Clearly separate four kinds of claim:
  - (i) verified against a source (give the URL, version and exact number);
  - (ii) proved by you (give the full proof);
  - (iii) believed but not proved;
  - (iv) false or doubtful.

  Never present (iii) as (ii).
- Do not cite anything from memory. Look up every reference you give: theorem numbers, arXiv versions, publication data.

## Conventions to use

These are the conventions the notes will use once Claude's edit to Chapter 5 is done.

- **Semiorthogonal decompositions.**
  - $E = \langle C_1,\dots,C_n\rangle$ means there are no nonzero maps from $C_i$ to $C_j$ for $i > j$ (Efimov's convention; `def:Semiorthogonal_Decomposition`, Chapter 2).
  - In $E = \langle C, D\rangle$, $i_C$ has a left adjoint and $i_D$ has a right adjoint.
  - Efimov's definition requires both inclusions to be strongly continuous. A *recollement* will drop strong continuity of $i_C$ and only ask that $i_C$ has a right adjoint.
- **Gluing** (`constr:Semiorthogonal_Gluing`, Chapter 5, after the switch). For an accessible exact $F\colon D \to C$:
  - $C \oplus_F D$ has objects $(x, y, u\colon x \to \Sigma F(y))$ with $x \in C$, $y \in D$;
  - the inclusions are $i_C(c) = (c,0,0)$ and $i_D(d) = (0,d,0)$;
  - then $i_C^R i_D \simeq F$.
- **Dictionary to the talk.** The talk's $\langle C_1, C_0\rangle_F$ with $F\colon C_0 \to C_1$ and objects $(x_0, x_1, \phi\colon x_1 \to \Sigma F(x_0))$ is our $C_1 \oplus_F C_0$. Put $C = C_1$ and $D = C_0$.
- **Macros and style.** Use the notes' macros (`preamble.tex`). Use sentence-case headers. Never use `\S`: it is the sphere spectrum, so write "Section~". Use $\Pr^L$, $\Pr^R$ (`\PrL`, `\PrR`) and $\Pr^{\mathrm{acc}}_{\mathrm{st}}$.

## Known errors in the raw notes

The following are transcription or presentation errors in `Talk 8.md`. Don't spend time on them, but don't copy them either.

- **Factorization lemma.** The right statement is: $F = i_C^R \circ i_D$ with $i_D\colon D \to C\oplus_F D$ in $\Pr^L$ and $i_C^R = \mathrm{fib}(u)$ in $\Pr^R$. (In the talk's notation: $i_0 \in \Pr^L$, $i_1^R \in \Pr^R$.)
- **Orientation.** The definition writes $\langle C_0, C_1\rangle$ where $\langle C_1, C_0\rangle$ is meant.
- **Six-functor diagrams.** The diagrams contain garbled adjoint names. The correct functors are $i_0 \dashv i_0^R \dashv i_0^{RR}$ with $i_0^{RR}(x_0) = (x_0, \Sigma F x_0, \mathrm{id})$, and $i_1^L \dashv i_1 \dashv i_1^R$.
- **Definition of oplax functor.** "An oplax functor is an arbitrary functor over $\Delta$" is wrong as stated. Bastiaan and Claude both expect that it should be a functor over $\Delta$ that preserves cartesian edges over **inert** maps. Settle this precisely.

## Tasks

### 1. Literature

Find and verify the following.

- **Efimov, *K-theory and localizing invariants of large categories* (arXiv 2405.12169).**
  - Which arXiv version(s) contain the oplax-functor construction?
  - Which version replaced it with by-hand checks?
  - Give the exact numbers of the flatness theorem and of the auxiliary statements in each version. The notes otherwise use v4 numbering.
- **Oplax and lax functors of $(\infty,2)$-categories via (co)cartesian fibrations over $\Delta$, or over $\Delta^{\mathrm{op}}$, preserving (co)cartesian edges over inert maps.** Candidate sources include Gaitsgory–Rozenblyum (Vol. I, Chapter 10 and Appendix A), Haugseng (*On lax transformations, adjunctions, and monads*), Abellán (*Comparing lax functors of $(\infty,2)$-categories*), and Abellán–Gagna–Haugseng (straightening). Check what each actually says. Settle:
  - which variance gives *oplax* rather than *lax*, given that our comparison map runs $D \otimes (T_{12} \circ T_{01}) \to (D\otimes T_{12}) \circ (D \otimes T_{01})$;
  - whether normality (strict units) is needed or automatic here.
- Any other literature that treats "recollements = functors" functorially, or the 2-category of correspondences/recollements. Possible places: DKSS on spherical adjunctions, Barwick–Glasman–Nardin, Ayala–Mazel-Gee–Rozenblyum on stratifications, Lurie HA A.8.

### 2. Mathematics

Give precise statements and full proofs, or clearly marked gaps.

1. **The 2-categories.**
   - Define $\Pr^{\mathrm{acc}}_{\mathrm{st}}$ as an $(\infty,2)$-category, with $\Pr^L_{\mathrm{st}}$ and $\Pr^R_{\mathrm{st}}$ as wide, locally full sub-2-categories.
   - Construct the 2-functors $D \otimes -$ on $\Pr^L_{\mathrm{st}}$ and on $\Pr^R_{\mathrm{st}}$.
   - State precisely how they are related. The $\Pr^R$ one is obtained by passing to right adjoints, so a 2-functor $(\Pr^L)^{\mathrm{co}\,\mathrm{op}}$-type equivalence will be needed; get the variance right.
2. **The simplicial object $\mathrm{Corr}'$.**
   - Make $[n] \mapsto \{T = \langle C_n,\dots,C_0\rangle\}$ precise as a functor $\Delta^{\mathrm{op}} \to \widehat{\Cat}$, including degeneracies. It is not clear what a degeneracy should do to a recollement, so think about the right model.
   - Possible reformulation, which is speculative and only a suggestion to check: is $\mathrm{Corr}'_n$ equivalent to normal (op)lax functors $[n] \to \Pr^{\mathrm{acc}}_{\mathrm{st}}$? An $(n+1)$-step recollement remembers all the $F_{ij}$ together with comparison maps $F_{ik} \to F_{jk}F_{ij}$ (the Segal unit), not only a composable chain. If so, "$\mathrm{Corr}' \to \Pr^{\mathrm{acc}}_{\mathrm{st}}$ over $\Delta$" might be a version of a general fact about oplax functors, which would belong in the *Higher category theory* notes.
3. **Segal condition.**
   - Show that the Segal unit $\langle C_2,C_1,C_0\rangle \to \langle C_2,C_1\rangle \times_{C_1} \langle C_1,C_0\rangle$ exists, as a right adjoint of the restriction.
   - Show that $\mathrm{Corr} \subseteq \mathrm{Corr}'$, defined by invertibility of the Segal units, is a Segal object. Note that invertibility for all inner triples of $[n]$ is needed, not only one.
4. **Univalence.** Is $\mathrm{Corr}$ univalent (complete)? If not, does it matter, i.e. can one pass to the completion, or compare directly with $\Pr^{\mathrm{acc}}_{\mathrm{st}}$?
5. **Comparison with $\Pr^{\mathrm{acc}}_{\mathrm{st}}$.**
   - Construct the functor $\widetilde{\mathrm{Corr}} \to \widetilde{\Pr}^{\mathrm{acc}}_{\mathrm{st}}$ over $\Delta$ honestly; don't stop at an informal description on objects.
   - Prove that it is an equivalence, reducing fiberwise to $\mathrm{Corr}_n \simeq \Fun([n], \Pr^{\mathrm{acc}}_{\mathrm{st}})^{\simeq}$, or whatever the correct fiber is. The case $n=1$ is the talk's $\mathrm{Corr}(C_0,C_1) \simeq \Fun^{\mathrm{ex}}(C_0,C_1)$, at the level of categories rather than spaces. Check which level is needed.
   - Also check presentability: $\langle C_1,C_0\rangle_F$ is presentable if and only if $F$ is accessible.
6. **The oplax functor $D \otimes -$.**
   - Show that $D\otimes -$ preserves recollements: $D \otimes \langle C_1,C_0\rangle_F = \langle D\otimes C_1, D \otimes C_0\rangle_{D\otimes F}$, via adjunctions internal to $\Cat^{\mathrm{colim}}$.
   - Show that it preserves the pushout $T_{012}$. Check the claim that the pullback over $C_1$ along right adjoints is a pushout in $\Pr^L$ along the inclusions.
   - Show that this gives a functor $\widetilde{\mathrm{Corr}'} \to \widetilde{\mathrm{Corr}'}$ over $\Delta$ preserving the right cartesian edges.
   - Show that it is strict if and only if $D$ is flat, in both directions.
7. **Restriction to $\Pr^L$ and $\Pr^R$.** The talk left this as a TODO, and Efimov does not verify it. Prove, coherently, that the oplax functor restricts to the usual 2-functors on $\Pr^L_{\mathrm{st}}$ and $\Pr^R_{\mathrm{st}}$. Identify exactly how much coherence the final argument uses. The argument applies the functor to the (AB6) square for $\Sp$, including its mate 2-cell. Is it enough to know the restriction on 1-morphisms, 2-morphisms and units/counits of the adjunctions $P \dashv P^R$, $\colim \dashv \mathrm{const}$?
8. **Final step.** Write out the argument that flatness implies (AB6) in full:
   - the squares, labelled;
   - the mate;
   - why the image of the $\Sp$-square under the strict 2-functor is the $D$-square together with its mate.

   The notes' (AB6) is `def:AB6` in Chapter 4, and "(AB6) implies dualizable" is `prop:Dualizable_AB6`. See also `rem:AB6_Versus_Naive_Commutation`.
9. **Unstable version.** Marc remarked that stability is not essential. Assess briefly what changes without stability. Comma categories replace the fiber description, and lax pullbacks appear. Do not develop it fully.

### 3. Placement proposal

Survey the *Higher category theory* notes. Read their `AGENTS.md`, `TODO.md` and `meta/`, and note the planning files in the knowledge base they point to. Relevant existing material includes:
- `Chapters/internal-categories.tex` (Segal objects, univalence);
- `straightening.tex`;
- `gray-tensor-product.tex` (lax/oplax transformations, `def:Lax_Functor_Categories`);
- `mates-and-spans.tex`;
- `algebra.tex` and `presentable.tex` ($\PrL$ as a symmetric monoidal 2-category);
- `lax-limits.tex`.

Note that those notes are built on iterated enrichment and *Synthetic Category Theory*. They seem not to contain (op)lax *functors* yet; check this.

Then propose:
- What goes into the Efimov notes. The candidates are:
  - Chapter 10 (`chap:Flatness`, currently empty);
  - a new appendix section, or an extension of `sec:Mates` and `sec:PrL_Tensor_Products` in `A_Categorical_Background.tex`.
- What would naturally go into the *Higher category theory* notes: for instance (op)lax functors via fibrations over $\Delta$, and possibly the oplax-functor statement of task 2.2. Respect their conventions:
  - AI-assisted material never goes into *Synthetic Category Theory*;
  - their Animarium tags are not yet allocated, so propose how the Efimov notes should cite them in the meantime.
- A section-by-section outline for Chapter 10, with dependencies on Chapters 2, 4 and 5 and on the appendix or the HC notes. Estimate the length of each part.
- An honest assessment of each step: routine, or a genuine gap that could take real work. Say whether option (B) is fully achievable or still has a step where you could not find a complete argument.

## Deliverable

`Review/codex-flatness-2026-12-01-report.md`, containing:
1. A summary: is (B) feasible, and what are the remaining gaps?
2. Literature findings, each with URL, version and number.
3. Mathematics: tasks 2.1–2.9, each with a precise statement, a proof or a marked gap, and its claim type (i)–(iv).
4. The placement proposal and the Chapter 10 outline.
5. Drafts are welcome. LaTeX snippets for the key statements are useful, but put them in the report or in `Review/flatness/`, not in `Chapters/`.
