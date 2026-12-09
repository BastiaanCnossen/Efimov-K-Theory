# Localizing invariants of dualizable categories

Throughout, we fix a regular cardinal $\kappa$.

**Definition:** Let $E$ be a stable category. Let $D = \Cat_{\perf}$ or $D = \Pr^{\dual}$. A functor $F\colon D \to E$ is called a *localizing invariant* if $F(0) = 0$ and $F$ sends localization sequences in $D$ to exact sequences in $E$.

**Remark:** Assume $E$ is stable and $F\colon \Cat_{\perf} \to E$ is a localizing invariant. If $C$ has countable coproducts, then $F(C) = 0$.

**Corollary:** Given $E$ and $F$ as above, we obtain a functor$$F^{\cont}\colon \Pr^{\dual} \to E, \qquad C \mapsto \Omega F(\Calk^{\cont}_{\aleph_1}(C)).$$Since the functor $\Calk^{\cont}_{\aleph_1}(-)\colon \Pr^{\dual} \to \Cat_{\perf}$ preserves localization sequences, we see that $F^{\cont}$ is a localizing invariant.

**Proposition:** With $E$ and $F$ as above, and $C \in \PrL_{\omega,\st}$. Then we have$$F^{\cont}(C) = F(C^{\omega}).$$In particular, we have $F^{\cont} \circ \Ind \simeq F$.
**Proof:** We have a cofiber sequence $C^{\omega} = C^{\aleph_0} \to C^{\aleph_1} \to \Calk^{\cont}_{\aleph_1}(C).$ Applying $F$ gives an exact sequence $$F(C^{\omega}) \to F(C^{\aleph_1}) \to F(\Calk^{\cont}_{\aleph_1}(C)).$$Since $C^{\aleph_1}$ admits countable coproducts, the middle term vanishes and we get$$F(C^{\omega}) \simeq \Omega F(\Calk^{\cont}_{\aleph_1}(C)) = F^{\cont}(C).$$
**Proposition:** Assume that $E$ is stable with $\kappa$-filtered colimits. Also assume that the localizing invariant $F\colon \Cat_{\perf} \to E$ preserves $\kappa$-filtered colimits. Then also $F^{\cont}\colon \Pr^{\dual} \to E$ preserves $\kappa$-filtered colimits.
**Proof:** Consider a $\kappa$-filtered diagram $C_{\bullet}\colon I \to \Pr^{\dual}$. For each $i$, consider the diagram$$\begin{CD} C_i @>>> \Ind(C_i^{\omega}) @>>> \Ind(\Calk^{\cont}_{\aleph_1}(C_i)) \\
@VVV & @VVV & @VVV \\
\colim_{i \in I} C_i @>>> \Ind(\colim_{i \in I} C_i^{\omega}) @>>> \Ind(\colim_{i \in I} \Calk^{\cont}_{\omega_1}(C_i)).\end{CD}$$Since $\Ind(-)$ preserves colimits and localization sequences in $\Pr^{\dual}$ are closed under $\kappa$-filtered colimits by [give reference], both horizontal sequences are localization sequences. We may now consider the diagram$$\begin{CD} \colim_{i \in I} F^{\cont}(C_i) @>>> \colim_{i \in I} F(C_i^{\omega}) @>>> \colim_{i \in I} F(\Calk^{\cont}_{\aleph_1}(C_i)) \\
@VVV & @VVV & @VVV \\
F^{\cont}(\colim_{i \in I} C_i) @>>> F(\colim_{i \in I} C_i^{\omega}) @>>> F(\colim_{i \in I} \Calk^{\cont}_{\omega_1}(C_i)).\end{CD}$$Now, both horizontal sequences are exact, and the middle and right vertical maps are isomorphisms by the assumption on $F$. It follows that also the left vertical map is an isomorphism, as desired.

**Theorem:** Let $E$ be a stable category with $\kappa$-filtered colimits. Then composition with $\Ind$ induces an equivalence$$- \circ \Ind\colon \Fun^{\kappa}_{\loc}(\Pr^{\dual},E) \iso \Fun^{\kappa}_{\loc}(\Cat_{\perf},E).$$Its inverse is given by sending $F$ to $F^{\cont}$.
**Proof:** We have already argued that there is a natural isomorphism $F^{\cont} \circ \Ind \cong F$. So it remains to produce a natural isomorphism $(G \circ \Ind)^{\cont} \cong G$. Now, for $C \in \Pr^{\dual}$, we may consider the localization sequence$$C \to \Ind(C^{\aleph_1}) \to \Ind(\Calk^{\cont}_{\aleph_1}(C)).$$ Applying $G$ produces an exact sequence$$G(C) \to G(\Ind(C^{\aleph_1})) = 0 \to G(\Ind(\Calk^{\cont}_{\aleph_1}(C))),$$giving the desired isomorphism $G \cong (G \circ \Ind)^{\cont}.$

