---
layout: ../../layouts/Note.astro
title: One Layer Below
description: I am not sure I need to know all of this to do my job. In fact, in many cases, I probably don't.
topic: Engineering
date: "2026-12-25"
---

I have always had this problem. Whenever I work on something, I end up wanting to understand what happens one layer below it.

And once I get there, there is usually another layer.

I spent a good part of my career working with databases. You start with a query that is taking too long. You look at the execution plan, which leads you to the optimizer, which leads you to statistics, data distribution, storage, and eventually how the hardware is being used. Somewhere along the way, you forget that you started with a query.

Some of the more interesting problems I have worked on came from going down that path.

Years ago, at eBay, we were spending a considerable amount of compute collecting statistics so the database optimizer could make better decisions. Given how fast the data was growing, collecting those statistics was becoming an expensive operation in itself.

What bothered me was that we were repeatedly doing a lot of work to learn something we already knew.

For many of the date-based columns, most of the historical distribution hadn't changed. What had changed was largely the data we had added that day. Understanding how the optimizer represented and consumed those statistics allowed us to take a different approach. We could update a small portion of the histogram and do a full refresh periodically.

A relatively simple idea once you understood what was happening underneath.

More recently, I have been working on AI infrastructure. You start with the problem of making GPUs available as a service. Then you get curious about how workloads are scheduled, how inference engines manage memory, how requests are batched, and why two implementations running the same model on the same hardware can have very different performance characteristics.

Before you know it, you are reading about GPU kernels and floating-point arithmetic.

I am not sure I need to know all of this to do my job. In fact, in many cases, I probably don't.

There is also a downside to this habit. I am constantly left with the feeling that I don't know enough. The more I learn about something, the more I realize how much of it I still don't understand.

Over the years, I have made peace with that.

With AI making it considerably easier to write code, experiment with ideas, and explore unfamiliar areas, I find myself going down these paths more often. Something that would have taken a few weekends to explore a couple of years ago can sometimes be tried out in an evening.

Whether I come out of it with a better understanding or just more questions is a different matter.

I have been meaning to write about some of these explorations for a while. Mostly as a way to organize my own thoughts, document what I learn, and occasionally revisit assumptions I made along the way.

That is how I ended up with the name **Recursive Curiosity**.

Still looking for the base case.
