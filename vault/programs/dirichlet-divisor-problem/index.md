---
id: "prog:dirichlet-divisor-problem"
type: program
slug: "dirichlet-divisor-problem"
title: "Dirichlet Divisor Problem"
category: "Number theory & arithmetic geometry"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/dirichlet-divisor-problem/"
repo: "https://github.com/AIignment/dirichlet-divisor-problem"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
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
- [[programs/dirichlet-divisor-problem/frt_cb88972a0a5a|Push the frontier: Dirichlet Divisor Problem]] `verified` · w60
- [[programs/dirichlet-divisor-problem/task_2b43fec2443f0020|Compute the exact full-period second moment of the frozen divisor sawtooth sum]] `verified` · w10

<!-- agihome:end -->

## Notes
