# Checking Sections 8.5 and 8.6 (Talk 10)

You are a fresh agent. This file gives you all the context you need. Read it completely before starting.

## The project

These are Bastiaan Cnossen's lecture notes on Efimov K-theory for Marc Hoyois's seminar in Regensburg (winter term 2026/27). The repository is this folder.

- **Main file:** `Efimov K-theory Notes.tex`.
- **Chapters:** in `Chapters/`.
- **Bibliography:** `Main_Bibliography.bib` in the sibling folder `Research and notes`. It uses CRLF line endings.
- **Conventions:** read `AGENTS.md` first; it contains the house conventions.
- **Open verification items:** tracked in `TODO.md`. The relevant section is "Talk 10" at the top.

## What changed on 16 December 2026

Claude added two sections at the end of Chapter 8 (`Chapters/08_Localizing_Invariants.tex`). They are based on Talk 10 (Roxanne Huang, 15.12.2026) and three sources:

- Bastiaan's typed talk notes, `Talk 10.md`;
- Roxanne's written notes, `Notes/2026 December - Talk 10 - Roxanne Huang.pdf`;
- Efimov, *K-theory and localizing invariants of large categories*, arXiv:2405.12169v4, Sections 8.4–8.5.

The new sections are:

- **`sec:Sheaves_Real_Line`.**
  - `thm:Half_Line_Vanishing`: Shv([0,1);C) is dualizable and every localizing invariant of dualizable categories vanishes on it.
  - `cor:Real_Line_Desuspension`.
  - `def:Gamma_Topology` and `lem:Gamma_Sheaves`.
  - `lem:Rational_Skyscrapers`: Z and its adjoints, and the short exact sequence ker(Z^L) → Fun(P^op, Sp) → ∏_P Sp, with P = ℚ ∩ (0,1).
  - `def:K_Equivalence` and `lem:K_Equivalence_Inverted`.
  - `lem:Rational_Graded_K_Equivalence`.
  - `prop:Gamma_Pullback`: the Kashiwara–Schapira step.
  - `prop:Half_Line_SOD`.
  - `rem:Half_Line_Finitary`.
- **`sec:Infinite_Products_K_Theory`.**
  - `lem:K_0_Products`.
  - `thm:Localizing_Pi_0_Detection`.
  - `cor:K_Theory_Products`.
  - `rem:K_Theory_Products_History`.

Claude also made smaller changes:

- the introduction of Chapter 8;
- `ex:Kcont_Euclidean_Sheaves` and the overview in Chapter 1;
- the preface paragraph for Chapter 8;
- `web/book.json`;
- two new entries in `web/diagram-descriptions.json`;
- the Talk 10 section of `TODO.md`.

### Deliberate deviations from the talk

1. **The vanishing is proved on compact objects.** Roxanne's notes (her Theorem 1.13) use a swindle with a functor Φ to show [Z∘Z^L] = [id] in K_0 of strongly continuous endofunctors. Claude believes Z is not strongly continuous, since its right adjoint involves sequential limits, but did not prove this.
2. **How the K-equivalence is obtained.** The proof that q = Z^L restricted to compact objects is a K-equivalence follows Efimov's strategy:
   - its inverse g sends a spectrum c in the summand indexed by α to h_α ⊗ c;
   - one shows [g∘q] = [id] by reducing to two classes in K_0(Fun(P, A));
   - those classes are computed with Efimov's Proposition 8.29, which gives an ℕ-indexed semiorthogonal decomposition and a K-equivalence to a product, together with `lem:K_0_Products`.
3. **No Stab^cont.** The notation is avoided entirely. Dualizability of Shv([0,1)_γ) comes from the short exact sequence instead.

## Your task

Check the mathematics and verify every reference in the material listed below. Write a report to `Review/codex-check-talk10-2026-12-16-report.md`.

For each item, give one of the verdicts **OK**, **problem** or **cannot verify**. Say exactly what you checked and where: version, date and printed page for every source.

Fix only clear, local slips directly in the TeX, such as a wrong theorem number, a variance typo or a wrong label, and list every fix. For anything larger, propose a concrete fix in the report and do not rewrite proofs.

### A. References (online)

1. **Efimov, arXiv v4.** Read Sections 8.4 and 8.5 in full and check every citation of them in the new sections and in the source comments:
   - Theorem 8.18;
   - Propositions 8.20, 8.21, 8.26 and 8.29–8.31;
   - Corollaries 8.27 and 8.30;
   - Theorem 8.28.

   In particular:
   - (a) State the exact formulation of **Proposition 8.29**: which ℕ-indexed semiorthogonal decomposition, which adjoints, and which functor to the product is a K-equivalence. Check that it applies as claimed in `lem:Rational_Graded_K_Equivalence`, namely to Fun(P,A) ≃ lim_n Fun(P_n, A) with the relative graded pieces gr_n. If the orientation differs, check whether the argument still works. Claude believes it does, because both diagrams have the same classes of graded pieces in either orientation.
   - (b) Does Efimov's vanishing statement (8.18/8.31) concern all localizing invariants or only accessible or finitary ones? Does the notes' claim for arbitrary localizing invariants follow from his proof?
   - (c) Does Theorem 8.28 match `rem:K_Theory_Products_History`?
