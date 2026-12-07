---
layout: blog_post
lang: en
title: "Sugar-Free SNS"
permalink: /blog/sugar-free-sns/en.html
publish_date: 2026-05-25
excerpt: "Drawing an analogy to sugar-free food, I diagnose today's provocative, addictive social media as having degenerated into 'social broadcasting' optimized for the ad model. I propose the 'context bubble,' which preserves users' context, as an alternative, and share my thinking on building a platform for real communication that tastes good even without sugar."
---

This is the age of sugar-free. More and more people drink Coke Zero, and beer has gone beyond non-alcoholic to zero-calorie. There's zero-calorie soju, and plenty of ice cream with no sugar in it.

There used to be a saying, accepted as a matter of course, that 'anything tasty is bad for you.' But as technology has advanced, that saying has become a thing of the past. Coke Zero and regular Coke now taste almost the same, and sugar-free ice cream is as tasty as regular ice cream. Other things that provide sweetness go in instead of sugar, but from what doctors say, the general opinion seems to be that they're better than sugar.

I've long thought something similar about social media. More broadly, about media and content. I felt that many things were becoming more and more provocative. It's been that way since X was still called Twitter. Packaging similar stories in an ever more provocative way struck me as a problem. To use a food analogy again, it felt like all the different noodle dishes (pho, Pyongyang naengmyeon, makguksu, and so on) were disappearing and only instant ramen was left.

The peak of this provocation was short-form video. I think short-form video resembles instant food like ramen in that it doesn't give you any great satisfaction, yet keeps you coming back and is hard to quit. A [2025 study by Bursztyn et al.](https://bfi.uchicago.edu/insight/research-summary/when-product-markets-become-collective-traps-the-case-of-social-media/) shows quite an interesting result on this. When college students were asked how much they'd need to be paid to delete TikTok, they answered they'd delete it for $59. Conversely, if everyone, including themselves, could delete TikTok, they said they'd *actually be willing to pay $28*. Looking at this, I suspect people use TikTok so much not because they like it or because it's a service with real utility, but to avoid being socially left out for not keeping up with trends.

I think the social media platforms dominating the market today got there not because they're good products, but by making themselves addictive and applying social pressure. How many people watch two hours of short-form video and then think they spent their time well?

Meanwhile, I recently read an impressive article (1) and two papers introduced in it (2, 3), and they made me want to examine and organize what I'm currently working on from an academic perspective.

1. [RIP social media. What comes next is messy](https://arstechnica.com/science/2026/05/rip-social-media-what-comes-next-is-messy/)
2. [Larooij, M. and Törnberg, P., 2025. Can we fix social media? testing prosocial interventions using generative social simulation. arXiv preprint arXiv:2508.03385.](https://arxiv.org/abs/2508.03385)
3. [Törnberg, P., 2026. Echo chambers can emerge without algorithmic personalization or a preference for homogeneity. PloS one, 21(5), p.e0347207.](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0347207)

## The Problems with Social Media

### The Problems as Academia Sees Them

Paper 2 lays out well the problems with social media as academia sees them. Anyone with even a little interest in social media will readily relate to them. First, as users consume fragmented information, they become ideologically homogenized. This phenomenon is sometimes described with the terms echo chamber and filter bubble. Second, because algorithms are designed to maximize users' attention, they end up exposing more provocative content more often. Third, influence becomes concentrated in a small number of users. A few users' posts get disproportionate exposure, and their opinions are overrepresented.

I agree with all of the problems academia identifies. But the problems academia talks about may not be problems from a product or market perspective. They're closer to describing what characteristics social media has; they don't say whether those are really things that 'need fixing' from a market perspective. Why on earth should Instagram or TikTok solve the problems of social media that academia studies? You could say they have an ethical responsibility, but as long as they stay within the bounds of the law, it's not their job.


### The Problems as I See Them

I think the problems mentioned above are ultimately connected to user needs. That's why I think a social network that solves them has market potential. Article 1 says that today's social media platforms are closer to 'Social Broadcasting' services (SBS) than 'Social Network' services. If you put together the problems discussed above, it's easy to understand why they became broadcasting services. The communication function that social networks promised has disappeared, and all that's left is the function of amplifying a few voices. Companies probably made this choice because building a broadcasting station is more advantageous for the advertising business than building a channel for communication.

The reason SNS companies turn into SBS companies, that is, the reason networks concentrated around a few people form and provocative content is what mainly circulates, is ultimately that they have an advertising business model. Because they need to increase impressions, they naturally end up building SBS. And there's no great secret to it. Paper 3 shows that network polarization can arise from a very simple mechanism. You can create an extreme social network with simple methods, and in an advertising business model this can be effective.

But I fundamentally doubt that people are satisfied with SBS optimized for the advertising business. As I said above, most people use SBS, but there's no empirical evidence that they're satisfied with it. People want communication. This is an all too obvious need. Yet ironically, the social media market today is empty. Some might think social media is a sufficiently mature market, but I think it's actually a market that has been emptied out.

I think the problem is the absence of an online service where people can communicate freely, exchange opinions safely, and meet new friends.

## The Context Bubble

In Article 1, Professor Törnberg says that filter bubbles might actually be a solution to the problem. Network polarization happens when users, confronted with opinions different from their own, leave their group and coalesce into another group. So ultimately you need to keep users from leaving, and the logic is that maintaining filter bubbles at a certain level can prevent that. This is an argument that runs counter to the conventional negative view that filter bubbles must be eliminated.

I think we need to go beyond the filter bubble and create a 'context bubble.' If a filter bubble shows you only content from people with similar opinions or tastes on a single topic, a context bubble means showing you content from people whose context is similar to yours. For example, a filter bubble would filter and show you opinions for or against the government's AI policy, whereas a context bubble would show you how people who watched Park Chan-wook's *No Other Choice* (어쩔수가없다) and interpreted the film from the perspective of changes to labor in the AI era evaluate the government's AI policy.

In addition, I think a context bubble should show context not only when filtering content but also in the process of delivering it. It's a machine that takes context as input and outputs context. The reason context-free content has an advantage on SBS is that it's easy to understand and so can spread widely. But without context, meaningful communication is impossible. Misunderstandings pile up, and extreme content naturally gets produced. That may be good for an advertising business model, but it's not useful to users at all.

## What I'm Up To

I have two firm beliefs.
- Better products win. 
- A product that's useful to users is a good product.

I think people want to communicate, but there's currently no platform for that communication. I think a platform where people can communicate safely and meaningfully would be useful, and that such a platform would succeed. Meaningful communication has to take the user's context into account and preserve the content's context. Such a system naturally moves away from provocation. Not being provocative doesn't mean it's not fun. Like Coke Zero, I think you can make something tasty without sugar.

These days I'm building a service that can achieve this goal. There's still a really long way to go. I need to solve the cold-start problem, and there's barely a business model. I don't know exactly which path to take, but I know where to put my foot down right in front of me. I'm going one step at a time.

## Looking for People

I'm looking for people who share a similar sense of the problem. Researchers, students, people working at startups, designers, developers, VCs, investors: anyone is welcome. I'd like to talk with people who are interested in thinking about and solving similar problems. I'm not in a position to hire or take investment right now. It looks like I'll be working alone for the time being. But I think I need to keep learning by talking with all kinds of people so I can check for myself whether I'm heading down the wrong path, so I'm publicly looking for coffee chat partners like this. If you'd like to share your thoughts on the problems of social media and their solutions, please feel free to reach out anytime at [keunwoopark.524@gmail.com](mailto:keunwoopark.524@gmail.com). I'll buy you a coffee.