### Right Kan extensions

In the remainder of the talk, we will argue that [something I missed. Was it that $F^{\cont}$ is the right Kan extension of $F$ along $\Ind$...?]

**Lemma:** Fully faithful functors in $\Pr^{\dual}$, $\Pr^{LL}_{\st}$ and $\PrL_{\st}$ are closed under pushouts.
**Proof:** Proving to right adjoints, we may equivalently show that right Bousfield localizations are closed under pullbacks. For this, we refer to [Ramzi--Sosnilo--Winges, Lemma 2.7].

**Proposition:** Assume $E$ is stable and that $F\colon \Cat_{\perf}\to E$ is a localizing invariant. Consider a diagram $A \xleftarrow{G} B \xrightarrow{F} C$ in $\Pr^{\dual}$, with $G$ fully faithful. Then there is an equivalence$$F^{\cont}(A) \sqcup_{F^{\cont}(B)} F^{\cont}(C) \iso F^{\cont}(A \sqcup_B C).$$**Proof:** Consider the pushout diagram$$\begin{CD} B @>>> C @>>> 0 \\
@VVV @VVV @VVV \\
A @>>> A \sqcup_{B}^{\cont}C @>>> A/B\end{CD}$$[draw the left vertical map as a hookrightarrow and draw the two \drar[pushout] in both of the square!] By the lemma, the middle vertical map is again fully faithful, and so after applying $F$ we obtain two exact squares. Now consider the diagram$$% https://q.uiver.app/#q=WzAsOCxbMCwwLCJGXntcXGNvbnR9KEIpIl0sWzAsMiwiRl57XFxjb250fShDKSJdLFsxLDEsIkZee1xcY29udH0oQSkiXSxbMSwzLCJGXntcXGNvbnR9KEEgXFxzcWN1cF9CIEMpIl0sWzIsMCwiMCJdLFszLDEsIkZee1xcY29udH0oQS9CKSJdLFszLDMsIkZee1xcY29udH0oQS9CKSJdLFsyLDIsIjAiXSxbMCw0XSxbMCwyXSxbMCwxXSxbMiwzXSxbMSwzXSxbMiw1XSxbNCw3LCIiLDAseyJsZXZlbCI6Miwic3R5bGUiOnsiaGVhZCI6eyJuYW1lIjoibm9uZSJ9fX1dLFs1LDYsIiIsMSx7ImxldmVsIjoyLCJzdHlsZSI6eyJoZWFkIjp7Im5hbWUiOiJub25lIn19fV0sWzMsNl0sWzcsNl0sWzEsN10sWzQsNV1d \[\begin{tikzcd} {F^{\cont}(B)} && 0 & \\ & {F^{\cont}(A)} && {F^{\cont}(A/B)} \\ {F^{\cont}(C)} && 0 \\ & {F^{\cont}(A \sqcup_B C)} && {F^{\cont}(A/B)} \arrow[from=1-1, to=1-3] \arrow[from=1-1, to=2-2] \arrow[from=1-1, to=3-1] \arrow[from=1-3, to=2-4] \arrow[equals, nfold, from=1-3, to=3-3] \arrow[from=2-2, to=2-4] \arrow[from=2-2, to=4-2] \arrow[equals, nfold, from=2-4, to=4-4] \arrow[from=3-1, to=3-3] \arrow[from=3-1, to=4-2] \arrow[from=3-3, to=4-4] \arrow[from=4-2, to=4-4] \end{tikzcd}\]
$$
Then the top and bottom faces are pullback squares, as is the right-hand square. By cancellation, so is the left-hand square. By stability, this is then also a pushout square, as desired.

**Lemma:** Let $C$ be a stable category, and let $x \to y$ be a morphism in $C$. Denote by $y^{\bullet}$ the \v{C}ech conerve, so that $y^{n} = y \sqcup_x y \sqcup_x \dots \sqcup_x y.$ For each $n \geq 1$, we obtain an equivalence$$x \iso \mathrm{Tot}_n(y^{\bullet}) = \lim_{[m] \in \Delta_{\leq n}} y^m.$$Since $\simp \simeq \colim_{n \in \N} \Deta_{\leq n}$, it follows that $x \iso \Tot(y^{\bullet})$.

