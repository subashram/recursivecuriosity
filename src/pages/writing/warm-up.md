---
layout: ../../layouts/Note.astro
title: The warm-up that overwrote the cache
description: What happens between restoring a prompt and serving the first request?
topic: Reliability
date: "2026-12-20"
---

An inference server can read a saved prompt from disk successfully and still lose part of it before the first user request arrives.

In Frankenstein Engine, Muse restored the attention cache into slot zero during startup. The daemon then used that same slot to warm up the hardware with a dummy prompt. By the time it announced it was ready, some of the restored state had already been overwritten.

## A small change in order

[The fix](https://github.com/danveloper/frankenstein-engine/pull/8) was to let the GPU and Neural Engine finish warming up before restoring the saved prefix. Only then could the server announce it was ready.

The useful check was to save a prompt, continue it, restart the daemon and try the same continuation from disk. A test that stopped as soon as the cache loaded would have missed the bug entirely.
