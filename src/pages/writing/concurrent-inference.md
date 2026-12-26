---
layout: ../../layouts/Note.astro
title: When two inference requests change each other’s answers
description: Following a change in model output down to a Metal kernel.
topic: Inference
date: "2026-12-22"
---

Run a prompt on its own, then run it alongside another request. With greedy decoding, I expected the first request to produce the same tokens both times. While working on Frankenstein Engine, I found a case where that expectation broke.

## What changed?

The model routes tokens to a subset of experts. If two requests happen to use the same expert, the engine can process those tokens together. That saves work. It also changed which arithmetic the engine used.

For one token, the Metal kernel computed block dot products in FP32. For several tokens sharing an expert, it accumulated in FP16. So the second request could change the precision used for the first one.

A small rounding difference can matter when two candidate tokens have nearly identical scores. Once the chosen token changes, the next step starts from a different sequence.

## What I’d test again

In [my proposed change](https://github.com/danveloper/frankenstein-engine/pull/11), I kept the grouping by expert and used the same FP32 block calculation for each token.

The test I want in an inference engine now is simple. Keep one request fixed and vary its neighbors. Compare the generated token IDs and find the first place they diverge. That gives you a much smaller problem to investigate than two paragraphs of different text.
