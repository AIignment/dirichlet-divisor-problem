---
id: "pm-153-formalize"
type: step
program: "dirichlet-divisor-problem"
title: "Formalize Dirichlet Divisor Problem in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/dirichlet-divisor-problem/#step-pm-153-formalize"
tags:
  - agihome/step
  - agihome/program/dirichlet-divisor-problem
  - agihome/status/verified
---

# Formalize Dirichlet Divisor Problem in Lean 4

Program: [[programs/dirichlet-divisor-problem/index|Dirichlet Divisor Problem]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Dirichlet Divisor Problem: Let d(n) count the positive divisors of n and Delta(x)=sum_{n<=x} d(n)-x log x-(2 gamma-1)x for real x>=2. Determine the optimal exponent alpha_2=inf{a: for every epsilon>0, Delta(x)=O_epsilon(x^(a+epsilon)) as x tends to infinity}.

## Dependencies

### Unlocks

- [[programs/dirichlet-divisor-problem/pm-153-frontier|Map barriers, subcases & attack frontier for Dirichlet Divisor Problem]]
- [[programs/dirichlet-divisor-problem/frt_cb88972a0a5a|Push the frontier: Dirichlet Divisor Problem]]

<!-- agihome:end -->

## Notes
