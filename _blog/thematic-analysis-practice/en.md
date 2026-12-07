---
layout: blog_post
lang: en
title: "Thematic Analysis - In Practice"
permalink: /blog/thematic-analysis-practice/en.html
publish_date: 2025-04-05
excerpt: "A summary of the six-phase method for actually doing Thematic Analysis (TA), based on Braun & Clarke's book. Useful for anyone just starting out with TA or wanting to check whether they're doing it right."
---
This post summarizes what I took away from reading [Thematic Analysis: A Practical Guide by Virginia Braun and Victoria Clarke](https://uk.sagepub.com/en-gb/eur/thematic-analysis/book248481). The book is divided into two main parts. The first part is about practice, and this post covers only that part. I think it will be helpful for people who want to try Thematic Analysis (TA) but don't know how to go about it, or who are confused about whether what they're doing actually counts as TA.

Here's how I came to read the book. Whenever I see a reference to TA in an HCI paper that did qualitative research, it almost always cites the paper [Using thematic analysis in psychology](https://www.tandfonline.com/doi/abs/10.1191/1478088706QP063OA). I'd been meaning to read that paper. Then I found out that its authors had written a book called Thematic Analysis: A Practical Guide. I figured this book would let me study TA properly, so I bought it with some excitement and read it.

The book breaks TA down into six phases. In this post, I'll briefly explain the general concept of TA and what each phase involves.

  1. Familiarization
  2. Coding
  3. Generating initial themes
  4. Developing and reviewing themes
  5. Refining, defining and naming themes
  6. Writing

## What is Thematic Analysis?

Thematic Analysis (TA) is a method for doing qualitative analysis. It develops, analyzes, and identifies patterns in qualitative data, using systematic approaches such as "coding" and "theme development" along the way. Put like that, it might sound like a complicated methodology, but once you get into it, it isn't very different from what we usually think of as data analysis. Let's take an example of where TA could be used. Suppose we started with the question, "What problems do parents face while raising their children?" and have data from interviews with parents. TA can be used as a way to identify the problems parents face from these interviews and analyze their causes.

One thing to be careful about is that TA is a method, not a methodology. A methodology implies a concretely defined process, whereas a method only defines the goal, and the process can vary relatively widely. From this perspective, the authors call the kind of TA they advocate _reflexive TA_. What is reflexivity? If you look it up in an English-Korean dictionary, the first meaning that comes up is "recursion," but that's not the sense here; it's used in the sense of "self-reflection." According to the book, reflexivity refers to an attitude of continually thinking about and considering how the researcher's situation and background affect the participants during the research process, and ultimately how they may affect the results. Concretely, it means periodically looking back on the assumptions, expectations, choices, and actions you make during the research. It requires constant self-reflection.

Put this way, you might think reflexivity is there to maintain the objectivity of the research, but that's not the case. This was one of the new things I learned from the book: TA is inevitably subjective, and that is not a limitation of TA but rather its very essence. You might wonder whether subjective research is inevitably biased. But the book argues that this bias is not a bad thing. This has to do with how we define the nature of "knowledge." People commonly assume that there is absolutely true knowledge out there and that the researcher's job is to discover it. That may be true for the natural sciences, but TA, at least, thinks differently. TA takes the view that the researcher is not discovering knowledge that exists in nature, but producing knowledge. This touches on the ontology and epistemology of knowledge, but I'll leave it at that for this post. Now let's look at each phase in more detail.

## Familiarization: Getting to Know Your Data

The book says almost nothing about how to collect data or the data collection process. As the name TA suggests, it's about analysis. There are many and varied ways to collect qualitative data. If I were to recommend books that cover data collection well, I'd recommend [Research Methods in Human-Computer Interaction](https://www.amazon.com/Research-Methods-Human-Computer-Interaction-Jonathan/dp/0470723378) and [Universal Methods of Design (디자인 방법론 불변의 법칙 100가지)](https://product.kyobobook.co.kr/detail/S000001226665). In any case, the starting point is a situation where you already have qualitative data.

Familiarization is divided into three distinct activities. The first is immersion. Here, what matters is to keep looking at the data and understand it. You should internalize the data to the point where, even if all of it disappeared, you could roughly recall what data there had been. The second part is looking at the data critically. This is somewhat the opposite of immersion. Rather than simply memorizing the data, it's a process of understanding why the data came out the way it did. The following are questions you can ask during the critical process. Of course, you don't have to limit yourself to these. Note that immersion and critical engagement can be done simultaneously or sequentially.

  * How does the person make sense of whatever it is they are discussing?
  * In what different ways do they make sense of the topic?
  * How 'commen-sense' or socially normative is this depiction or story?
  * How would I feel if I was in that situation?
  * What kind of world is 'revealed' through their account?
  * What different ways could I make sense of the data?

The third is note-making. This process organizes your familiarization in the form of language. Notes can take a huge variety of forms. They could be scribbles with a pen on paper, or a neatly organized document. One example in the book was a hand-drawn word cloud. It's best to organize things in whatever way is comfortable for you. The purpose of this process is to organize the dataset as a whole and the researcher's thoughts before moving on to the next phase, coding. During coding you look at individual data items, but that's only possible if you have a rough structure of the whole dataset in your head, and note-making is where you build that.

There's no clear answer for when to finish familiarization and move on to the next phase. You can move on when you feel it's been enough. It's also fine to spend a lot of time on this phase. That said, there's absolutely no need to wait until you perfectly understand everything in the dataset.

## Coding: Finding Patterns

Coding refers to the process of exploring the data and finding patterns within it. As a result, you derive codes and attach code labels to each piece of data. A code is the output of the coding process: an analytic idea, or a concept or meaning about some part of the data. A code label is a concise form of a code and is assigned to a portion of the data. Coding is an organic, evolving process with no fixed framework. That's why codes keep changing. You don't find all the codes in one go. Also, as mentioned above, this process is subjective; it's a process of interpreting the data and creating its meaning (I deliberately didn't say "finding"). For this reason, the authors don't recommend having multiple coders code the data in order to arrive at the "right answer." Having multiple coders work together can be good for generating more diverse insights, but it isn't required. The authors say that having a single researcher do the coding is normal, and in some respects can even be a good thing.

There are two approaches to coding. One is the inductive approach, and the other is the deductive approach. The inductive approach generates codes from the data. However, a perfectly inductive approach cannot exist. The researcher's background and level of knowledge define the perspective from which they view the data, and they can only see within that frame. That doesn't mean the inductive approach is impossible or meaningless, though. You just need to gradually broaden it over the course of coding. The deductive approach starts from the researcher or from theory. Deriving codes from the data is similar to the inductive approach, but because the research question itself comes from theory, the codes themselves end up grounded in theory as well.

There are two kinds of codes. One is the semantic code, and the other is the latent code. Semantic codes are codes that are explicitly expressed. They mainly capture what participants say. Latent codes capture more underlying meanings. These are often derived by the researcher. There are various misconceptions about these two types of codes, which the book summarizes as follows.

_Misconception_|  _Response_  
---|---  
A code is either semantic or latent.| The two levels are not a dichotomy. Most codes sit somewhere between the two.  
Latent coding is more sophisticated or better than semantic coding.| That's not the case. Latent coding may be more difficult than semantic coding, but that doesn't mean it's more sophisticated or better.  
Semantic coding is more trustworthy than latent coding.| This error stems from two assumptions. One is that in semantic coding, the researcher represents things as they are without interpreting meaning; the other is that interpreting the meaning of data from the researcher's perspective is untrustworthy. But we always inevitably interpret meaning, and our own opinions and values enter into that process. Objectivity has nothing to do with the type of coding.  
Latent coding can uncover meanings that exist in participants' unconscious.| This is also a common error. "Latent" means not overtly visible; it has nothing to do with the unconscious. That said, it's possible if you code against the background of a theory that allows for analysis of the unconscious.  
Semantic coding must quote participants' words.| Not necessarily. Semantic coding is not about summarizing what participants said, but about expressing ideas that are explicitly evident.  
If you use words that aren't in the data, it's a latent code.| Not using participants' exact words doesn't make it a latent code. The key is expressing ideas that aren't overtly visible; it has nothing to do with word choice.  
Semantic codes must not say anything beyond the data.| Semantic codes can also involve the researcher's interpretation, so through that interpretation they can say things that are connected to the data but not exactly in it.  
  
The book offers three guidelines for coding. First, don't just copy the data. A code should capture the meaning of the data concisely and succinctly. Second, specify a particular perspective. A good code label shouldn't be overly general. For example, a label like "choice is important" is better than just "choice." Third, put your own view into the code label. To continue the previous example, a label like "making choices is ultimately important" includes the analyst's view. Labels like this can be considered better labels.

Coding isn't something you finish in one pass. If some codes are at too low a level or too high a level, you'll need to adjust their levels. You might also miss some codes. That's why the book says to go through at least two rounds of coding. It also recommends shuffling the order of the data. For example, if you have 20 data items, you might start from item 1 in the first coding session and from item 10 in the second.

In truth, coding is a never-ending task, because there's no limit to the meanings that can be derived from data. But at some point we have to stop. The point at which you can stop coding is when you, the researcher, feel it's been enough. To judge this, it helps to ask yourself, "Would I be okay if I lost all my data right now?" The code labels should capture all the meaning the data held, and once they reach that level, it's fine to stop coding.

## Generating initial themes: Finding Themes

Once coding is done, you need to find themes through the codes. Finding themes means finding patterns in the data. So a code found in only one participant can't be material for a theme. That's not to say such data is unimportant, just that it doesn't fit the kind of theme TA is looking for. One good way to find themes is to scatter the codes out and try grouping them again. As you do this, you might feel that some codes could be themes in their own right. That's possible too. What the book emphasizes is that these intermediate steps are not rules you must follow.

The book says that using visual diagrams helps. You represent the relationships between potential themes and subthemes as a thematic map. Below is an example of a thematic map. A thematic map helps you grasp patterns of meaning found in the data and potential connections and disconnections between themes.

![](https://media.springernature.com/full/springer-static/image/art%3A10.1007%2Fs11135-021-01182-y/MediaObjects/11135_2021_1182_Fig1_HTML.png)
*Source: [Springer - Quality & Quantity (doi:10.1007/s11135-021-01182-y)](https://link.springer.com/article/10.1007/s11135-021-01182-y)*

The book says you may end up creating three levels of themes during TA. The highest level is the overreaching theme. This is a single theme that encompasses several themes. However, deriving an overreaching theme isn't common in reflexive TA, nor is it required. A theme refers to a single multifaceted concept and is the most important unit of results in relexive TA. A subtheme is a concept that sits beneath a theme and illuminates only a specific part of it.

There are five important points in forming initial themes. First, you don't need to capture everything in the data. The same goes for the final output. TA is a process of building a story to answer the research question; its purpose is not to represent everything in the dataset. Second, a theme needs a coherent central concept. The relationship between a theme and the data can be likened to a dandelion seed head. The individual dandelion seeds can fly away, but they're attached to the flower at the center. Likewise, a theme doesn't need to contain everything about each individual data item, but it should be a concept that can bind them together. Third, don't get too attached to the themes at this phase. The themes derived here are candidates, not final ones. Fourth, it's fine to have more themes than you'll ultimately end up with. There's no need to try too hard to cut down the number of themes at this phase. Fifth, don't view codes and data as questions and answers. When making clusters of codes, you shouldn't aim to answer a particular question. For example, avoid gathering codes that answer a question like "Why don't people have children?" This kind of process gets in the way of grasping the patterns that exist across the whole dataset and makes you miss insights that aren't obvious but may ultimately prove useful and important.

You might wonder how many themes is the right number. Again, there's no set rule, but if there are too many initial themes, it can lead to a disconnected analysis or cause difficulties in the later refinement process. So if you feel you have too many themes, it may be necessary to make an effort to reduce them.

## Developing and reviewing themes: Iterating

This is the process of repeatedly going over the initial themes and improving them. The first step in this phase is checking whether the codes tagged to each piece of data are appropriate. Then you review each individual theme to see whether it can really be considered a valid theme. There are some questions that are useful to ask in this process. It's natural, and expected, that the themes you initially derived will change a lot as you refine them. As mentioned above, you shouldn't be too attached to your initial themes.

  * Can you define the boundaries of the theme?
  * Is there enough data to support this theme?
  * Is the data within the theme too diverse?
  * Does the theme carry meaningful significance?

Once you've reviewed each theme, you also need to review against the entire dataset. The book emphasizes this step, because the TA process is one that pulls the researcher away from the data. When finding themes, you mostly build them by looking only at the codes. As a result, you may end up deriving themes that have weak relevance to the original data.

However, depending on the case, it's also possible to use only part of the data rather than all of it. It's fine to carry out TA using only the questions from the collected data that are relevant to the research question. This is a different concept from [cherry picking](https://en.wikipedia.org/wiki/Cherry_picking), because it isn't about the researcher taking only the data they agree with and ignoring the rest.

As you refine your themes, you may discover points of contradiction, because some data may express opposing views. In that case, is it okay for themes to contain contradictory content? First of all, a single theme should not contain contradictory meanings. However, there can be themes with opposing meanings. Also, when contradiction itself is the subject of the research, there can be themes that are about the contradiction.

## Refining, defining and naming themes: Finishing Up

This phase, too, is essentially an iterative process of deriving themes. Think of it as the finishing work. In this phase, you check whether you've derived appropriate themes by writing theme definitions. A theme definition is a few sentences that clearly describe a single theme. If you can write a theme definition well, you can consider the theme well derived. If you have trouble writing a theme definition, you'll probably need to do more refining. A theme definition can be considered well written if it answers the following questions.

  * What is the theme about?
  * What are the boundaries of the theme?
  * What is unique and distinctive about the theme?
  * How does each theme contribute to the overall analysis?

Finally, you need to name the themes. Naming is more important than you might think, because readers should be able to grasp a theme intuitively through its name, and a poorly chosen name can lead them to misunderstand the theme.

## Writing: The Final Phase of Analysis

Writing up the results of the analysis is not a separate process from analysis but a part of it. So the analysis can't be considered complete until it's written up. Analysis continues to happen during the writing process as well. This isn't a sign that the analysis was incomplete; it's a characteristic of qualitative analysis methods. In quantitative analysis, you usually derive the results first and then simply organize them into writing, and no analysis happens while writing. But in qualitative analysis, analysis keeps happening as you organize the results and build the overall story. I think the reason is that the output of qualitative analysis is itself a story.

A paper or report first needs the basic content. You need an introduction and literature review to explain the motivation and background, and you need to explain the method (or methodology) used in the research. In this section, it's good to justify why you used TA. Explanations like "it's a method many others use" or "to find patterns in the data" aren't very convincing. It's better to explain that TA was suitable because the particular study had a certain purpose. Then you need to describe in detail how you actually collected the data. Finally, you write the results and discussion. It's good to approach this part structurally as well. It works well to first give an overall description of the themes you derived and then explain each theme. When describing a theme, there should be parts that set out the researcher's thinking, and it's also necessary to quote portions of the data. When quoting, it's good to use vivid examples and avoid relying too heavily on data from particular participants. It's also best to avoid quoting the same data repeatedly and to strip out unnecessary details. If context is needed to understand a quote, it should be clearly presented alongside it.

There are two main purposes for quoting. One is illustrative. You explain what a theme contains by showing concrete examples. The other purpose is analytic. You start from a specific part of a quote and use it to support the researcher's analytic claims. In other words, it's less about illustrating the theme itself and more about illustrating the process of analysis.

You can also make various mistakes when writing up your analysis. Common mistakes include the following. First, paraphrasing the data. That isn't analysis; it's just expressing the data differently. Second, quoting without analyzing the data. Third, arguing with the data. This is when, instead of analyzing the data, you explain why the data or the participant is wrong. Fourth, the quoted data doesn't match what the analysis claims.

One thing you might wonder is whether you need to explain whether the results of the analysis are generalizable. Generalization means that the results of the research apply not only to the sample group that participated but to others as well. Qualitative studies with small samples are often plagued by the generalization problem. Also, since they don't involve statistical analysis, it can be hard to present objective grounds for generalization. I imagine anyone doing qualitative research has wrestled with this at some point. But the book doesn't offer clear guidelines on this either. It does say that you need to make the case that your results are generalizable, and it shows various examples. As far as I understand, the general approach seems to be to identify a generalizable context from which the results were derived, and then argue that this context is a general one.

## Closing

TA is a widely used methodology in qualitative research. The paper written by the authors of the book mentioned above had been cited more than 200,000 times as of this writing. But for people like me who studied in engineering or are used to quantitative analysis, it can feel difficult. Because TA is a research method rather than a fixed process, it can feel like the researcher can do whatever they want. But that's not actually the case, and it's easy to misuse, so there can be a lot of difficulty in carrying it out. I've never done TA properly, partly because I hadn't studied it enough and had a vague fear of it, and partly because I didn't do research that required TA during my PhD. But working at a company, I've been feeling the need for it more and more. Reading the book and summarizing it, I realized there were things I had misunderstood, and I learned from that. I think it will be a big help for me in doing qualitative research going forward.
