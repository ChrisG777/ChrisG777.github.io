---
layout: post
title: "How to Train Your Advisor: Steering Black-Box LLMs with ADVISOR MODELS"
date: 2026-11-28
description: Advisor Models
tags: []
categories: [distillation]
giscus_comments: false
related_posts: false
paper_url: "https://arxiv.org/pdf/2510.02453"
institutions: [UC Berkeley]
paper_date: 2026-05-15
---

![](/assets/img/distillations/how-to-train-your-advisor-steering-black-box-llms-with-advisor-models/img-1795933409213.png)

same loop as my research: freeze a student LLM, and train an advisor model to feed prompts into the student model on how to approach the task.

Only their goal is very different from mine: they want to improve performance of the student on the task. I'm interested in the resulting advisor model, and the task is a way of getting at the advisor model.

They raise the good point that you can use closed-source models (e.g. gpt) as the student

![](/assets/img/distillations/how-to-train-your-advisor-steering-black-box-llms-with-advisor-models/img-1795938506327.png)

- they also give multiple pieces of "advice" to the reader model, one message after each turn in a multi-turn agentic setting

# Experiments

all their settings have really low sample size (like $100$ tasks), and as a result they have to do like 40 epochs for RL. Seems flawed. They also seem to not have a val set, only a test set.

idea is just things where the base reader model shouldn't know clearly the process for doing it.

RuleArena Taxes: given an individual's tax profile, calculate how much refund they should get

SWE Agent Efficiency: spend fewer turns solving swe tasks

MTOB: translating Kalamang into English

# Results

![](/assets/img/distillations/how-to-train-your-advisor-steering-black-box-llms-with-advisor-models/img-1795996102264.png)

- definitely seems to help out the reader

![](/assets/img/distillations/how-to-train-your-advisor-steering-black-box-llms-with-advisor-models/img-1795996110491.png)

- transfers to different frontier readers
