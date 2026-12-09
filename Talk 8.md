# Dualizability = flatness

Today we present yet another characterization of dualizable categories. It is a bit isolated: this section is not used anywhere else in the paper. But the proof of the statement is interesting.

**Definition:** A presentable category $C$ is *flat* if the functor$$C \otimes (-)\colon \PrL \to \PrL$$preserves fully faithful functors.

**Theorem (Efimov):** A presentable stable category is dualizable if and only if it is flat.

One of the two implications is easy, so we will do it straightaway:

**Lemma:** Every dualizable category is flat.
**Proof:** Assume $C$ is dualizable. Then the functor $C \otimes -\colon \PrL \to \PrL$ is isomorphic to $\FunL(C^{\vee},-)$, and this clearly preserves fully faithful functors.

For the other direction, we will use the characterization of dualizable categories in terms of (AB6). We will show that flatness implies (AB6). Recall that this means that for $I$ a set and $F_i\colon J_i \to C$ filtered diagrams, the map$$\colim_{(j_i)_i : \prod_i J_i} \prod_i F_i(j_i) \to \prod_{i \in I} \colim_{j \in J_i} F_i(j)$$is an isomorphism. We may write this as the commutativity of the following diagram:$$\begin{CD} \prod_{i \in I} \Fun(J_i,C) @>{\prod_i \colim_{J_i}}>> \prod_i C \\
@VPVV & @VVPV \\
\Fun(\prod_{i \in I} J_i, C) @>\colim>> C\end{CD}$$There is a canonical transformation in this diagram, obtained as the mate of the analogous commuting square with the vertical maps replaced by their left adjoints.

Since we know (AB6) holds in $\Sp$, the following diagram is known to commute:$$\begin{CD} \prod_{i \in I} \Fun(J_i,\Sp) @>{\prod_i \colim_{J_i}}>> \prod_i \Sp \\
@VPVV & @VVPV \\
\Fun(\prod_{i \in I} J_i, \Sp) @>\colim>> \Sp\end{CD}$$It is now tempting to say: The former square is obtained from the latter by applying $C \otimes -\colon \PrL \to \PrL$, so (AB6) holds for *every* stable presentable category! But this is *false*. The subtlety is that we are using two different functorialities of $C \otimes -$: we may regard it as a functor $\PrL \to \PrL$ (which applies to the two horizontal functors) and as a functor $\PrR \to \PrR$ (which applies to the vertical functors). Each of these are in fact even 2-functors. Since these are two a priori unrelated functorialities, the phrase "apply $C \otimes -$ to square" does not even make sense yet.

Still, this is precisely the idea of the proof: we will ''merge'' these two functorialities into a functor$$C \otimes (-)\colon \Pr^{\mathrm{acc}}_{\st} \to \Pr^{\mathrm{acc}}_{\st},$$where $\Pr^{\mathrm{acc}}_{\st}$ is the category of presentable stable categories and accessible functors.

**Remark:** I believe that Marc said that stability isn't really relevant for this discussion: if $C$ is flat, such an extension exists also on the non-stable categories. But let us restrict to the stable setting in this talk.

The main input is the following:

**Lemma:** Every accessible functor $F\colon C \to D$ between presentable stable categories factors as a composite$$C \to T \to D,$$where the first functor is in $\PrL$ and the second one in $\PrR$.
**Proof:** Take $T = \lra{D,C}_F = \{(x,y,\phi) \mid x \in C, y \in D, \phi\colon g \to \Sigma F(x)\}.$ The functor to $C$ sends $(x,y,\phi)$ to $x$, while the functor to $D$ sends $(x,y, \phi)$ to $\fib(\phi)$.

**Theorem:** Let $C \in \PrL_{\st}$. Then there is an oplax 2-functor$$C \otimes (-) \colon \Pr^{\mathrm{acc}}_{\st} \to \Pr^{\mathrm{acc}}_{\st}$$which extends the 2-functors $C \otimes (-) \colon \PrL_{\st} \to \PrL_{\st}$ and $C \otimes (-)\colon \PrR_{\st} \to \PrR_{\st}.$ Moreover, it is a strict 2-functor if and only if $C$ is flat.

We will prove this theorem below. Assuming it for a moment, we can immediately prove the main theorem:

*Proof of main theorem:* We already proved that every dualizable category is flat. Conversely, if $C$ is a flat stable presentable category, then applying the functor $C \otimes (-) \colon \Pr^{\mathrm{acc}}_{\st} \to \Pr^{\mathrm{acc}}_{\st}$ to the square [use eqref to reference the (AB6) square for $\Sp$] produces the square [use eqref to reference the (AB6) square for $C$], showing that $C$ satisfies (AB6). Hence $C$ is dualizable.

