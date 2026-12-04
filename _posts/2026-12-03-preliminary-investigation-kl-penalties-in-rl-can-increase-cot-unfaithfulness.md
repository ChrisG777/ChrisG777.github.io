---
layout: post
title: "Preliminary investigation: KL penalties in RL can increase CoT unfaithfulness"
date: 2026-12-03
description: followup to the UKAISI reproduction about KL
tags: []
categories: [distillation]
giscus_comments: false
related_posts: false
paper_url: "https://www.lesswrong.com/posts/SdoLsFvZ3AyyWr3ab/preliminary-investigation-kl-penalties-in-rl-can-increase#Feasibility_of_Opaque_Hacking_Reasoning"
institutions: [UKAISI]
paper_date: 2026-06-30
---

![](/assets/img/distillations/preliminary-investigation-kl-penalties-in-rl-can-increase-cot-unfaithfulness/img-1796346427890.png)

wait so their mechanism for KL causing the CoT obfuscation is not the same as mine, since theirs starts well before the training reward gets saturated presumably

# Potential mitigations

- KL on output only: still results in half unfaithful
- faithfulness on CoT: yikes lol

# Explanations

they do point out that KL could be lower for unfaithful CoT, and that it's surprising that even KL counts as supervising the CoT
