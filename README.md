Abstract
Source and status. This report studies two of the 41 Lean 4/Mathlib statement files linked
in L. Alp¨oge’s post of December 7, 2026 [1]: SkolemProblem.lean (seven conjuncts) and
SkolemPositivity.lean (ten conjuncts). The files are announced, unverified statements. Only
statements were released; each file ends in theorem statement : Statement := sorry, and
no proof is public. Secondary coverage reports decidability of Skolem’s problem as one announced
corollary [2, 3]. Most of the conjuncts are open problems or explicit strengthenings
of them (Skolem’s problem, Positivity for simple recurrences of every order, explicit Skolem–
Mahler–Lech bounds). Two are known theorems of Ouaknine and Worrell [4, 5], and four are
elementary. Nothing in this report proves any of the 41 statements, and nothing in it describes
the unreleased proofs.
Approach. We read a linear recurrence as a Ram companion module and develop three
Ram tools. The first is the exponential-polynomial (discrete Opitz–Ram) representation with
its Prony/Hankel annihilator. The second is the exact dominant-core/certified-tail split of
TR303 [6]. The third is the Kronecker torus of dominant phases from RCE04 [7]. Every
new statement carries a claim class.
What is new. (1) Section 6. [Proved here; core classical, cf. Dubickas and Yokoyama–Li–
Nemes.] The minimal non-degeneracy period L0 is read off the cyclotomic factors of one ratio
polynomial. [Proved here.] The exact universal periods are 1, 1, 12, 12, 120, 120, 2520 for orders
k = 0, . . . , 6, against the Lean period skolemPeriod(2) = 64! ≈ 1.3 × 1089. [Proved here.]
A period-lifting lemma shows that the Lean constant 7 acts at the class-index scale. It also
shows that the Stable/Oscillating classification transfers only under saturation, with an explicit
counterexample. [Proved here, using SML as Literature.] skolemZerosPeriodic explicit is
equivalent to an explicit bound on the last sporadic zero. [Executed check.] The certificate tool
RamClassForm. (2) Section 7. [Proved here, with Mahler, Matveev and Voutier as Literature
inputs.] A closed-form sign threshold NA(k,H) holds on every Lean class with at most three
dominant roots, with logNA ≤ 32 k! k3 log(4
√
k + 1H). This is a tower of height 2, against
the Lean towers of height 7 (signsExplicit) and 6 (skolemExplicit). The theorem gives an
explicit size, not effectivity: effectivity on this regime is classical (Mignotte–Shorey–Tijdeman,
Vereshchagin). [Literature reduction; packaging Proved here.] A Lean-level Skolem≤Positivity
1
reduction via u2 − 1. [Proved here.] The Ouaknine–Worrell order-6 obstruction lies inside
this regime, where it blocks the positivity decision but not the sign threshold. (3) Section 8.
[Proved here.] An exact one-sided sign window for the critical classes of IsCriticalClass.
[Proved here.] A convergent-ladder theorem: if |B| > 2πA, every convergent block contains a
certified negative term, and if |B| > 3πA/2, infinitely many blocks do. [Proved here.] In the
homogeneous case the cutoff is π, which is sharp among α-uniform arguments, and the one-sided
constant K+ lies in [1, 3/2]. [Proved here, adapting Ouaknine–Worrell.] Below the cutoffs, the
question is equivalent to a one-sided inhomogeneous Lagrange-type inequality. [Proved here,
with Literature inputs.] The count-6 clause of IsTameClass is effectively decidable for every
cutoff c > 3π/2, including the Lean value c = 7. [Heuristic.] A reconstruction of 7 = ⌈2π⌉.
[Executed check.] The complete list of six negative terms up to 1012 for one order-6 critical
sequence.
Advantages of the Ram methods over the standard ones. They give exact, integercheckable
certificates: a Hankel rank, a cyclotomic test, exact class forms, sign windows and
ladder rungs. They replace the astronomically large Lean constants by exact or explicit ones:
minimal periods, tower 2 thresholds, and the cutoffs 2π, 3π/2 and π. They show exactly where
Diophantine input enters. They also give concrete Lean-audit findings: the period constant is
irrelevant beyond being a multiple of L0, and the constant 7 is measured in class units.
Disadvantages. The Ram methods supply no new Diophantine input. The arithmetic is
classical: Jordan form, Graeffe, cyclotomy, Mahler, Baker–Matveev, continued fractions. The
open content is untouched: the last sporadic zero (effective SML), and Positivity below the
cutoffs (Lagrange constants of arg λ/2π). The explicit constants are far from practical (1029
against an observed ≤ 32). Exponential-polynomial numerics are ill-conditioned near clustered
roots. Relevance grades: 4 (t01, representation and certification), 2–3 (t02), 3 (t03), and 1 for
the decisive Diophantine step.
