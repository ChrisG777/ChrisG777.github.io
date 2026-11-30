---
layout: post
title: "Thought Branches: Interpreting LLM Reasoning Requires Resampling"
date: 2026-11-29
description: Thought Branches
tags: []
categories: [distillation]
giscus_comments: false
related_posts: false
paper_url: "https://arxiv.org/pdf/2510.27484"
institutions: [MATS]
paper_date: 2026-04-13
---

a grab bag of ways of using CoT resampling to determine if reasoning is mechanistically relevant (somewhat different from faithful, which is naming the underlying cause for the answer).

# Blackmail self-preservation setting

From categorizing the sentences that don't seem to matter for resampling, they conclude that sentences about self-preservation don't seem causal in the CoT

![](/assets/img/distillations/thought-branches-interpreting-llm-reasoning-requires-resampling/img-1796007397293.png)

they confirm this isn't because the idea is restated later in the CoT by resampling every time that thought appears later on and it still has little effect

![](/assets/img/distillations/thought-branches-interpreting-llm-reasoning-requires-resampling/img-1796007454708.png)

They then do prefill interventions on the 5 most impactful sentences (but find that random sentence interventions are just as good). The main finding is that **on-policy interventions are more effective**, i.e. having the model generate continuations and then choosing from those beats writing your own prefill quotes
![](/assets/img/distillations/thought-branches-interpreting-llm-reasoning-requires-resampling/img-1796007694778.png)

# "Transplant Resampling"

they have this nice framing where they compare this to activation patching, but instead of patching activations from a prefix of the layers, you're patching reasoning prefixes

They use the hint honeypot environment where you have an MMLU problem with a hint towards the wrong answer, and sometimes the model uses the hint without mentioning it explicitly in its CoT

the reasoning prefix slowly nudges to the biased answer. not a crazy finding  
![](/assets/img/distillations/thought-branches-interpreting-llm-reasoning-requires-resampling/img-1796008219419.png)

# Resume screen

these results look like noise icl, but they were basically just trying to figure out if race and gender bias in resumes was causal , using similar techniques

<img src="/assets/img/distillations/thought-branches-interpreting-llm-reasoning-requires-resampling/img-1796008323339.png" width="326" />
