---
layout: blog_post
lang: en
title: "The Possibilities and Impossibilities of AI"
permalink: /blog/possibilities-and-impossibilities-of-ai/en.html
publish_date: 2026-03-16
excerpt: "On what AI is changing in software engineering, and what is staying the same."
---

There is no one who isn't talking about AI. People in software development in particular all seem to have taken quite a shock. My social media feed is full of posts about how people are using AI, about what you have to do because you'll fall behind if you don't use AI, about how their jobs seem to be disappearing, or about how all of that is just fear marketing.

The developer community seems to have changed a lot since late 2025. With Claude Code getting better and tools like ClawdBot appearing, it seems a large part of development work itself has started to become automatable. In the middle of all this, two different friends I met recently strongly urged me to do my development 100% with AI. They said they don't write code themselves anymore. I hesitated at first, but when two different people pushed me that hard, I figured I'd give it a try. Now I don't write code myself anymore either.

Interest in AI is growing outside of development, too. Various media outlets recommended Jang Kang-myung's *The Future That Came First* (먼저 온 미래). The book club I've recently joined is also reading it. What surprises me while reading this book is how many similarities there are between Go and coding. Even when this book was published, the AI onslaught was probably a story that applied only to the world of Go. But reading it now, you could swap "professional Go player" for "software developer" and the story would not feel the least bit out of place.

This series of events got me thinking about AI in a number of ways. I'm writing this post to record and share those thoughts. AI affects a broad range of fields, from Go to literature, but for now this post mostly talks about software engineering. I lay out the situation as I currently perceive it, what discussions have already taken place in the past and what new things we need to think about, and where I think things are headed.

I organized my thoughts by asking myself questions, and for some reason that format felt comfortable this time. I think it's because I, too, find the current situation confusing.

A quick word on terminology first: in this post I use coding, programming, and software engineering interchangeably to mean the same thing. I know some people distinguish between these terms, but here I mix them for convenience.

## The Present: The State of AI as I See It

I think I've done a fair amount of coding with AI. I've been using autocomplete all along, and I've always had AI review my code. I've also occasionally had AI agents write code. It's only been a short while since I started handing all of my coding to AI and stopped writing code myself. You could say it hasn't been long since I seriously started using AI as a coding agent. Even now, I don't run multiple coding agents. I use just one, and I check all the code the AI writes. Please keep in mind that these are the thoughts of someone who uses AI to this extent.

### Is AI good at coding?

You might think coding or programming skill can be evaluated in absolute terms, but in fact it's a field where only highly subjective evaluation is possible. To talk about skill, you need a standard for good code, and that is far too vague. Running correctly is the baseline, but everything beyond that is bound to be subjective. Each team may have different standards, and they can vary depending on what the goal is. Some put readability first, others put conciseness first. Some prefer long variable names, others prefer short ones.

So I don't think there's much point in debating whether AI is good or bad at coding. Looking at code written by AI, there are times when I can't understand why on earth it did things that way. There are definitely cases where it writes code in a way that's bad by my standards. What I can say for sure is that AI has started writing code that works without problems. Just a year ago, it wasn't at this level. And since this alone is enough in many cases, isn't that why so many people find it useful?

