---
layout: post
title: "When Chain of Thought is Necessary, Language Models Struggle to Evade Monitors"
date: 2026-12-03
description: Struggle to evade CoT monitors
tags: [partial-read]
categories: [distillation]
giscus_comments: false
related_posts: false
paper_url: "https://arxiv.org/pdf/2507.05246"
institutions: [Google DeepMind]
paper_date: 2026-07-07
---

basically found that for harder problems where reasoning is necessary to get to the answer, the CoT remains monitorable unless you specifically train in a specific obfuscation strategy by hand, or use a weaker monitor curriculum

sort of relates to my paper in the sense that I also thought about trying something where you can get a small variation which makes it so that the model can or cannot do the task via reasoning, but I couldn't come up with one.