[For the record: I'm quite confused by this... I may not have recorded the lemma correctly.]

To prove the lemma, we need a small interlude [I think we should make this into an appendix]
### Interlude on cartesian cubes

**Definition:** Let $C$ be a category and let $S$ be a finite set.
(a) An *$S$-cube* is a functor $X\colon \Pp(S) \to C$, where $\Pp(S)$ is the poset of subsets of $S$.
(b) We say that an $S$-cube $X$ is *cartesian* if the map$$X(\emptyset) \to \lim_{S' \in \Pp(S) \setminus \{S\}} X(S').$$is an isomorphism.
(c) Given an $S$-cube $X$ and assume we are given a decomposition $S = T_- \sqcup T \sqcup T_+$. Then we define a functor$$X\vert_{[T_-,T_- \sqcup T]}\colon \Pp(T) \to C, \qquad S' \mapsto X(T_- \sqcup S').$$This is called a *$T$-face*.

**Example:** Let $S = \{0,1,2\}$, so that $S$-cubes are three-dimensional cubes:$$% https://q.uiver.app/#q=WzAsOCxbMCwwLCJYX3tcXGVtcHR5c2V0fSJdLFswLDIsIlhfMiJdLFsxLDEsIlhfMSJdLFsxLDMsIlhfezEyfSJdLFsyLDAsIlhfMCJdLFszLDEsIlhfezAxfSJdLFszLDMsIlhfezAxMn0iXSxbMiwyLCJYX3swMn0iXSxbMCw0XSxbMCwyXSxbMCwxXSxbMiwzXSxbMSwzXSxbMiw1XSxbMyw2XSxbNyw2XSxbMSw3XSxbNCw1XSxbNCw3XSxbNSw2XV0= \[\begin{tikzcd} {X_{\emptyset}} && {X_0} & \\ & {X_1} && {X_{01}} \\ {X_2} && {X_{02}} \\ & {X_{12}} && {X_{012}} \arrow[from=1-1, to=1-3] \arrow[from=1-1, to=2-2] \arrow[from=1-1, to=3-1] \arrow[from=1-3, to=2-4] \arrow[from=1-3, to=3-3] \arrow[from=2-2, to=2-4] \arrow[from=2-2, to=4-2] \arrow[from=2-4, to=4-4] \arrow[from=3-1, to=3-3] \arrow[from=3-1, to=4-2] \arrow[from=3-3, to=4-4] \arrow[from=4-2, to=4-4] \end{tikzcd}\]
$$

We may let $T = \{0,1\}$. Taking $T_{-} = \emptyset$ and $T_+ = \{2\}$, the corresponding $T$-face is the "top" of the square, whereas for $T_- = \{2\}$ and $T_+ = \emptyset$, the corresponding $T$-face is the "bottom" of the square.

**Remark:** Let $C$ be a category and $S$ a finite set. Let $X$ be an $S$-cube and assume there exists some strict subset $T \subsetneq S$ such that every $T$-face of $X$ is cartesian. then $X$ is already cartesian.

