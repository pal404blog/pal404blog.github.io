---
layout: post
title: "Rust’s Compiler Won’t Save You: Google's Anneal Proves It"
description: Google just dropped Anneal to verify Rust in Lean 4, exposing the uncomfortable truth that the borrow checker was only step zero.
date: 2026-12-09 09:00:00 +0000
image: https://loremflickr.com/1600/900/rust?lock=73834
tags: [tech, rust]
---

For the last ten years, the Rust community has operated on a shared, almost religious dogma: *If it compiles, it works.* 

We’ve all suffered through the smug Reddit threads and the aggressive Twitter evangelism. The narrative went that once you bowed before the tyrannical altar of the borrow checker, your software was purified. No segfaults, no race conditions, no human frailty. You were safe. 

Well, look who just walked into the room with a cold bucket of water: Google.

Quietly tucked away in a fresh repository sits **Anneal**, an open-source project from Google aimed at formal verification of Rust programs using Lean 4. If you haven’t tracked the esoteric world of interactive theorem provers lately, Lean 4 is the modern sweetheart of pure mathematicians and computer scientists who enjoy writing mathematical proofs as code. Anneal connects the two, attempting to translate Rust semantics into something Lean can rigorously inspect, verify, and prove mathematically sound.

And in doing so, Google just said out loud what the Rust cult has been terrified to admit: memory safety is not correctness.

### The Memory Safety Trap

Don't get me wrong. Rust won the systems programming debate for a reason. C and C++ gave developers enough rope to hang their entire infrastructure, and Rust snatched the rope away. We needed that. 

But Rust developers conflated "I didn't corrupt the heap" with "my program does what I think it does." 

Your financial transaction routing engine can compile cleanly in Rust and still accidentally liquidate a customer’s portfolio because of an inverted condition. Your distributed consensus algorithm can avoid data races while blissfully deadlocking its own nodes into oblivion. The borrow checker is a world-class memory babysitter, but it doesn't give a damn about your business logic. 

Enter formal verification. Projects like Anneal aren't satisfied with knowing that your pointer won't dangle; they want to mathematically prove that function `f(x)` satisfies invariant `P` for all possible inputs across eternity. 

To do that, Google had to bolt Lean 4 onto Rust. Think about that for a second. Rust’s compiler wasn't enough. Miri wasn't enough. Kani wasn't enough. They had to haul in a full-blown interactive theorem prover.

### The Lean 4 Reality Check

Now, let's talk about the practical reality of Lean 4, because tech Twitter loves to romanticize formal methods until they actually have to touch them.

Writing proofs in Lean 4 is like negotiating with an infinitely pedantic deity who refuses to acknowledge that $1 + 1 = 2$ unless you define the Peano axioms from first principles and construct three lemmas proving addition is commutative. It's grueling. It's slow. It requires an entirely different species of engineer than the ones who churn out microservices or write device drivers.

Google can afford to build Anneal because they have thousands of PhDs who write formal methods papers for fun while waiting for their stock grants to vest. They have hyper-critical code paths—think cryptographic primitives, hypervisors, and kernel-level enclaves—where a single functional flaw costs tens of millions of dollars. For them, spending three months proving a fifty-line Rust function won't violate a state invariant is a bargain.

For the rest of the industry? Good luck. 

Most software teams can barely write comprehensive integration tests, let alone maintain formal mathematical proofs alongside their Rust code. The minute your product manager decides an API payload needs an extra field on Friday afternoon, your Lean 4 proofs will shatter into a thousand uncompilable shards. 

### Why Anneal Still Matters

Despite the sheer impracticality for the average dev, Anneal is a fascinating milestone. 

It marks the end of Rust's innocence. It punctures the myth that a modern type system and an aggressive lifetime tracker are the end of the road for software reliability. By bridging Rust with Lean 4, Anneal creates a pipeline where the hardest parts of critical infrastructure can actually be proven, not just fuzz-tested into exhaustion.

It forces us to grow up and admit that Rust is just another systems language with a very strict linter. It's better than C, sure, but it doesn't absolve you from understanding what your code actually computes.

We spent a decade treating the borrow checker like magic. Anneal is the reminder that math doesn't care about your compiler's cheerleading.

### Hot Take

Rust promised to make robust systems programming accessible to ordinary mortals; tools like Anneal prove that true software correctness will always belong to the high priests of mathematics. If your team starts bragging that they’re going to formally verify your Rust microservices in Lean 4, update your resume—you're about to spend the next two quarters debugging someone’s PhD thesis instead of shipping product.
