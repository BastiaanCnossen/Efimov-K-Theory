# Sheaves on $\bbR$ and K-theory of infinite products

Let $X$ be a locally compact Hausdorff space. Then the category $\Shv(X;\Sp)$ is dualizable.

Today, we will prove another version: if $M$ is a manifold, then $\Shv(M;\Sp)$ is dualizable. This is a bit easier to prove.

The trick is that we will reduce to $\R^- := [-\infty,\infty)$. For convenience of notation, we will in fact work with the half-open interval $[0,1)$.

**Notation:** Let $\R = (0,1)$, $\R^- = [0,1)$, $\R^+ = (0,1]$, $\overline{\R} = [0,1]$. We have open inclusions$$\R \hookrightarrow \R^- \hookrightarrow \overline{\R}$$ and closed inclusions$$\{0\} \hookrightarrow \R^-, \qquad \qquad \{1\} \hookrightarrow \overline{\R}.$$These open-closed decompositions give short exact sequences (in fact, recollements [should probably draw it with all the six arrows!]) $$\Shv(\R;\Sp) \to \Shv(\R^{-};\Sp) \to \Sp$$and $$\Shv(\R^-;\Sp) \to \Shv(\overline{\R};\Sp) \to \Sp.$$So, to show $\Shv(\R;\Sp)$ is dualizable, it suffices to show that $\Shv(\R^-;\Sp)$ is dualizable.

Consider any dualizable $C$, and let $E$ be a localizing invariant. Then there are exact sequences$$E(\Shv(\R;\Sp)) \to E(\Shv(\R^{-};\Sp)) \to E(\Sp) \qquadtext{ and } E(\Shv(\R^-;\Sp)) \to E(\Shv(\overline{\R};\Sp)) \to E(\Sp).$$
**Theorem (Efimov):** For any dualizale category $C$ and any localizing invariant $E$, we have $E(\Shv(\R^-;C)) = 0$.

**Corollary:** We have $E(\Shv(\R;C)) = \Omega E(C)$ and $E(\Shv(\overline{\R};C)) = E(C).$

## 1.1) Sheaves on $\R^-$
The idea of the proof is as follows. For any $0 < a < b < 1$, there is a pushout square$$\begin{CD} (a,b)@>>> [0,b) \\
@VVV & @VVV \\
(a,1) @>>> [0,1)\end{CD}$$
in $\Open(\R^-)$, which is also a pullback square.

To analyze $\R^-$, we will introduce an alternative topology on its underlying set.

**Definition** ($\gamma$-topologies)
$\R_{<}$ is the interval $[0,1)$ equipped with the topology whose opens are exactly those subsets of the form $[0,b)$. Similarly, we let $\R_{>}$ be the interval $(0,1)$ equipped with the topology whose opens are precisely those subsets of the form $(a,1)$.

So $\Open(\R^-_{<}) \cong ([0,1],\leq)$. A functor $\Ff \colon \Open(\R^-_{<})\catop \to C$ is a sheaf if and only if the following two conditions are satisfied:
(1) $\Ff(\emptyset) = *$
(2) $\Ff$ preserves cofiltered limits.

**Corollary:** $\Shv(\R^-_<;\Sp) = \mathrm{Stab}^{\mathrm{cont}}((0,1],\leq)$. In particular, $\Shv(\R^-_<;\Sp)$ is dualizable.