## Reminders on recollements
To prove the theorem, we start with some recollections on recollements.

Let $T \in \Cat_{\st}$, and let $i_0\colon C_0 \hookrightarrow T$ and $i_1\colon C_1 \hookrightarrow T$ be two stable full subcategories. We say that $T$ is a *recollement* of $C_0$ and $C_1$, written $T = \lra{C_0,C_1}$, if the following conditions are satisfied:
(1) The functors $i_0$ and $i_1$ have right adjoints $i_0^R$ and $i_1^R$.
(2) Any map from $C_0$ to $C_1$ in $T$ is zero; equivalently, $i_0^R i_1 = 0$.
(3) The subcategories $C_0$ and $C_1$ generate $T$ as stable subcategories. (Equivalently, the functors $i_0^R$ and $i_1^R$ are jointly conservative.)

We then get adjunctions [draw the tikzcd diagram with the six functors, let me try to write it:] $$\begin{tikzcd} C_0 \rar[shift left]{i_0} \rar[shift right]{i_0^RR} & T \lar{i_0^R} \rar[shift left]{i_^L} \rar[shift right]{i_1^R} & C_1 \lar{i_1}.$$

**Example:** Let $X$ be a topological space, let $Z \subseteq X$ be a closed subspace with inclusion $i\colon Z \hookrightarrow X$, and let $U := X \setminus Z$ with inclusion $j\colon U \hookrightarrow X$. Then $\Shv(X;\Sp)$ is a recollement of $j_!\colon \Shv(U;\Sp) \hookrightarrow \Shv(X;\Sp)$ and $i_*\colon \Shv(Z;\Sp) \hookrightarrow \Shv(X;\Sp)$:$$\begin{tikzcd} \Shv(U;\Sp) \rar[shift left]{j_!} \rar[shift right]{j_*} & T \lar{j^*} \rar[shift left]{i^*} \rar[shift right]{i^!} & \Shv(Z;\Sp) \lar{i_*}.$$
**Example:** The category $T = \Perf(\bbP^1_X) = \lra{\Oo, \Oo(1)}$ is a recollement of the two subcategories $\Perf(X)$ and $\Perf(X)$ via the functors$$i_0 = p^*(-)(1)\colon \Perf(X) \to \Perf(\bbP^1_X)$$and$$i_1 = p^*(-)\colon \Perf(X) \to \Perf(\bbP^1_X),$$where $p\colon \bbP^1_X \to X$ is the projection.

We will now make precise the claim that recollements between $C_0$ and $C_1$ are equivalent to functors from $C_0$ to $C_1$.

**Definition:** Let $C_0$ and $C_1$ be stable categories. We define a category $\Corr(C_0,C_1)$ as$$\Corr(C_0,C_1) := \{(T,i_0,i_1) \mid T \in \Cat_{\st}, i_0\colon C_0 \hookrightarrow T, i_1\colon C_1 \hookrightarrow T, T = \lra{C_1,C_0}.\}.$$
**Proposition:** The functor$$\Corr(C_0,C_1) \to \Fun^{\ex}(C_0,C_1), \qquad (T,i_0,i_1) \mapsto i_1^Ri_0$$is an equivalence.
**Proof:** We claim an inverse is given by sending a functor $F\colon C_0 \to C_1$ to$$\lra{C_1,C_0}_F := \{(x_0,x_1,\phi) \mid x_0 \in C_0, x_1 \in C_1, \phi\colon x_1 \to F(x_0)[1]\}.$$This gives the required six adjunctions$$\begin{tikzcd} C_0 \rar[shift left]{i_0} \rar[shift right]{i_0^RR} & \lra{C_1,C_0}\lar{i_0^R} \rar[shift left]{i_^L} \rar[shift right]{i_1^R} & C_1 \lar{i_1}$$by:$$i_0(x_0) = (x_0,0,0), \qquad i_0^R(x_0,x_1,\phi) = x_0, \qquad i_0^R(x_0) = (x_0, F(x_0)[1], \id),$$$$i_1(x_1) = (0,x_1,0), \qquad i_1^R(x_0,x_1,\phi) = \fib(\phi), \qquad i_1^L(x_0,x_1,\phi) = x_1.$$
One can check all these adjunctions, and that this produces an inverse.

