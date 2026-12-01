---
layout: post
title: "StudentSim: Training LLM-based Student Simulators"
date: 2026-12-01
description: StudentSim
tags: [partial-read]
categories: [distillation]
giscus_comments: false
related_posts: false
paper_url: "https://arxiv.org/pdf/2609.01591"
institutions: [Microsoft, UIUC]
paper_date: 2026-09-01
---

Trained Qwen to simulate students' mistakes in Chess, English second language, and math

# Student simulation

care about two metrics for simulation:

1. _fidelity_: following the student. Training: one problem -> student answer
2. _guidance responsiveness_: responds to guidance in multi-turn conversations. Training: one problem -> student wrong answer -> tutor guidance -> correct answer.

This is sort of odd to me, it's teaching the model that it should always just do the correct thing after any teacher guidance?

# RL of a Chess tutor against this studentsim

irrelevant detail corner:
Two stages due to the sparse data:

1. train on all the students to get the general mistakes
2. fine-tune on individual students