[I'm not entirely sure what the notation $\mathrm{Stab}^{\mathrm{cont}}$ means... I think it is some kind of left adjoint of the inclusion of dualizable categories into the category of compactly assembled categories and functors commuting with $\hat{y}$ or something. If this is indeed the case, I think we should add a small discussion of this in some earlier chapter.]

Note that each of these new opens were already open in the original topology, and so we get continuous maps of the form$$\R^-_{<} \xleftarrow{\phi^-_<} \R^- \xleftarrow{j} \R \xrightarrow{\phi_{>}} \R_{>}.$$Our goal is to show there is a recollement of the form$$\Shv(\R^-_{<}) \xrightarrow{(\phi^-_<)^*} \Shv(\R^-) \xrightarrow{j_!(\phi_>)^*} \Shv(\R_{>}),$$where from now on we will always denote $\Shv(X;\Sp)$ simply by $\Shv(X)$, leaving the spectrum coefficients implicit. The map $\phi^-_<$ induces$$(\phi^-_<)^*\colon \Shv(\R^-_<) \rightleftarrow \Shv(\R^-)\noloc (\phi^-_<)_*$$
**Lemma:** (1) For $\F \in \Shv(\R^-_<)$, we have$$(\phi^-_<)^*\Ff(([0,b)) = (\phi^-_<)^*\Ff((a,b)) = \Ff([0,b)).$$(2) Moreover, $(\phi^-_<)^*$ is fully faithful, with essential image [...]
**Proof:** We start with (1). Let $\widetilde{\Ff}$ be the presheaf pullback, that is,$$\widetilde{\Ff}((a,b)) = \colim_{(a,b) \subseteq [0,a)]} \Ff([0,b)).$$(Note that this definitionally agrees with $\widetilde{\Ff}([0,b)).$)

Then $(\phi^-_<)^*\Ff$ is the sheafification of $\widetilde{\Ff}$, which is obtained from $\Ff$ by transfinitely applying the dagger operation $(-)^{\dagger}$. So it suffices to show that $(-)^{\dagger}$ doesn't change the value of $\widetilde{\F}$.

More precisely: consider some $G \in \PSh(\R^-;\Sp)$ satisfying the following two conditions:
(a) Each restriction map $G([0,b)) \to G((a,b))$ is an isomorphism;
(b) Each map $G([0,b)) \to \lim_{c \rightuparrow b} G([0,c))$ is an isomorphism.
Then $G^{\dagger}$ also satisfies (a) and (b), and moreover we have $G([0,b)) \iso G^{\dagger}([0,b))$.

To show this, recall that by definition we have$$G^{\dagger}((0,b]) = \colim_{\underline{\Uu} \in \mathrm{Cov}(a,b)} (\lim G(\underline{\Uu})).$$
We now appeal to the *Lebesgue Number Lemma*, which implies that among all covering sieves, there is a cofinal collection of them, namely those of the form [Here Roxanne drew a nice picture with many overlapping open intervals $I_n$ such that each interval $I_n$ only intersects its two direct neighbors $I_{n-1}$ and $I_{n+1}$.]

For such covering sieves, we have$$G(\underline{\Uu}) = \lim( \begin{tikzcd} \dots \drar{\cong} && G(I_n) \dlar \drar{\cong} && G(I_{n+1}) \dlar \drar{\cong} \\
& G(I_{n-1} \cap I_n) && G(I_n \cap I_{n+1}) && \dots. \end{tikzcd})$$By assumption, all the rightward pointing maps are assumed to be isomorphisms, and so this limit reduces to $\lim_{c \rightuparrow b} G([0,c))$. But this agrees with

[Some stuff I missed.]

Similarly to (1), for ...$$\im j_!(\phi^-_>) = \{\Ff \in \Shv(\R^-) \mid \Ff((a,1)) \iso \Ff((a,b)), \mathrm{stalk} \Ff_0 = 0},$$where $\Ff_0 = \colim_{c \to 0} \Ff([0,c)).$ Now form the exact square$$\begin{CD} \Ff([0,1)) @>>> \Ff((0,1))) \\
@VVV & @VVV \\
\Ff([0,b)) @>>> \Ff((a,b)).\end{CD}$$
We thus get that $\im j_1(\phi_>)^* = \ker(\phi^-_<)_*$. All in all, this shows that the sequence we had above is actually an exact sequence:
$$\Shv(\R^-_{<}) \xrightarrow{(\phi^-_<)^*} \Shv(\R^-) \xrightarrow{j_!(\phi_>)^*} \Shv(\R_{>}).$$This also provides all the additional adjoints [Roxanne drew the two quadruple adjunctions].

**Corollary:** The category $\Shv(\R^-)$ is dualizable, and it sits in a split exact sequence in $\Pr^{\dual}$ as above.

## 1.2) Sheaves on $\R^-_{<}$

Throughout this section, we fix a dualizable category $C$. [It might be the case that we could just work with $C = \Sp$ throughout...]

