---
layout: blog_post
lang: en
title: "Lunit Medical Foundation Model Hackathon: A Retrospective and Some Self-Reflection"
permalink: /blog/lunit-conquer-health-hackathon/en.html
publish_date: 2026-08-23
excerpt: "I took part in Lunit's hackathon on foundation models specialized for medical science. It left me with a lot of regrets. I learned that a harness is not a tool for making a model do what it can't do, but a tool for keeping it from going down the wrong path, and that you can't improve a harness by looking at macro-level metrics alone."
---

From August 21 to 22, 2026, I took part in the "Medical Science Foundation Model Hackathon" held at Lunit's office. I'm writing this post to look back on it and to organize what I learned along the way.

First, a quick word about the hackathon itself. [Lunit](https://www.lunit.io/ko/) is a company that builds medical AI under the mission of "conquering cancer through AI." Until now it has mostly built image- and video-based systems, but it has recently started building LLMs and related services. Lunit created an LLM called L2, a language model specialized in medical knowledge. The goal of the hackathon was to use this model to build a medical chat system. Evaluation was done in two ways: a score on a benchmark called [HealthBench](https://openai.com/index/healthbench/), and a subjective assessment of the quality of the medical chat. A prize was awarded to first place in each of the two categories.

Rather than talking about what happened at the hackathon or the event itself, this post is about how I approached the problem and why that approach turned out to be a mistake. If you're interested in building harnesses around small LLMs, it might be of some help.

There's one thing I want to stress up front: this post is **about me**, not about my team. The mistakes were my mistakes, not the team's. I signed up without a team and formed one on site, and my team actually did really well. We came in second in the benchmark evaluation, apparently by a hair behind first place. The chat quality evaluation didn't produce a ranking, but I heard our team's results were good. By the nature of hackathons like this, everyone on the team tries different things, and whenever someone makes progress they share it and the team applies it. In that process, I wasn't much help to the team. The credit for our good result belongs largely to my teammates.

After the hackathon was over, I looked back and realized I had been heading in completely the wrong direction the entire time. I could have figured that out in the middle of the hackathon, so why didn't it occur to me then... I was so frustrated with myself that I even went over to the first-place team and asked how they approached and solved the problem. After that, it became much clearer what I had gotten wrong.

## What I did

Lunit's LLM is called L2. When I hooked L2 up to support just the most basic chat and submitted it, I got a score in the high 40s, which put me at the top of the leaderboard at that point. So I thought there were a lot more points to be had. If I could get nearly 50 points by submitting without doing anything special, surely I could reach 70. But that was where the trouble began.

I'll get to what the problem was later. In any case, with this idea in mind, I set out to build a "system." In other words, I believed the results would differ depending on how the pipeline was structured. So at first I set up "doctor-patient" agents: when a query came in, the patient agent would refine the question, the doctor would answer, and the patient would review the answer and, if it wasn't satisfactory, query the doctor again. This approach was rejected right away because it was far too slow. I had overlooked the fact that LLMs are slow and that the benchmark had a lot of questions. The slowness of the LLM was a real pain throughout the hackathon. A single test run took tens of minutes, which made it hard to try many different things. But this isn't something that only happens at hackathons. It's a problem that easily comes up when you actually build LLM-based systems.

From then on, I kept trying to change the pipeline. I tried generating about three personas from the query, having each persona make a diagnosis, and then merging the answers. I tried extracting lots of keywords from the query, using them to search for related material, and then generating an answer. I even had it write a chart based on the query, the way a doctor would. But none of it worked. Throughout the hackathon I only approached things at this macro level, and never tried refining the prompts in detail.

## My mistakes

My first mistake was being fixated on building a pipeline structure. What most of the methods I tried had in common was that they were built on the hypothesis that performance would improve if I created certain agents in the pipeline and changed the kinds of inputs and outputs each agent had. I think this comes from my own habits. I tend to approach problems top-down. So I started with designing the structure, and I spent too long thinking about it. Underlying that was the belief that a big difference in score would come from a difference in structure. That may be true for ordinary software, but it wasn't true for LLM harnesses.

My second mistake was not properly figuring out what L2 couldn't do. More precisely, I did try to identify L2's problems, but instead of looking at things in detail, I tried to solve them by looking only at rough statistics. For example, when you run the benchmark, you can see statistics on what kinds of answers the current model is bad at. I tried to improve things by applying those macro-level metrics and the solutions AI recommended based on them, and it was useless. **This is exactly the kind of case that shows why you can't just build things with AI at the "click" of a button.**

When I heard how good solutions were found at the hackathon, the approach was to look closely at individual examples, understand the cases, and write prompts that precisely target how the model should behave in those cases, like using tweezers. That alone raised accuracy a lot. In the end, neither our team's final result nor the first-place team's had a complicated pipeline. They were very simple, and how the prompts were written was what largely determined performance. And it seems those prompts were hard to come up with just by looking at macro-level results. Our team created a "playbook" to guide the LLM's behavior, and the first-place team identified the mistakes the LLM made frequently and added lots of prompt instructions telling it what not to do.

To be honest, I had been wary of building a harness based on a handful of cases. I thought it meant implementing things based on overly specific examples relative to the huge amount of data. I also thought doing so wouldn't make a big difference in score. So I didn't think much in that direction. But looking back now, setting direction based only on macro-level things wasn't effective either. In fact, if you show an LLM a few cases and ask it to build the harness, the LLM will generalize reasonably on its own, so the problem I was worried about would probably take care of itself.

## Conclusion

Here's what I learned from this hackathon:

- It's hard to make big improvements by designing macro-level structure. Within a single task, how you connect agents doesn't seem to matter that much.
- It's important to look at and analyze detailed examples of what the LLM can't do.
- When designing a harness, aiming to keep the LLM from doing what it shouldn't do seems more effective than trying to make it do what it can't.

## Miscellaneous

I joined the hackathon because I wanted to learn a lot. I've been feeling that much of the knowledge I had has become useless in the age of LLMs, and that I need to learn a lot from many different places. So these days I try to attend most LLM-related events. This hackathon was a really great opportunity, and I want to thank my teammates, everyone else who participated, and the people who organized it.

I originally had no intention of pulling an all-nighter. I wanted to work for a reasonable while and then head home, but once I saw scores appearing on the leaderboard, my competitive streak kicked in, and I was also disappointed in my own performance, so somehow I ended up staying up all night. It reminded me of the old days of pulling all-nighters to write papers and finish assignments.

![The hackathon opening slide: "Conquer Health: Welcome to the Medical Science Foundation Model Hackathon!"](img_3422.jpeg)

![My seat during the hackathon. A HealthBench evaluation is running on my laptop.](img_3425.jpeg)

![The Lunit logo sculpture in the lobby of the Lunit office](img_3426.jpeg)