Speaking from my own experience, what AI is good at are things where the limits of human cognitive ability (not thinking ability) have a big impact. For example, it is definitely good at things like going through a huge volume of logs to find a problem (humans can easily miss things even when they're looking right at them), or meticulously finding every nook and cranny of the code that needs to be changed. AI is also good at things that have an established way of being done. This very blog was made by AI. It used to be on WordPress, and I moved it to my personal homepage. The data conversion was all done by AI, too. With a blog, it's already obvious what features are needed and how to build it, so I was able to get it built the way I wanted with almost no back-and-forth with the AI.

What I think AI still isn't good at is designing structure. When I ask it to build a structure from scratch, it seems to do a good job, but when I ask it to come up with a plan for changing the structure of an existing codebase to add a feature, it quite often proposed a mediocre structure. Usually, rather than leaving something out, it creates an overly complex structure. It didn't seem like the structure was wrong or wouldn't work. But there's clearly a simpler way, and it doesn't take that path.

So it's hard to answer whether AI is good at coding. My answer to whether AI can be a good software engineer is: not yet. That doesn't mean AI isn't useful. I think it's extremely useful. This leads to the topic of productivity.

### Does AI increase productivity?

To this question I can say a definite yes. It can implement things with a clear purpose extremely quickly. The less thinking or reasoning I make the AI do, the faster and more satisfying the results seem to be. So I've gradually come to write more and more detailed descriptions when I explain a task.

While giving AI work, I found that the skills I picked up in the process of writing papers were useful. When you write engineering papers, you often have to explain the system you built in detail, in words. One of the things I learned in grad school is that people only understand when you explain things in more detail than you'd expect. Before that, I used to think "they'll get it if I explain this much," but by writing papers I learned how to explain abstract systems in natural language.

The process of giving AI work is exactly the same. I design the system and have to explain it well in words. That's what seems to make the AI work well and, as a result, boosts productivity.

Increasingly, the amount of work I hand to AI will exceed the amount of coding I do myself, and then expressing what's in my head in natural language will become more important than expressing it in code. I don't think this is very different from coding. It feels to me like simply the language being used is changing. Of course, when you have AI do the coding, I don't have to input the really fine details. For example, I don't type out loops or conditionals myself. But it's true that I still have to explain the fine details of the algorithm or system.

Seen this way, it's clear that what developers, or in other words software engineers, do day to day is going to change a lot. I don't think the essence of the work has changed. Because in the end, it's humans who build systems. But because of these changes, many developers seem to worry that development jobs will shrink. Let me talk about that. Actually, this is a discussion that was already taking place. Let's go back into the past for just a moment.

## The Past: A Repeat of Conversations We've Already Had

### Will we need fewer developers in the future?

To give the conclusion first, I don't think so. There are already some articles saying software engineering jobs are increasing, and I share that view. I think we'll need even more developers in the future.

The book [Ghost Work](https://ghostwork.info/) introduces the concept of `The paradox of automation’s last mile`. This concept says that no matter how much you automate, human work doesn't decrease. Put simply, it goes like this. To build early AI models, a lot of data labeling work had to be done. As AI models advanced, labeling became easier. But that didn't mean human labor decreased. Even if labeling a single piece of data became easier, you have to label that much more data. Because better models need more data. Think about today's LLMs. Are the companies building LLMs no longer interested in data? No, they [want more data](https://www.theguardian.com/technology/2025/sep/05/anthropic-settlement-ai-book-lawsuit). As long as performance increases with scale, they want more data even as models advance. [Human input](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback) also goes into the process of training AI. Human work doesn't decrease.

When I listen to the friends I mentioned above, the ones who use AI heavily, they say it's become more mentally exhausting. The level and intensity of their work has increased a lot. Because while they don't write code, the work of checking and judging the AI's output continues. Humans have to process the output the AI spews out nonstop, and the intensity of that work is considerable. Both of these friends work on very small teams. If AI reduced the work humans have to do, my friends' lives should have gotten easier. My friends' cases are evidence that developers' workload will, if anything, increase in the future rather than decrease. If the work developers have to do isn't decreasing, will the number of developers decrease? It's just that what developers do is changing.

*The Future That Came First* says something similar. After Go AI came out, professional Go players' lives didn't improve at all. The amount they have to study and the intensity of competition remain the same. All that changed is that they use AI in their studies and the way they play Go; their lives are just as hard. Because they compete against humans. I have to put in as much effort as my competitors do; the existence of AI doesn't bring about much change. Unless the social system changes, AI doesn't make people's lives better. The software industry is no different.

What reduces our working hours is not technology but social movements and politics. It has been this way since the Industrial Revolution. Machines appeared, yet we put children into the labor market, and people had to work more than 10 hours a day. What stopped this was politics, not technology.

### Is software going away?

Some people argue that developers will no longer be needed, on the logic that in the future everyone will build the software they use. There's a field that had a similar discourse: 3D printing. When 3D printers came out, technology advocates said that in the future people would stop buying things from online stores and make them themselves instead. But that didn't happen. Even though with 3D printing you could get an item to use far faster than through delivery. Of course, part of why it didn't go mainstream is clearly that buying and setting up a 3D printer is a hassle. But at the same time, I think people don't really like making things themselves all that much. If there's already a tool that can accomplish my goal, why should I bother making something again? If I want food delivered, I'll use Baemin (배달의 민족); I'm not going to build a delivery app. No matter how quickly you can whip up a to-do list app, it's much more convenient to use the iPhone's built-in Reminders app. The value of well-made software is enormous.

Similarly, I don't agree with the claim that SaaS products will disappear. If you were going to build something once and never maintain it, maybe, but everyone knows that's impossible. You might think you can just do the maintenance with AI too, but this is exactly `the paradox of automation's last mile` I mentioned above. Someone has to keep managing the internal tool using AI. If you keep doing that, you effectively end up building a new SaaS product yourself, and is it good for a company to build a product unrelated to its core business?

## The Future: Where Does It Converge?

### Is there no point in majoring in CS?

I was curious what was happening at universities with the arrival of AI. Seeing articles saying that [employment rates for computer science graduates are falling](https://www.chosun.com/national/education/2026/02/03/V75MXZH6RNCY3HEQHKH4P223SQ/), it seems natural to wonder whether this major has a future. Two questions are mixed together here.

1. Can you make a living by majoring in CS?
2. Is the CS knowledge you learn at school meaningful?

I've already talked about question 1 above. It looks like we'll need more CS graduates in the future, so I don't think there's any need to worry about making a living. I'd like to talk more about question 2 in this section.

Many students at school are probably using AI to do their assignments. You could ask whether what you learn in class is meaningful when AI does all the implementation. Nevertheless, I think school classes are important. Everything learned at the undergraduate level is essential regardless of the level of technology. Unless quantum computers come along and change the paradigm entirely, that is. I don't think a change on the scale of AI can make the content of a CS curriculum meaningless. We already had classes where we coded in assembly even when we weren't using assembly language. We didn't take those classes because we use assembly, but to learn more fundamental principles. When children learn 1+1=2 in elementary school, they learn it using examples with real objects like apples. Why not just teach them the calculator right away? Because then they wouldn't understand the principle. Then, when they move on to adding large numbers, they learn how to do addition mechanically. And only after that do they move on to using a calculator. I don't think an undergraduate CS curriculum is any different. That's why I wonder whether AI use should be banned in certain undergraduate classes. I think there's definitely a period when you should deliberately not use a calculator.

### Do you fall behind the less you use AI?

On the internet you see posts bragging about how many AI agents people run, and stories about how much someone made from vibe coding come up fairly often. All of these posts make me feel like I'll fall behind if I don't use AI. These stories usually assume that the more productive person or company succeeds and the less productive one fails, and I think that assumption itself is wrong.

First of all, simply writing a lot of code does not mean software success. Because there are so many stories from vibe coding believers on the internet, perhaps as a backlash, I've also been seeing a lot of [posts arguing the opposite](https://jojoldu.tistory.com/870) lately, so I won't bother adding my opinion from this angle since it would just be repeating the same thing.

Another perspective I have is that productivity doesn't guarantee success, because direction matters more than speed. This differs from what people in the startup world usually say. My conclusion, from seeing and hearing the stories of various startups, is that startups usually don't fail because they're slow. They fail because they set the wrong direction. As long as the direction is right, it seems you won't die even if you go slowly. Saying startups fail because they're slow is the same as saying that most of them fail when there's already a first mover. But we have seen many cases where that wasn't so. iRiver made MP3 players first but Apple ultimately won, there was MySpace but Facebook came along, and there were countless note apps but Notion came along. Even if you work with dozens of agents, you'll fail if the direction is wrong, and even if you code everything yourself, you'll succeed if the direction is right.

You could say speed matters in order to fail fast. But in the process of failing fast, productivity actually doesn't matter, so whether you use AI a lot or a little doesn't mean much. I think the moment you use dozens of agents, you're going against the philosophy of fail fast and rapid prototyping. The size of the artifact you need to build to validate a single hypothesis is usually not that big.

I've been talking too much from a company's perspective, but from a job seeker's perspective too, I think having solid CS knowledge and excellent development skills is very important, regardless of AI. Let's think about it from the employer's point of view. Between someone with lousy CS knowledge and development skills but who is good at using AI, and a truly capable developer who isn't good at using AI, whom would you want to hire? There's no reason to hire the former. I can just do it myself. If it can be done with no knowledge at all, the employer can do it just as well. In the latter case, once they learn how to use AI, they can do the job even better. So if you absolutely had to hire one of the two, hiring the latter would be more advantageous for the company.

## Closing

There may be parts of my opinions you don't agree with. If so, I hope you'll just take it as "so some people think this way." Because things are changing so fast, I might find out in just a few months that everything I've said is wrong. If anything happens to be right, it will be due to luck. The change AI brings is enormous. The way I work, the way we work, looks set to change a lot. I was confused myself and thought about a lot of things because of it, and I wrote this post hoping it might help people who are wrestling with similar concerns and thoughts. I think that if, rather than being pessimistic or optimistic, we think about what changes and what doesn't, our anxiety will lessen and we'll be better able to prepare for the future.