Choose a countable dense subset $A \subseteq \R$. A $C$-valued sheaf $\Ff$ on $\R^-_<$ determines a functor$\Aa\colon ([0,1),\leq) \to C, \qquad b \mapsto \Ff([0,1-b)).$ Since $\Ff$ is a sheaf, this is right Kan extended from the sub-poset $(A,\leq)$. This process defines a fully faithful functor$$i\colon \Shv(\R_{<};C) \hookrightarrow \Fun((A,\leq),C).$$We claim that this functor admits a left adjoint which in turn admits a left adjoint. To see this, consider the functor$$Z\colon \prod_{a \in A} C \to \Fun((A,\leq),C), \qquad (c_i)_{i \in A} \mapsto (\dots \to c_i \xrightarrow{0} \dots \xrightarrow{0} c_j \xrightarrow{0} \dots \xrightarrow{c_k} \to \dots).$$ **Lemma:** The functor $Z$ is fully faithful and admits a left and a right adjoint.
**Proof:** A diagram of the form$$\begin{CD}c_i @>0>> \dots @>0>> c_j @>0>> \dots @>0>> c_k \\
@VVV &&& @VVV &&& @VVV\\
d_i @>0>> \dots @>0>> d_j @>0>> \dots @>0>> d_k
\end{CD}$$is equivalent to the data of a collection of maps $c_j \to \fib(d_j \to \lim_{j < k} d_k)$. This allows us to construct a right adjoint to $Z^R$ given by$$Z^R(d_i \to ... \to d_k) = (\fib(d_j \to \lim_{j < k} d_k))_{j \in A}.$$
We also get a left adjoint $Z^L$ [I didn't understand this part] and we get a recollement$$\prod_A C \to \Fun((A,\leq),C) \to \Shv(\R_<;C)$$[I also didn't get this part.]

We now wish to claim that $Z^L$ is a "universal $K$-equivalence". Let us define this notion.

**Definition** Let $A$ and $B$ be dualizable categories. A map $F\colon A \to B$ in $\Pr^{\dual}$ is called a *universal $K$-equivalence* if there exists a functor $G\colon B \to A$ in $\Pr^{\dual}$ such that we have the relations$$[F \circ G] = [\id] \qquadtext{ and } [G \circ F] = [\id]$$in $K(\Fun^{LL}(B,B))$ and $K(\Fun^{LL}(A,A)),$ respectively.

**Observation:** Any localizing invariant takes universal $K$-equivalences to isomorphisms.

**Outline of the proof:** Set $\Aa := \Fun((A,\leq),C)$ and $\Bb := \prod_{A} C$. Fix a bijection $\N \iso A$, and let $A_n \subseteq A$ be the image of $\{0,\dots,n\}$. We define$$\Aa_n := \Fun((A_n,\leq),C) \qquadtext{ and } \Bb_n := \prod_{A_n} C.$$Our goal is to construct an adjunction $F\colon \Aa \rightleftarrows \Bb \noloc G$$with a natural transformation $F \to Z^L$ satisfying the condition that the mate $Z^L G \to \id$ is an isomorphism. [Something seems wrong with this mate. Perhaps I should have reversed some arrows or something.]

$G$ is a universal invariant.

Now, we have$$\Aa = \colim_n^{\dual} \Aa_n$$along the inclusions. We also have$$\Bb = \bigoplus_A C =\colim_n \Bb_n$$For each $k < n$, there are short exact sequences$$\Aa_k \xrightarrow{i_k^n} \xleftarrow[swap]{p_k^n} \Aa_n \xhookrightarrow{L_n} \xtwoheadleftarrow{U_n} \Aa$$in $\Pr^{\dual}$. [The previous diagram is pseudocode. Please draw the proper diagram with tikzcd, with the two adjuntions using [shift left] etcetera.]

We define the functor $\phi\colon \Aa \to \Aa$ by$$\phi := \oplus_n \cofib(L_nU_n \to \id).$$by taking the colimit of the functors$$\Aa_n \to \Aa_n, \qquad \bigoplus_{0 \leq k \leq n} \cofib(i_k^np_k^n \to \id).$$The canonical transformations $L_{n-1}U_{n-1} \to L_nU_n$ induce transformations$$\phi \oplus \id \to \phi$$whose fiber is $F$.