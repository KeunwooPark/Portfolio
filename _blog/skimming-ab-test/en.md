---
layout: blog_post
lang: en
title: "Understanding A/B Testing Quickly"
permalink: /blog/skimming-ab-test/en.html
publish_date: 2025-03-13
excerpt: "A summary of the core concepts and design of A/B testing, based on a paper and a book, along with a look at how it differs from HCI research methodology."
---
You've probably heard in many places that designing A/B tests and analyzing their results is important for software products. I, too, understood the importance of experiments from doing research in grad school, but I had never actually studied A/B testing properly. So I wanted to find out what this A/B testing that people commonly talk about actually is, and how it differs from the experimental methodology used in Human-Computer Interaction (HCI). This post is a summary of just the important parts of the paper and book below, after I read them. I also add my own thoughts here and there.

  * [Kohavi, Ron, Randal M. Henne, and Dan Sommerfield. "Practical guide to controlled experiments on the web: listen to your customers not to the hippo." _Proceedings of the 13th ACM SIGKDD international conference on Knowledge discovery and data mining_. 2007.](https://www.cs.washington.edu/education/courses/454/13wi/papers/p959-kohavi.pdf)
  * [A/B Testing [Trustworthy Online Controlled Experiments] (A/B 테스트 [신뢰할 수 있는 온라인 종합 대조 실험])](http://www.acornpub.co.kr/book/trustworthy-abtest)

The paper in the first bullet was written by the authors of the book in the second bullet. So if reading the book feels like too much, just reading the paper will be helpful. I think all the important content is in the paper. This post, too, first summarizes the paper and then, toward the end, adds a bit of content that the paper covers only briefly but the book covers in detail.

There's so much material out there on A/B testing that I wonder whether it's meaningful for me to post about it online, but the way I understand it might help someone, so I'm writing it up and posting it. By the way, the paper above has a lot of great quotes. All the quotes I cite in this post come from the paper.

## What Is A/B Testing?

Put simply, A/B testing is an experimental method in which you 1) expose a group of people to two conditions, called A and B, and 2) measure and compare the results to judge which of the two conditions is better. Here, you can either [expose everyone in the group to both conditions (within subject design) or split them in half and expose one half to condition A and the other to condition B (between subject design)](https://www.nngroup.com/articles/between-within-subjects/), and the A/B testing people talk about for online services mostly refers to between subject design. 

So why is A/B testing useful? The quote below answers that. Actually running an experiment and looking at the results is far more effective for testing a hypothesis than armchair debates over it.

> One accurate measurement is worth more than a thousand expert opinions - Admiral Grace Hopper

The paper includes an example about scurvy. In the 1700s, the captain of a British ship noticed scurvy breaking out among his sailors. The captain suspected the citrus fruit among the supplies was connected and decided to run an experiment. Half the sailors were given limes in their diet (Treatment), and the other half were not (Control). He confirmed that scurvy occurred less in the treatment group, and although at the time no one knew vitamin C was related to scurvy, ships from then on always included citrus in their diets.

Something similar happened with online services. About 300 years later, at Amazon (the company), Greg Linden built a prototype that showed recommended products in the shopping cart. A marketing VP was strongly opposed, on the grounds that it would distract people before checkout. Linden ran a controlled experiment, and the interface showing recommended products led to more sales by a very large margin. Now, apparently, most marketplaces use this kind of interface.

One thing I want to emphasize is that an A/B test is a controlled experiment. Everything other than the variable we want to observe has to be "controlled" so that it's equal. This experimental method is one of the most reliable ways to test a hypothesis. It's also used to verify the effects of drugs or the effectiveness of interfaces. 

So are there experiments done in uncontrolled environments too? Yes. Methods that use data obtained in uncontrolled environments include [post-hoc analysis](https://en.wikipedia.org/wiki/Testing_hypotheses_suggested_by_the_data) and [interrupted time series](https://en.wikipedia.org/wiki/Interrupted_time_series) (quasi experiment). Post-hoc analysis is a method of analyzing collected data after the event has already happened. Doing group-by-group analysis with demographic data is an example. Interrupted time series is a method of introducing a change at a specific point in time and testing a hypothesis through the difference between predicted and observed values. The reason this is a quasi experiment is that treatment and control groups are not randomly assigned. A controlled experiment distributes every factor other than the one being observed evenly, so that nothing besides the variable can affect the observed values, but this is impossible in a quasi experiment. That's because if you sample over the course of time, your sampling is no longer random with respect to factors influenced by time. These methods can't show the effect of a variable precisely, but they can be useful when a controlled experiment is impossible. For example, if you're doing research based on historical events, a controlled experiment is impossible.

## Designing an A/B Test

The structure of an A/B test is shown in the figure below. If you have a population you want to study, you split it in half, assign one half to the treatment group and the other to the control group, and expose each to a different condition. The key in this process is assigning subjects to the two groups randomly. If there's bias in user assignment, there will be bias in the results. Then the Overall Evaluation Criterion (OEC) is measured for each group. You can think of the OEC as the dependent variable. For online services, it's usually a metric like click-through rate or conversion rate. When you design an experiment this way and there's a difference in the OEC between the treatment and control groups, the factor that separates the two groups is the cause of the change in the OEC.

![](https://lh7-rt.googleusercontent.com/slidesz/AGV_vUcrkomI-5hDspYa6JNNj1aprMeQL9BdYIJR64_AbX2ME9x1ftKQ9yqUmM9QkraRpNyIrRTzMPcfYOiTsO6Ax0Wn7hkZWF4o9X9zjmb7X-qRuw9lrnLXb0j36J7JY-uDGTT6949MVAIV5CFSug9TZO1NwmrqnYEL=s2048?key=8BsibB11yM8Lrkv0JY1guQ)
*Source: [Kohavi et al. (2007)](https://courses.cs.washington.edu/courses/cse454/13wi/papers/p959-kohavi.pdf)*

There are some important concepts you need in order to understand A/B testing, and I'll summarize them briefly as bullets.

**Term**| **Description**  
---|---  
Overall Evaluation Criterion (OEC)| The measurable, quantitative goal of the experiment. It's the same thing as the dependent variable. The paper recommends setting a single OEC. If you want to observe several variables, it's better to combine them into one OEC through a weighted sum.
Factor| Refers to a variable in the experiment. In a simple A/B test, one factor takes two values (A, B).  
Variant| Refers to a version that was changed. It's either the control or the treatment.  
Experimentation Unit| The unit of the experimental subject. Usually it's one user, but depending on the case it can also be a session or a page visit.  
Null Hypothesis| The hypothesis that there will be no difference in the OEC between variants. In general, a controlled experiment judges the effect of a factor by deciding whether to accept or reject the null hypothesis.  
Confidence Level| The probability of accepting the null hypothesis when the null hypothesis is true. Usually 95%. The important point is that even if the null hypothesis is true, the probability of rejecting it is not zero.  
Power| The probability of rejecting the null hypothesis when the null hypothesis is false. Power indicates how small a difference the experiment can detect.  
A/A Test| Also called a Null Test. Performed to validate the experimentation system. It's an experiment that checks whether there's no difference in the OEC when the treatment and control groups are exposed to the same variant. If there is a difference, it means the experimentation system isn't assigning users randomly.  
Standard Deviation| Indicates how spread out the data is.  
Standard Error| The standard deviation of the sampling distribution. Put simply, it indicates how far the mean of a sample can deviate from the population. The more samples, the smaller the error. If you want to know more about the difference between standard deviation and standard error, [this video](https://www.youtube.com/watch?v=A82brFpdr9g) is a good reference.  
  

## Analyzing the Results

You've designed and run the test as above. You now have the OEC measured in the two groups, but how can you tell whether there's a difference? Do you just judge by which mean is higher or lower? There's a more rigorous method than that. It's commonly called Null Hypothesis Significance Testing (NHST). It means deciding whether or not we accept the null hypothesis. If we accept the null hypothesis, it means there's no difference between the two conditions; if we don't accept it, we judge that there is a difference.

Whether to accept or reject the null hypothesis is decided according to the following criteria.

  * Choose the dependent variable.
  * Set up the null hypothesis that there's no difference in the dependent variable between groups.
  * Compute the p-value using the dependent variable measured in the two groups.
  * If the p-value is lower than the threshold (usually 5%), reject the null hypothesis.

Here, the p-value means the probability of the measured dependent variables occurring given that the null hypothesis is true. The logic is that a p lower than 5% means the measured values would be that unlikely if the hypothesis were true, so it's likely not true, and therefore you reject it.

## Designing an Efficient Test

Once you know this much, you'll probably wonder how many people in total you should run the experiment on. You'll want to get meaningful results while experimenting on as few people as possible, because that's the efficient way to do it. 

First, let me talk about how to design an experiment that readily produces meaningful results. Readily producing results means an experiment that captures even small differences between the two groups well. This is related to the power I mentioned above. The higher an experiment's power, the greater its ability to detect differences. The way to increase power is to reduce the standard error, and the ways to reduce the standard error are as follows.

  * Increase the number of samples.
  * Use an OEC with small variance. For example, conversion rate (0-100%) inevitably has larger variance than whether someone purchased (0/1).
  * Reduce the variance of the OEC by including in your statistics only the users who were exposed to the variant. This is overlooked more often than you'd think, and I'll explain it in more detail later.

In other words, the sample size depends on how small a difference you want to capture through the experiment. If you want to see small differences, the number of samples gets larger; if not, a smaller number of samples will do. The formula below lets you compute an appropriate sample size.

𝑛 = (4𝑟𝜎/Δ)^2

  * 𝑛 : sample size.
  * 𝑟: number of variants. Assumes samples are distributed evenly across variants. For an A/B test, it's 2.
  * 𝜎: standard deviation.
  * Δ: the minimum difference in the OEC (that you want to detect).

Here's an example of computing sample size. Say that during the experiment period, 5% of people made a purchase on our website. People who purchased spent $75 on average. Then the overall average spend is $3.75, because 95% spent $0. Let's assume the standard deviation is $30. Calling the existing interface A and the new interface B, we want to determine whether B brings about a change of 5% or more in existing revenue. The number of samples required is as follows.

n = (4 * 2 * 30 / (3.75 * 0.05))^2 = 1.6 million people

That's an enormous number. Testing on 1.6 million people at a startup is absurd. We want to reduce the required number of samples. Suppose we're interested not in revenue but in conversion rate (purchase conversion rate). Then we set the conversion rate as the OEC. Say we look at whether the conversion rate differs by 5% or more. Since conversion has only two outcomes, purchased or didn't purchase, it follows a [Bernoulli distribution](https://en.wikipedia.org/wiki/Bernoulli_distribution), and the standard deviation of a Bernoulli distribution is sqrt(p*(1-p)). Computing it this way brings the number of samples down to about 500,000 people. For reference, the denominator in the formula below is 0.05 * 0.05 because the conversion rate is 5% and we want to detect a 5% difference.

(4 * 2 * sqrt(0.05 * 0.95) / (0.05 * 0.05))^2 = 500,000 people

We want to reduce the number of samples further. As the line "Reduce the variance of the OEC by including in your statistics only the users who were exposed to the variant" says, you can reduce the number of samples by restricting subjects to people who were exposed to the variant. In the example above, only people who reached the checkout page can make a purchase. So let's consider only the people who reached checkout, rather than all website visitors. Suppose 10% of all users make it to checkout, and at checkout 50% of users make a final purchase. Then the conversion rate becomes 50% instead of 5%, and if we test for a 5% difference, the standard deviation increases to 0.5 and the required number of samples drops by about half, to 256,000 people.

(4 * 2 * sqrt(0.5 * 0.5) / (0.5 * 0.05))^2 = 256,000 people

Let's think of a more realistic example than the one in the paper. It would be nice to recruit enough participants to achieve the target power, but most services don't have hundreds of thousands of users. So realistically, it's useful to figure out how much power an A/B test would have when run on the people we can actually gather. This means computing the detectable effect from n. Say a company runs ads on Instagram. The ad is shown to 2,000 people a week. Of those, only about 5% on average end up clicking. Then what is the minimum percentage difference in ad click-through rate we can detect with an A/B test? The formula is below, and computing it gives 0.78. This means that when the control group shows average results, the test will say there's no difference unless the treatment group is roughly 78% or more better. It's not a precise interpretation, but it's useful for getting a rough sense of how much difference the two conditions need to have for a significant difference to be measured in the experiment. For example, running an experiment on 2,000 people with a variable that even the experiment designer thinks has a small effect may be pointless. Looking at it this way, you can see that a precise A/B test requires quite a lot of samples.

Δ = 4𝑟𝜎/sqrt(𝑛) = 4*2*sqrt(0.05 * 0.95) / sqrt(2000) = 0.039 = 0.05 * q

q (detectable difference ratio) = 78%

## Limitations and Caveats of A/B Testing

A/B testing certainly has limitations too. First, I'll talk about the four limitations and caveats the paper discusses. 

First, it doesn't tell you the reason for the result. It can't explain why something has an effect. That has to be figured out through qualitative analysis.

Second, you need a balance between short-term and long-term performance. For example, say you're designing an algorithm to increase a search engine's ad revenue. In the short term, the worse the search performance, the higher the revenue, because people can't find the answers they want and so they submit more queries. But in the long run it's bad, because customers leave.

Third, you need to consider the primacy effect and the newness (novice) effect. Users may use a new feature more because it's novel or they're curious (novice effect), or they may use it less because they prefer what they're used to (primacy effect).

Finally, parallel experiment effects can occur. In theory, when you run several experiments at the same time, the experiments may affect each other (interactions). But according to the authors, even when you run many experiments simultaneously, interactions between experiments occur less often than you'd think.

Up to now the content has mainly been from the paper; from here on, I'll talk about content from the book. The book goes into more detail about things to be especially careful about when doing A/B testing.

### Twyman's Law and Experiment Trustworthiness: Misinterpreting Statistical Results

> Twyman's law: "Any figure that looks interesting or different is usually wrong." - A.S.C Ehrenberg

We can misinterpret statistical results for various reasons. In particular, people sometimes misinterpret what the p-value means, and below are common mistakes.

Misinterpretation| Why it's wrong  
---|---  
If p=0.05, the probability that the null hypothesis is true is only 5%| The p-value is computed under the assumption that the null hypothesis is true. It can't tell you the probability that it's true.  
A non-significant difference (p>0.05) means there's no difference between groups.| It may instead mean that the number of samples was insufficient and the experiment lacked power.  
p=0.05 means we observed data that occurs only 5% of the time over many trials under the null hypothesis.| This is an imprecise statement. The p-value is the probability of obtaining a value equal to or more extreme than what was observed.  
  

Also, if the experimental method is wrong, you'll get wrong results. One example is peeking at p-values. This means monitoring the p-value and having a person intervene to stop the experiment at a convenient moment. According to the book, this produces results that are 5-10 times more biased. When a person intervenes and stops the experiment based on the p-value, human intent gets mixed into the results. That's why you should decide the experiment duration in advance, before computing the p-value. 

Repeating the same experiment many times is also not allowed. This is the concept of multiple hypothesis testing: even if a variable has no effect at all, if you run the same experiment 20 times, one of them may by chance come out as statistically significant (1/20 = 0.05). That's not a small probability. So you shouldn't run the same experiment many times without a good reason.

Another case of misinterpretation is falling into [Simpson's paradox](https://en.wikipedia.org/wiki/Simpson%27s_paradox), the paradox that results by segment can differ from the result of the overall total. Suppose a website has a million users over two days, Friday and Saturday, and on Friday 1% are assigned to the treatment group while on Saturday 50% are assigned to it. As in the figure below, even if the treatment group shows better results on both Friday and Saturday, when you add up the totals, it looks as though the control group shows better results.

[![](image.png)](image.png)_Excerpted from A/B Testing [Trustworthy Online Controlled Experiments]_

### Sample Ratio Mismatch

Sample Ratio Mismatch (SRM) refers to the problem where the number of samples in the treatment and control groups doesn't match. In other words, it's checking whether samples were really assigned to the two conditions randomly. Put another way, it's the work of checking that there was no bias in the process of exposing users to the treatment. For example, say you flip a coin 100 times. It comes up heads 45 times and tails 55 times. Even a perfectly symmetric coin can produce this result. But think of it as checking whether, just in case, one side of the coin is dented and producing biased results.

Incidentally, because of this problem, you shouldn't run online ads and do an A/B test on them. That's because most online ads these days are targeted, so they're hard to consider random. When you run ads on a platform like Meta, there's no guarantee that the algorithm assigns samples to each creative truly at random, and in fact when you look at the results, the sample ratios often come out different. Meta does provide an A/B testing feature, but it's hard to know exactly how it works internally either. If you use the A/B testing feature, you have no choice but to just trust the results it gives you.

So how do you determine whether there's SRM? SRM can be determined by applying a standard [t-test](https://en.wikipedia.org/wiki/Student%27s_t-test) or a [chi-squared test](https://en.wikipedia.org/wiki/Chi-squared_test) to the sample ratio of the two groups. Explained simply, the process goes like this. If sampling is truly random, the ratio between the groups should be 1:1. You check whether the ratio of the two groups deviates statistically significantly from 1.0. For example, suppose 821,588 people were assigned to the control group and 815,482 to the treatment group. Running a chi-squared test gives a p-value of 1.8E-6, so the hypothesis is rejected. That is, the sampling wasn't random, so the trustworthiness of this experiment goes down. For this reason, if you're doing A/B testing, it's a good idea to always check whether your samples have SRM.

I made a simple [tool for analyzing A/B test results](https://docs.google.com/spreadsheets/d/1P99RUGUj5iYJYR29Ekzyp9mtFSznatrVv5z-eV91zGs/edit?usp=sharing), including an SRM test, in Google Sheets. Anyone who needs it is welcome to take it and use it, and I plan to update it if errors are reported.

## Can You Build a Great Product with A/B Testing Alone?

From here on, it's my own thinking. To cut to the conclusion, I don't think you can build a great product with A/B testing alone. I compare A/B testing to a very sharp scalpel. I think it's right for refining fine details in a product but wrong for setting the product's overall framework. When you're designing an early product, there are far too many parameters. Testing every parameter while building the product is extremely inefficient. I think the overall framework has to be designed by intuition, and A/B testing is effective in the process of setting the detailed direction. To add a bit, intuition doesn't mean just doing whatever I think. People often seem to mistake it for that. You need a process for building up intuition. Understanding users closely is probably one way to do it.

Similar to the above: if you can't form an appropriate hypothesis, A/B testing is useless. But when there's not even a product framework yet, it's very hard to form a rigorous hypothesis. For example, if you think carefully about a hypothesis like "If we build a social network where people can share photos and hit like, the service's DAU will be at least 10,000," you'll see that it's a proposition that can't be tested experimentally, because you can't create a control group. I don't think you can find Product Market Fit (PMF) with A/B testing.

Because A/B testing finds the better of two options, when both are bad options you have no way of knowing. I think this is a critical problem: if I don't have the ability to create a good treatment, I can run a hundred A/B tests and still not build a good product. 

With A/B testing, it's hard to set up and experiment with a long-term OEC. A good product has to provide a lot of value over a long period. Proving that experimentally requires running the experiment for a long time, which isn't easy. It takes a lot of resources, and at an early-stage startup where the product changes quickly, perfectly controlling variables over a long period is no easy task. Rather than running a long, rigorous controlled experiment, it may be more effective to update the product quickly, even if it's imprecise, and look at the response (this would be an interrupted time series case).

Nevertheless, A/B testing is important. There are moments when you need a scalpel. What matters is clearly understanding the strengths and weaknesses of A/B testing and using it precisely when it's needed.

> The fewer the facts, the stronger the opinion - Arnold Glasow
