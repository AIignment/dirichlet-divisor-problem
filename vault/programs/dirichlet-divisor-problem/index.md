---
id: "prog:dirichlet-divisor-problem"
type: program
slug: "dirichlet-divisor-problem"
title: "Dirichlet Divisor Problem"
category: "Number theory & arithmetic geometry"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/dirichlet-divisor-problem/"
repo: "https://github.com/AIignment/agiathome"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:ded17df0f7e16dc1e55a493ea1d18bcf78e8093fc1fdc76dcec56d005ecde480"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Dirichlet Divisor Problem

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/dirichlet-divisor-problem/)

Let d(n) count the positive divisors of n and Delta(x)=sum_{n<=x} d(n)-x log x-(2 gamma-1)x for real x>=2. Determine the optimal exponent alpha_2=inf{a: for every epsilon>0, Delta(x)=O_epsilon(x^(a+epsilon)) as x tends to infinity}.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/dirichlet-divisor-problem/pm-153-formalize|Formalize Dirichlet Divisor Problem in Lean 4]] `verified` · w20
- [[programs/dirichlet-divisor-problem/pm-153-frontier|Map barriers, subcases & attack frontier for Dirichlet Divisor Problem]] `verified` · w30

<!-- agihome:end -->

## Notes