**Remark:** (1) If $C_0$ and $C_1$ are presentable stable categories, then $\lra{C_1,C_0}_F$ is presentable if and only if $F$ is accessible.
(2) Assume $C_0$, $C_1$ and $D$ are cocomplete categories, and let $T = \lra{C_1,C_0}$. Then we the relation$$D \otimes T = \lra{D \otimes C_1, D \otimes C_0}.$$To see this, note that the adjunctions $i_0 \dashv i_0^R$ and $i_1^L \dashv i_1$ are adjunctions internal to $\Cat^{\colim}$. Since $D \otimes -$ is a 2-functor, it preserves these adjunctions. In particular, tensoring with $D$ induces a canonical functor$$D \otimes (-)\colon \Corr(C_0,C_1) \to \Corr(D \otimes C_0, D \otimes C_1).$$Under the identification of the source with $\Fun^{\ex}(C_0,C_1)$ and of the target with $\Fun^{\ex}(D \otimes C_0, D \otimes C_1)$, this produces a functor we will abusively again denote by$$D \otimes (-)\colon \Fun^{\ex}(C_0,C_1) \to \Fun^{\ex}(D \otimes C_0, D \otimes C_1).$$
## Oplax structure on $D \otimes (-)$
The next question we need to address is: how does this construction relate to composition of functors? If we are given functors $F\colon C_0 \to C_1$ and $G\colon C_1 \to C_2$ (always assumed to live in $\Cat_{\st}$ throughout this entire discussion), we may compose them to get $GF\colon C_0 \to C_2$. These three functors correspond to recollements $\lra{C_1,C_0}_F$, $\lra{C_2,C_1}_{G}$ and $\lra{C_2,C_0}_{GF}$.

**Question:** How may we describe $\lra{C_2,C_0}_{GF}$ directly in terms of $\lra{C_1,C_0}_F$ and $\lra{C_2,C_1}_{G}$?

Note there are two canonical projection functors$$i_1^R\colon \lra{C_1,C_0}_F \to C_1, \qquad (x_0,x_1,\phi) \mapsto \fib(\phi)$$and $$i_1^R\colon \lra{C_2,C_1}_{G} \to C_1, \qquad (x_1',x_2', \phi') \mapsto x_1'.$$In the pullback, this gives the relation $x_1' = \fib(\phi)$, giving the description$$P := \lra{C_1,C_0}_F \times_{C_1} \lra{C_2,C_1}_{G} = \{(x_0, x_1,x_2, \phi, \psi) \mid x_i \in C_i, \phi\colon x_1 \to \Sigma F(x_0), \psi\colon x_2 \to \Sigma(G(\fib(\phi))\}.$$
We obtain three canonical inclusions from $C_0$, $C_1$ and $C_2$, e.g. by sending $x_0$ to $(x_0,0,0)$. We will abuse notation and simply write such objects again as $x_0$, $x_1$ and $x_2$. Now, observe:
- We have $\Hom_P(x_i,x_j) = 0 \; \text{ if } \; j > i$
- We have $\Hom_P(x_1,x_0) = \Hom_{C_1}(x_1,F(x_0))$ (one should do this small computation)
- We have $\Hom_P(x_2,x_1) = \Hom_{C_2}(x_2,G(x_1))$ (essentially same little computation)
- Finally we have $\Hom_P(x_2,x_0) = \Hom_{C_2}(x_2,GF(x_0))$.

All in all, we see that the subcategory of $P$ generated by $C_0$ and $C_2$ is canonically equivalent to $\lra{C_2,C_0}_{GF}$. All in all, we get the following description of composition of exact functors from the perspective of recollements:
- Form the above pullback $P$
- Form the subcategories spanned by $C_0$ and $C_2$.

Let us now discuss how this composition of correspondences interacts with tensoring correspondences with a fixed stable presentable category $D$. From now on, all categories are stable and presentable. Given $T_{01} \in \Corr(C_0,C_1)$ and $T_{12} \in \Corr(C_1,C_2)$, we set$$T_{012} := T_{01} \times_{C_1} T_{12}.$$ Note that this is also a pushout in $\PrL$ along $i_1\colon C_1 \hookrightarrow T_{01}$ and $i_ 1\colon C_1 \hookrightarrow T_{12}.$ We then let $T_{12} \circ T_{01}$ be the subcategory of $T_{012}$ generated by $C_0$ and $C_2$.

Now, applying $D \otimes (-)$ to the inclusion $T_{12} \circ T_{01} \hookrightarrow T_{012}$, we get$$D \otimes (T_{12} \circ T_{01}) \to (D \otimes T_{12}) \circ (D \otimes T_{01}) \subseteq D \otimes T_{012}.$$Moreover, if $D$ is flat, then this map is an equivalence.

## A coherent construction

We would now like to take the above idea and use it to turn $D \otimes (-)$ into an oplax 2-functor, with lax structure maps given by the above comparison maps $D \otimes (T_{12} \circ T_{01}) \to (D \otimes T_{12}) \circ (D \otimes T_{01})$ just constructed. Let us first define what oplax 2-functors are.

**Definition:** Under the straightening equivalence$$\Fun(\simp\catop,\Cat) \simeq \Cart(\Delta) \subseteq \Cat_{/\Delta},$$we may identify $\Cat_2$ with a full subcategory of $\Cart(\Delta)$. We will use this identification to identify 2-categories with their corresponding cartesian fibrations over $\Delta$.

From this perspective, an *oplax 2-functor* is an arbitrary functor over $\Delta$. We define the category $\Cat_2^{\oplax}$ of 2-categories and oplax functors as the full subcategory$$\Cat_2^{\oplax} \subseteq \Cat_{/\Delta}$$spanned by those cartesian fibrations $E \to \Delta$ that correspond to 2-categories $\Delta\catop \to \Cat$.

**Construction:** We define a functor$\Corr'\colon \simp\catop \to \Cat, \qquad [n] \mapsto \{T \in \PrL_{\st}, i_k\colon C_k \hookrightarrow T \mid T = \lra{C_n, \dots, C_0}\}.$ Note that this does not satisfy the Segal condition: the canonical functor$\Corr_2' \to \Corr_1' \times_{\Corr'_0} \Corr_1'$ is not necessarily an equivalence. But it always admits a right adjoint, so the failure of the Segal condition is encoded by the unit map, which takes the form$$\eta_{\Segal}\colon \lra{C_2,C_1,C_0} \to \lra{C_2,C_1} \times_{C_1} \lra{C_1,C_0}.$$We can now restrict attention to those triples for which this map is an equivalence. More generally, we can look at those tuples $\lra{C_n, \dots, C_1,C_0}$ for which all the corresponding conditions are satisfied.

