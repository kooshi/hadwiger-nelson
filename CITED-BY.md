# Work elsewhere that references this project

*Every outside work that cites, builds on, copies or mentions this repository has an entry here, written the day it is
found. This file states current state only; its history is in git. Keryx is its only writer. A work with a key in
`BIBLIOGRAPHY.md` keeps its metadata and our read status there; this file holds what the work takes from us. A message
this project sent elsewhere is not an entry.*

*Each entry records where the work is (a URL pinned to a commit or an issue number), its author as they sign publicly,
its date, which of our results it references (by ledger row and Lean name), how it uses them (cites, builds on, copies
code, with whether our licence notice travelled, or only mentions), and what we have checked of it.*

## Entries

### 1. A counterexample to Davidson's Conjecture 4.3, through row 79's criterion

- **Where.** https://github.com/the-arma-of-owl/davidson-conjecture-4-3-counterexample, read at commit `1b090b21055e`
  (its version 1.3). Its author told us in this repository's issue #1
  (https://github.com/kooshi/hadwiger-nelson/issues/1, opened 2026-11-26). Bibliography key `[Cam2026]`.
- **Author.** Efe Çam (GitHub `the-arma-of-owl`). Its README says he directed the work, Claude agents did the search,
  the certificate and the Lean code, and GPT-6.2 Astra checked the certificate and the Lean proof.
- **Date.** 2026-11-26.
- **What of ours.** Row 79: a Cayley graph of an abelian group is three-colourable exactly when a character puts every
  step in `[1/3, 2/3]`. It uses the direction from a three-colouring to such a character, naming our Lean theorem
  `ThreeColourCharacter.bandSet_three_nonempty_of_proper`. Its reference list also names row 119 and the Lean files
  `Proofs/HadwigerNelson/CayleyThree/` and `ThreeColour.lean`.
- **How.** It cites us and builds on our statement. No code of ours is used: it formalizes that direction again in its
  own Lean package (`lean/DavidsonLean/Criterion.lean`, a grid-and-height-function proof on Mathlib `v4.37.0-rc1`), with
  no dependency on ours. Credit is given in its README, in its paper (reference [K]) and in its `CITATION.cff`. Its
  paper, § 3: "This is the criterion of [K, row 79] ("three colours are linear"). Its forward direction is proved there in
  the Lean kernel (`ThreeColourCharacter.bandSet_three_nonempty_of_proper`), and the converse also holds [K]." Its README
  says the agent found the criterion independently and learned afterwards that it was recorded here.
- **What it proves with it.** For every root `α` of
  `f(x) = 2x^12 + 2x^11 + x^10 − x^9 − 2x^8 − x^7 − x^6 − x^5 − 2x^4 − x^3 + x^2 + 2x + 2`, the Cayley graph of `ℤ[α]` on
  the steps `±α^n` needs four colours, so `[Davidson2026]`'s Conjecture 4.3 (three colours suffice whenever `α` is an
  algebraic non-integer on the unit circle) is false. Its README grades the parts: the criterion's direction, the
  non-integrality of the roots and the certificate checker's soundness are kernel-checked; the acceptance of its
  75,530-node certificate uses `native_decide`.
- **What we checked** (2026-11-29). Read: the issue, the README, `CITATION.cff`, the paper's § 3 paragraph citing us and
  its reference list, and the head of `Criterion.lean`. Not read: the rest of the paper, `VERIFICATION.md`. Not built,
  and its certificate not checked.
- **Two notes.**
  - It reports our status as of the forward direction only; both directions of row 79 have been in our kernel since
    2026-10-16 (`CayleyThree.colorable_three_iff_bandSet_nonempty`, FS131-ICT3). Its refutation does not depend on the
    converse.
  - On 2026-10-13 our asking lane registered the hunch that row 79 makes Conjecture 4.3 a statement about such characters
    alone (`plans/POROS-2026-10-13-number-field-findings.md` § Hunch ledger, `row-79-is-the-converse-davidson-lacks`).
    This work applies the criterion's necessary direction to the subgraph on the steps `α^0, …, α^79` and refutes the
    conjecture.

### 2. A prior-art note that cites a line of our bibliography

- **Where.** https://github.com/senamakel/conjectures-lean/blob/7f684323528bd29546c432b9a74b96db89f8ddd2/docs/atlas/sweeps/2026-11-26/disproof-1337-neighbours.md,
  line 185.
- **Author.** GitHub `senamakel` (the repository: "Lean 4 proofs of math conjectures, one folder per project",
  GPL-3.0).
- **Date.** 2026-11-26.
- **What of ours.** `BIBLIOGRAPHY.md` § C's row for arXiv:1401.7183, a title we saw in a search listing and never read.
- **How.** It only mentions us: "GitHub code search for `1401.7183` found only a bibliography line in
  kooshi/hadwiger-nelson." Our line records a search listing, so it carries no evidence about that paper.
- **What we checked** (2026-11-29). Read: that note's entry around line 185.

## Searched, and nothing references us

- **2026-11-29, lefttosolve.com's proofs of the five statements we also hold**, merged into `lefttosolve2/open-math-agents`
  between 2026-11-27 and 2026-11-28 and read at its commit `823dc793`: the seven proof files of Erdős 508
  (`HadwigerNelsonAtLeastFive`), Erdős 1070 part ii (two steps), its Matolcsi–Ruzsa–Varga–Zsámboki variant (two steps)
  and graphs variant, and Erdős 232's hexagonal lower bound. None names this repository or uses a name from our library,
  and neither do the six pull-request texts read (#2600, #3431, #5657, #8732, #10744, #13013; the seventh, by `linche89`,
  was not found by number). They rest on other people's published data: Parts's 481-point graph for 508, Dúcz and Varga's
  29-vertex certificate for 1070.
- **2026-11-29, GitHub's code, issue and pull-request search for `kooshi/hadwiger-nelson`**: the two entries above, and
  nothing else from outside this project.
