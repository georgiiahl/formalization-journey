# Roadmap

30 weeks, about 12 hours a week (2 hours a day, 6 days a week, Sundays off).
Each week ends with notes in [`log/`](log/), solutions in [`exercises/`](exercises/) and, from phase 2 on, Lean code in [`lean/`](lean/).

## Phase 0 — School algebra (weeks 1–6)

Close the gaps from high-school maths and get a first taste of Lean.

- [ ] **Week 1.** Khan Academy Algebra 1 course challenge (find the gaps), linear equations · Natural Number Game: Tutorial World
- [ ] **Week 2.** Inequalities, linear functions and graphs, systems of equations · NNG: Addition World
- [ ] **Week 3.** Exponents and radicals, polynomials and factoring · NNG: Multiplication World
- [ ] **Week 4.** Quadratics · Algebra 2 course challenge · NNG: Power World
- [ ] **Week 5.** Rational expressions, exponentials and logarithms · NNG: Implication World
- [ ] **Week 6.** Precalculus: composition and inverse functions, sequences and series

> **Checkpoint:** 80%+ on the Algebra 1 course challenge.

## Phase 1 — Logic and proofs (weeks 7–10)

Learn what a proof is. Main text: *Book of Proof* (Richard Hammack).

- [ ] **Week 7.** Sets; propositional logic · NNG: Algorithm World
- [ ] **Week 8.** Quantifiers and negation; counting · NNG: Advanced Addition World
- [ ] **Week 9.** Direct proof; contrapositive proof · NNG: ≤ World
- [ ] **Week 10.** Proof by contradiction; mathematical induction · NNG: finished

> **Checkpoint:** prove 1 + 2 + … + n = n(n+1)/2 and 2ⁿ > n by induction on paper.

## Phase 2 — Lean as a programming language + algorithms (weeks 11–16)

Main texts: *Functional Programming in Lean*, *Grokking Algorithms*.

- [ ] **Week 11.** Lean 4 set up locally; functions and structures · binary search, Big-O
- [ ] **Week 12.** Inductive types, pattern matching, polymorphism · relations · lists, selection sort
- [ ] **Week 13.** Programs with IO, building with Lake · functions (maths) · recursion, quicksort · insertion sort in Lean
- [ ] **Week 14.** Type classes · hash tables · a small CLI tool in Lean
- [ ] **Week 15.** Monads · graphs, BFS, Dijkstra · BFS in Lean
- [ ] **Week 16.** Review · first LeetCode Easy problems · joined Lean Zulip

> **Checkpoint:** a working insertion sort in Lean; can explain why binary search is O(log n).

## Phase 3 — Mathematics in Lean (weeks 17–22)

Main text: *Mathematics in Lean*.

- [ ] **Week 17.** Basics: calculating, `rw`, `ring`, `apply`, `linarith`
- [ ] **Week 18.** Algebraic structures, order, divisibility · greedy algorithms
- [ ] **Week 19.** Logic in Lean: implication, ∀, ∃, negation · limits (Khan Academy)
- [ ] **Week 20.** ∧, ∨, ↔; sequences and convergence · dynamic programming
- [ ] **Week 21.** Sets and functions in Lean
- [ ] **Week 22.** Elementary number theory: irrational roots, infinitely many primes

> **Checkpoint:** prove in Lean, without hints, that the sum of the first n odd numbers is n².

## Phase 4 — Verifying an algorithm (weeks 23–26)

First real project: a formally verified insertion sort.

- [ ] **Week 23.** *Theorem Proving in Lean 4*: inductive types, induction and recursion · a binary tree type with a proved property
- [ ] **Week 24.** Specification: `Sorted`, `List.Perm`, theorem statements; lemma about inserting into a sorted list
- [ ] **Week 25.** Proof: the result of `insertionSort` is sorted
- [ ] **Week 26.** Proof: the result is a permutation of the input · README · shared on Lean Zulip

> **Checkpoint:** the project builds with no `sorry`.

## Phase 5 — Towards AI (weeks 27–30)

- [ ] **Week 27.** Linear algebra (3Blue1Brown, *Essence of linear algebra*) · *Mathematics in Lean*: structures
- [ ] **Week 28.** Autoformalization: miniF2F, LeanDojo; experiments formalizing textbook exercises with an LLM
- [ ] **Week 29.** Mathlib: contributing guide, reading Mathlib proofs, helping newcomers on Zulip
- [ ] **Week 30.** Summary, thesis topic ideas (AI + verification), plan for the next 6 months

> **Checkpoint:** 2–3 thesis topic ideas and a plan for the next half year.