**Definition:** We define a subfunctor $\Corr \subseteq \Corr'$ spanned by those objects on which $\eta_{\Segal}$ is an equivalence.

**Lemma:** This satisfies the Segal condition, hence defines a 2-category.
**Proof:** [This probably follows fairly quickly from the above, but would be nice to spell out.] [Also, is the univalence condition satisfied..?]

Now, we may also regard $\Pr_{\st}^{\mathrm{acc}}$ as a 2-category.

**Construction:** There is a functor $\widetilde{\Corr'} \to \widetilde{\Pr}^{\mathrm{acc}}_{\st}$ over $\Delta$, given by sending $\lra{C_n, \dots, C_0}$ to the $n$-tuple of functors $(i_1^Ri_0, i_2^Ri_1,\dots).$ [To do: give descriptions of these total categories and write this functor in a way that makes it clear that it is a well-defined functor rather than just an informal description on objects].

**Lemma:** The composite $\widetilde{\Corr} \hookrightarrow \widetilde{\Corr'} \to \widetilde{\Pr}^{\mathrm{acc}}_{\st}$ is an equivalence.
**Proof:** [TO DO. May check fiberwise, where it boils down to $\Corr([n]) \iso \Fun([n],\Pr^{\mathrm{acc}_{\st})}, which is probably a generalization of what we did before. Perhaps it can in fact be reduced to this case.]

**Construction:** Now, since $D \otimes (-)$ preserves pushouts in $\PrL$, tensoring with $D$ directly produces a functor $D\otimes (-)\colon \widetilde{\Corr} \to \widetilde{\Corr}$ of functors over $\simp$. Under the above identification, this produces the desired oplax 2-functor $D \otimes (-)\colon \Pr^{\mathrm{acc}}_{\st} \to \Pr^{\mathrm{acc}}_{\st}$.

**Remark:** Marc's hates to say this, but in order to check these results, one can check everything 'by hand' in the homotopy 2-category. This is what Efimov does in the updated version of the paper, deleting the oplax functor construction. But the by-hand checks are longer than the oplax functor construction, and Marc thinks they are also just less clear.

**Lemma:** The constructed oplax 2-functor $D \otimes (-)\colon \Pr^{\mathrm{acc}}_{\st} \to \Pr^{\mathrm{acc}}_{\st}$ restricts on $\PrL$ and $\PrR$ to the usual functors $D \otimes (-)\colon \PrL \to \PrL$ and $D \otimes (-)\colon \PrR \to \PrR$.
**Proof:** [TO DO! Efimov doesn't verify this. It is not so hard to see that this holds at the level of individual morphisms. For a coherent proof, one would need to work a bit more carefully! I think this is worth spelling out. As part of this, we should probably spell out the 2-category structures on $\PrL$ and $\PrR$. This is probably worth making into an appendix, recalling basic 2-category stuff.]