We can now prove the lemma. We may assume $S = \{0, 1, \dots, n\}$ for some $n$. Consider the $S$-cube $X\colon \Pp(S) \to C$ given by$$X(\emptyset) = x \qquad \text{ and } \quad X(S') = y \sqcup_x \dots \sqcup_x y \quad \text{ for } \abs{S'} \geq 1.$$(I suppose more formally this is defined as a left Kan extension from the subcategory of subsets of cardinality at most 1...?) Now let $T = \{i,j\}$. Consider  [I wasn't able to read...]$$\begin{CD} X @>>> Z @>>> \\
Y @>>> Z \sqcup_X Y @>>> \end{CD}$$It follows that every $T$-face is cocartesian. By stability, every $T$-face is cartesian. By the remark, this means it is already cartesian. We then get $$\lim_{m] \in \simp_{\leq n}} y^m = \lim_{S' \in \Pp([n]) \setminus \{\emptyset\}} y^{S} = x,$$where for the first equality we use that the map $\Pp([n]) \setminus \{\emptyset\} \to \simp_{\leq n}$ is initial.

In the rest of the talk, we let $\kappa$ be an uncountable regular cardinal.

**Setup:** Consider the subcategories $(\Cat_{\perf})^{\kappa,\op} \subseteq (\Cat_{\perf})^{\op}$ and $(\PrL^{\dual})^{\kappa,\op} \subseteq (\PrL^{\dual})^{\op}$. We define a pretopology $\pi$ on both of these categories by defining a collection of maps $(A \to A_i)_{i \in I}$ to be a $\pi$-covering if $I = *$ and the functor $A \hookrightarrow A_1$ is fully faithful. This gives rise to a Grothendieck topology we denote $\tau$.

**Claim:** The topology $\tau$ is subcanonical. Indeed, if $A \hookrightarrow B$ is fully faithful, then for each $C$ we have $\Map(C,A) \iso \Map(C,\Tot B)$, as $A \iso \Tot B$. This in turn follows since pushouts along fully faithful functors are also pullbacks. [I don't get this. This should be made clearer!]

**Proposition:** Let $E$ be stable, and let $F\colon \Cat_{\perf} \to E$ be a localizing invariant. Then both $F$ and $F^{\cont}\colon \Pr^{\dual} \to E$ are $\tau$-sheaves.
**Proof:** It suffices to show that $F^{\cont}$ is a $\tau$-sheaf. [Why?] Consider a fully faithful functor $C \hookrightarrow D$ in $\Pr^{\dual}$. Since $F^{\cont}$ is a localizing invariant, $F^{\cont}(D^{\bullet}$) is the \v{C}ech nerve of the map $F^{\cont}(C \to D)$. Since the target is stable, the latter map is an effective epimorphism by the lemma, so we get $F^{\cont}(C) \cong \Tot (F^{\cont}(D^{\bullet}))$.

We use the following result as a black-box:
**Theorem:** (1) $\Pr^{\dual}$ is $\alelph_1$-presentable
(2) For a dualizable catetory $C$, the following are equivalent:
	(a) $C$ is a $\kappa$-compact object in $\Pr^{\dual}$ (or equivalently, in $\PrL_{\st,\kappa})
	(b) $C$ is dualizable in $\PrL_{\st,\kappa}$
	(c) There exists a localization sequence in $\Pr^{\dual}$ of the form$$C \to \Ind(A) \to \Ind(B),$$where $A$ and $B$ are $\kappa$-compact objects of $\Cat_{\perf}$.
**Theorem:** Let $E$ be a presentable stable category, and let $F\colon \Cat_{\perf} \to E$ be an accessible localizing invariant. Then $F^{\cont}$ is the right Kan extension of $F$ along the functor $\Ind\colon \Cat_{\perf} \hookrightarrow \Pr^{\dual}$.
**Proof:** *Step 1:* It suffices to prove that $F^{\cont}\vert_{(\Pr^{\dual})^{\aleph_1}}$ is the right Kan extension $F\vert_{(\Cat_{\perf})^{\aleph_1}}$ along $\Ind$.
*Step 2:* Let $C$ be a $\kappa$-compact object of $\Pr^{\dual}$. By a theorem, there exists a fullly faithful functor $C \hookrightarrow D$, such that $D^{\aleph_0}$ is $\kappa$-compact in $\Cat_{\perf}$. Now, consider the \v{C}ech conerve $D^{\bullet}$. Consider the $n+1$ many maps $D \to D^n$. Their images generate $D^n$. One can deduce from this that $D^n$ is compactly generated and $\kappa$-compact. From this, we see that $(D^n)^{\aleph_0}$ is $\kappa$-compact (as $\Ind$ reflects $\kappa$-compact objects).
Now, consider the functor $\Phi_C\colon (\Cat_{\perf})\catop \to \An, \qquad A \mapsto \Map(C,\Ind(A)).$This is a $\tau$-sheaf since it is a representable sheaf.
**Claim:** The map $y(D^{\aleph_0}) \to \Phi_C$ is an effective epimorphism.
For this, it suffices to show it admits local sections.
*Step 3:* We now prove the claim. It suffices to show that for each $x \in E$, we have $\Hom_E(x,\Ran(F)) \iso \Hom_E(x,F).$
Indeed, we have $\Hom_E(x,\Ran(F)) = \Hom_E(x,\lim_C \to \Ind(A)} F(A)) = \Nat(\Phi_A, \Hap(X, ...)) = \Tot \Map_E(x, F(D^{\bullet})) = \Tot \Hom_E(x, F^{\cont}(D^{\bullet})) = \Hom_E(x,F^{\cont}(C)).$$Here the last equation holds because of $F$ being a $\tau$-sheaf.

[I probably made lots of typos here.]