2. **Lurie, SAG, Proposition 1.3.1.7.** Is Shv(X;C) ≃ Shv(X;Sp) ⊗ C for presentable C? Check the number and the hypotheses. This was cited from memory.
3. **HTT Section 6.2.2.** Sheafification as a transfinite iteration of the † construction (Proposition 6.2.2.7 or nearby). Is the extension to spectrum-valued presheaves, via Ω^{∞−n}, justified?
4. **Kasprowski–Winges, J. Topol. 12 (2019).** Check two things:
   - Is their main theorem that K-theory of small stable categories commutes with infinite products?
   - What is their Lemma 5.1? It is cited by Efimov, and possibly relevant to `lem:K_0_Products`.
5. **Hebestreit–Lachmann–Steimle, Proposition 2.4.** It is cited in a source comment only. Check what it says.
6. **Internal references.** Check that every `\Cref` target used by the new sections says what is used. In particular:
   - `ex:Recollement_Sheaves`, `lem:Recollement_Strong_Continuity`;
   - `prop:Two_Term_SOD`, `prop:SOD_Dualizable`, `prop:Generation_Dualizable`, `prop:Localization_Sequence_Dualizable`;
   - `ex:Localizing_Additive`;
   - `prop:Products_Small_Projections`, `cor:Products_Dualizable_Calkin`, `prop:Exact_Products_AB6_Dualizable`;
   - `prop:Continuous_Extension_Localizing`, `thm:Continuous_Extension_Equivalence`;
   - the easy half of `thm:Dualizability_And_Flatness`.

### B. Mathematics

1. **`lem:Gamma_Sheaves`:** the description of covering sieves, and the identifications Shv([0,1)_γ) ≃ Shv((0,1)_γ) ≃ Shv((0,1)_{−γ}).
2. **The density/restriction claim before `lem:Rational_Skyscrapers`.**
3. **`lem:Rational_Skyscrapers`:**
   - the formulas for Z^L and Z^R, including variance: functors are contravariant in the poset;
   - full faithfulness of Z;
   - strong continuity of the sequence;
   - the equivalence ker(Z^L) ≃ ker(Z^R).
4. **The claim that Z is not strongly continuous.** Either confirm it with a counterexample or refute it. It only appears in TODO.md, but it justifies the deviation from the talk.
5. **`lem:K_Equivalence_Inverted`:** the semiorthogonal decomposition of Fun([1],B) via e_1, e_2, and the additivity argument.
6. **`lem:Rational_Graded_K_Equivalence`:**
   - q∘g ≃ id;
   - Fun^ex(A,A) ≃ Fun(P,A);
   - the identification of g∘q with Y^0;
   - the semiorthogonal decompositions of Fun(P_n, A) and the formula for gr_n;
   - the computation of the classes of gr_n(Y) and gr_n(Y^0).
7. **`prop:Gamma_Pullback`:**
   - the presheaf pullback;
   - the claim about Q^† (conditions (a) and (b));
   - the Lebesgue/chain-cover cofinality;
   - the identification of the limit over the generated sieve with the zigzag limit (initiality);
   - preservation of (a) and (b) at limit ordinals;
   - the identification of the essential image, including the use of connected components;
   - the mirrored case ψ on (0,1).
8. **`prop:Half_Line_SOD`:**
   - the Mayer–Vietoris argument;
   - Shv_{−γ} = ker(φ_*);
   - strong continuity of both inclusions;
   - which piece comes first in ⟨–,–⟩, against the convention of `def:Semiorthogonal_Decomposition` and `prop:Two_Term_SOD`.
9. **`cor:Real_Line_Desuspension`:**
   - tensoring localization sequences with a dualizable C;
   - the Mayer–Vietoris generation of Shv([0,1]) by extension by zero from [0,1) and (0,1].
10. **The proof of `thm:Half_Line_Vanishing`:** the reduction to C = Sp.
11. **`lem:K_0_Products`:** the relation ≈, transitivity, and that the quotient is a group satisfying the K_0 relations. Are idempotent-completeness issues handled?
12. **`thm:Localizing_Pi_0_Detection`:** both shifting inductions, and naturality in the invariant.
13. **`cor:K_Theory_Products`:**
    - F and F′ are localizing;
    - the identification with F^cont and F′^cont;
    - the retract argument for non-constant families.

### C. Validation

- Run `chktex -q` on Chapter 8.
- Run a full build: `latexmk -pdf -g -interaction=nonstopmode -halt-on-error "Efimov K-theory Notes.tex"`. Report undefined references, citations and multiply defined labels.
- Look at the rendered pages of Sections 8.5–8.6, including the recollement diagram.
- If feasible, run the web build's diagram-description check. `web/README.md` describes how description keys are hashed.

## House rules

- **Notation:**
  - Mapping animae are always `\Hom`, never `\Map`.
  - Never write `\S` for "Section", since `\S` is the sphere spectrum; write "Section~".
  - Sentence-case headers.
  - Use Bastiaan's macros.
- **Exposition:** no "In the talk, …" remarks, no proof-strategy paragraphs, no labelled sub-paragraphs.
- **TODO.md:**
  - Do not tick checkboxes; ticks are reserved for Bastiaan.
  - Mark items you checked as "(checked by Codex, <date>, report §…)".
  - Add new items for anything that remains unverified.
- **Source comments:** mark AI-drafted material in source comments, as the existing comments do.
- **Version control:**
  - Do not commit or push.
  - Leave unrelated working-tree changes alone.
  - Keep repository copies outside `C:\Users\LocalAdmin\Documents\GitHub\`.
