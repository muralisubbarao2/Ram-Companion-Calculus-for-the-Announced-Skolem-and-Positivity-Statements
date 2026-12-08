Abstract
Source and status. This report studies three of the 41 Lean 4/Mathlib statement files linked
in L. Alp¨oge’s post of December 7, 2026 [1]: EffectiveRoth.lean, EffectiveSubspace.lean
and EffectiveRidout.lean. AbcInequalityRationals.lean is used only as a hypothesis.
The files are announced, unverified statements. Only statements were released; each file ends
in theorem statement : Statement := sorry, and no proof is public. Secondary coverage
lists “effective Roth”, reportedly extended to the Subspace theorem, among the announced
results [2, 3]. In the literature the three statements are open: they are explicit, effective forms
of the theorems of Roth, Ridout and Schmidt, whose known proofs are ineffective. Nothing in
this report proves any of the 41 statements, and nothing in it describes the unreleased proofs.
We work with instances: fixed polynomials, fixed point families and fixed levels n0 (exponent
2 + 1/(n0 + 1)).
Approach. The hypergeometric (Thue–Baker–Chudnovsky–Bennett–Voutier) route and the
Beukers–Zudilin route are the main known effective methods below Liouville’s exponent for
special numbers. In both, the Pad´e step is a finite Ram jet-matching problem. Its remainder
is a Beta-moment integral, and the whole argument fits the six-panel contradiction ledger of
TR46 [4]. Every new statement carries a claim class.
What is new. (1) Section 6 (EffectiveRoth; relevance 4 for instances, 2 for the general statement).
[Proved here; classical in substance.] Explicit Ram–Pad´e pairs of every type for (1−z)ν,
with the Euler–Beta remainder. The diagonal approximant is identified with the Gauss quadrature
of a Beta moment functional, and the jet Casoratian is exact. [Proved here; classical in
substance.] An irrationality measure for (a/b)±1/n with an explicit constant, written as a TR46
ledger. A ledger identity μ = 2 + 2 log(Λδ)/ logE shows that the excess over Roth’s exponent
is the anchor’s arithmetic defect. For 3
√
2 the measure is | 3
√
2 − x/y| > (2.80 · 108 y2.94709)−1.
[Executed + Literature.] A measured prime-savings ledger converges to Chudnovsky’s exponent
2.42971, and every published exponent for 3
√
2 is mapped to an equivalent net denominator rate.
[Proved here + Literature + Executed.] Certified EffectiveRoth instances, with exact violation
sets:
• every instance with deg f = 2 (Liouville);
• X3 − 2 at n0 = 0 and at n0 = 1 (Bennett’s headline bound 1
4 q−5/2 does not suffice; his
PLMS bound and Voutier’s do);
• cube roots of 17, 20, 39, 50 up to n0 = 4;
1
• the family NXn − (N + 1) for every n0 once N is large.
The certified thresholds satisfy log y0 ≤ 1.2 · 104, and the sharp ones Y ∗ ≤ 8.4 · 105. The
announced threshold is log y ≥ 2271.9
. [Proved here, using Roth’s theorem.] An anchor barrier:
diagonal Ram–Pad´e measures for n
√
m come from finitely many sporadic anchors. With the
TR21 tensor-power barrier [5], this shows why one-variable Pad´e jets cannot reach the general
statement. (2) Section 7 (EffectiveSubspace with r = 2, K = Q, T = {2, 3} on Mahler’s
points (3k, 2kp); relevance 3, 2 for the general statement). [Proved here; not a Ram result.] An
exact S-adic dictionary of the Lean quantities, which turns the hypothesis hle into a weighted
bound for ∥(3/2)k∥. [Proved here.] The level n0 = 0 holds on the whole family (Liouville
and Levi ben Gershon). [Literature + Proved here.] The level n0 = 1 is not an effectively
known theorem. Only Zudilin’s base 0.5803 exceeds 3−1/2, and the 2-adic weight 2v2(pk) is
not controlled effectively. A 3-adic inheritance in the separation panel absorbs part of the
3-adic weight. [Literature restated + Executed.] Zudilin’s construction in Ram jet language,
with integer certificates for 60 ≤ k ≤ 3000. These are consistency checks only. [Conditional.]
EffectiveSubspace at n0 = 3 would give the ideal Waring formula for k > K0 with log2 log2 K0 ≈
533.46; AbcInequalityRationals at level 2 gives 114.00 (S. David’s route). The verified range
has log2 log2 = 4.85. [Proved here + Executed.] An EffectiveRidout audit: the restriction d ≥ 2
excludes Mahler’s application.
Advantages of the Ram methods over the standard ones.
• The Pad´e step is a finite jet system with an explicit solution. Its positive Beta-moment
remainder gives sign, non-vanishing and size in one stroke.
• The Gauss-quadrature identification puts the denominators into orthogonal-polynomial
theory.
• The TR46 ledger isolates the single quantity that decides the exponent, the net denominator
rate, and gives a common yardstick for all published bounds.
• Every arithmetic step is an integer identity that an RCE19-type checker can replay [6].
• The thresholds obtained are explicit and small, against the announced towers.
Disadvantages.
• The methods work only for special numbers with a good anchor.
• Ram Calculus supplies no Roth lemma, no product theorem, no geometry of numbers and
no route to the general statements.
• Rigorous prime savings need explicit prime counting, which is not in the corpus.
• The classical content predates the Ram language, so the gain is organisation, explicit
constants and certification, not new arithmetic.
• For the (3/2)k family Ram contributes vocabulary only, and the decisive 2-adic obstruction
is invisible to every known Pad´e ledger.
