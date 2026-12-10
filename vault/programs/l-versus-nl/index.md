---
id: "prog:l-versus-nl"
type: program
slug: "l-versus-nl"
title: "L versus NL"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/l-versus-nl/"
repo: "https://github.com/AIignment/l-versus-nl"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# L versus NL

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/l-versus-nl/)

Determine whether every language decidable by a nondeterministic Turing machine using O(log n) work space is decidable by a deterministic Turing machine using O(log n) work space; equivalently, decide whether directed s-t reachability belongs to L.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/l-versus-nl/pm-090-formalize|Formalize L versus NL in Lean 4]] `verified` · w20
- [[programs/l-versus-nl/pm-090-frontier|Map barriers, subcases & attack frontier for L versus NL]] `verified` · w30
- [[programs/l-versus-nl/frt_09777fe37852|Push the frontier: L versus NL]] `verified` · w60
- [[programs/l-versus-nl/task_d0db0a820e224cf9|Prove a space lower bound for compositional reachability summaries]] `verified` · w10
- [[programs/l-versus-nl/frt_32594594b38b|Push the frontier: L versus NL]] `verified` · w60
- [[programs/l-versus-nl/task_ca487be3b9dee147|Replace the global branching bound by a bound along a witness]] `verified` · w10
- [[programs/l-versus-nl/frt_2ce8bb83a649|Push the frontier: L versus NL]] `verified` · w60
- [[programs/l-versus-nl/task_06f7b518518bfe4c|Recognize and solve symmetric forced-chain kernels in logspace]] `verified` · w10
- [[programs/l-versus-nl/task_817541db706ffffc|Handle a bounded number of asymmetric arcs after contraction]] `verified` · w10

<!-- agihome:end -->

## Notes
