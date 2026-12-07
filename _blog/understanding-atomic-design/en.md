---
layout: blog_post
lang: en
title: "Understanding Atomic Design"
permalink: /blog/understanding-atomic-design/en.html
publish_date: 2025-01-28
excerpt: "Based on Brad Frost's Atomic Design, a summary of why design systems are needed and the core concepts of the atoms-molecules-organisms-templates-pages structure."
---
Our company is a small startup offering play services for infants and toddlers. Within it, the software team builds an app that provides play information and a website aimed at offering a convenient service purchasing experience. Two developers and one designer are building these two main services. The team is small, but we build, operate, and maintain a design system. There have been many difficulties along the way, though, and while looking for resources to solve them, I learned about atomic design. I had been thinking a lot about how to build a good design system, so I decided to take this opportunity to study atomic design, and in this post I summarize what I studied.

## Even Small Teams Should Build a Design System

You might wonder why a team of only three people is thinking about a design system. First, I want to share my thoughts on why even a small team should build a design system. The reason a design system is needed and the reason to build one yourself are different, and I think that unless you're building a single service alone, a design system is necessary, and it's better to build it yourself.

Let's talk first about why a design system is needed. I'll think about it from the perspective of the people building the product. When two or more people build a single service, whenever you implement some interface, you'll want to know whether a particular component has already been implemented, and if it has, you'll want to just grab it and use it. To communicate efficiently at the component level like this, you have to agree on which interface patterns will be implemented in advance as components. That is a design system. From the perspective of developing multiple services, it would be efficient to take components already implemented in another service and use them as-is. To do this, defining common components has to come first, and that too is the same as building a design system.

The reasons to build a design system yourself are as follows. Open design systems have to be usable anywhere, so they have an excessive degree of freedom. If you look at open-source design systems like [Material Design](https://m3.material.io/) or [daisyUI](https://daisyui.com/), they contain only really basic components like buttons and text inputs. You have to combine these to define higher-level components that fit your own service, and doing that is essentially building a design system.

## Atomic Design by Brad Frost

I wrote this section after reading a short book called [Atomic Design by Brad Frost](https://atomicdesign.bradfrost.com/table-of-contents/). I left Chapter 3 out of the summary because it's about a specific tool.

### Ch 1. Designing Systems

The first chapter talks about the need for design systems. If a website has only 5 pages, building it may not be very difficult, but if it has 30,000 pages, building every page one by one would be extremely hard. To solve this problem, the book talks about modularity. Instead of building pages, you build modules and compose pages by combining modules.

Modularity has several advantages. First, it makes the system easier to maintain. When updating software, redesigning and reimplementing the entire interface from scratch every time is very inefficient. If the software is modular, you can keep updating it part by part. Second, for a similar reason, you can apply an iterative process. This is possible because the unit of change is small. You modify in small units, test, and watch how users respond.

The modularity discussed here doesn't mean just stylistic modularity; it also means modularity at the code level. The book mostly talks about JavaScript and CSS, but React, which is widely used these days, is also a framework that makes modularity easy to use, and you could say it's a good framework for applying atomic design. Of course, modularizing style also has advantages: from a designer's perspective, you can test small units of the interface, so you can test a wider variety of options and find better design solutions.

This chapter, going in a slightly different direction from what I said above, discusses the downsides of using existing design system frameworks (e.g., [Bootstrap](https://getbootstrap.com/)) and explains why you should build your own design system. In the end, every system people build is different, and existing frameworks may not suit the system you're trying to build. For example, component names or structures may be set up in ways that don't fit. On top of that, if everyone uses existing frameworks, all systems will look similar and a brand's personality may not come through. For reference, our company already had a brand before I joined, and although I was building new software, I needed to respect and maintain the existing brand to some extent, because it had to connect, to some degree, with the play kits we were already selling.

A design system can express a brand's identity, provide a design language that makes building products more efficient, and even provide guidance on UX writing. The style guide within the system makes it easy to apply consistent design across the software, and it smooths communication within the team by getting everyone to use the same terminology. For example, what one person calls the "main image," someone else might call the "hero image." Rules set by a design system prevent this kind of confusion.

I think the emphasis in "design system" is not on design but on system. That's in line with the quote below from this chapter.

> _We’re not designing pages, we’re designing systems of components. -_[Stephen Hay](http://bradfrost.com/blog/mobile/bdconf-stephen-hay-presents-responsive-design-workflow/)

### Ch 2. Atomic Design Methodology

This chapter is where the core content starts. Atomic design is conceptually really simple. It borrows the concepts of atoms and compounds from chemistry. Just as a hydrogen atom and an oxygen atom combine to make water, in atomic design atoms come together to make molecules. There are five layers of elements in total.

  * Atoms
  * Molecules
  * Organisms
  * Templates
  * Pages

[![](https://atomicdesign.bradfrost.com/images/content/chemical-equation.png)](https://atomicdesign.bradfrost.com/images/content/chemical-equation.png)
*Source: [Atomic Design by Brad Frost](https://atomicdesign.bradfrost.com/table-of-contents/)*

[![](https://atomicdesign.bradfrost.com/images/content/atomic-design-process.png)](https://atomicdesign.bradfrost.com/images/content/atomic-design-process.png)
*Source: [Atomic Design by Brad Frost](https://atomicdesign.bradfrost.com/table-of-contents/)*

An atom is the smallest unit of an interface that can't be broken down any further, like a basic HTML element. A molecule is a pattern made by combining atoms; for example, it could be a component that combines a text input and a button. The book recommends that molecules follow the [single-responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle). This principle says a molecule should do only one thing and do it well. An organism is a component made by combining molecules, and a navigation bar is an example. A navigation bar usually has several buttons and sometimes even a text input. 

Next is the template, and there's nothing particularly special here. It's the template as we generally think of it, sometimes also called a layout. It's a frame without any specific content, and you can think of it as composed of a combination of organisms. The reason you need to design templates well is that it's necessary to create pages that users can easily understand and use based only on the structure of the content, even without the content itself. An interface that's well designed even without content won't have any particular problems once content fills it. Finally, a page means a single finished page fully filled with content. The image below captures the five layers of atomic design nicely.

[![](https://atomicdesign.bradfrost.com/images/content/instagram-atomic.png)](https://atomicdesign.bradfrost.com/images/content/instagram-atomic.png)
*Source: [Atomic Design by Brad Frost](https://atomicdesign.bradfrost.com/table-of-contents/)*

Atomic design has several advantages. Atomic design makes it easy to move back and forth between each level, from the abstract to the concrete. This matters because the design process isn't linear. You might be making atoms and then make a template, or be making a page and find you need to modify an organism. Continually moving back and forth between concrete and abstract parts like this is the nature of design work, and atomic design, by creating layers in the design process, makes it easy to carry out this kind of nonlinear design process. The text compares nonlinear design to the process of painting. When painting, too, you lay out the overall composition, then paint the details, then step back again to see the harmony of the whole canvas. Design is the same, and atomic design acts as a guide telling you how far to step back from the canvas.

Atomic design also makes you think about structure and content separately. I don't think the text explains this advantage clearly enough. To explain it in my own understanding: content and structure are intertwined like the chicken and the egg, because you have to design structure according to content and create content according to structure. Either way, there's no doubt they're two important elements that affect the user experience, and I think atomic design, by clearly distinguishing the two, gives you a viewpoint on which vantage point to look at the problem from.

### Ch 4. The Atomic Workflow

This chapter mainly deals with process. It stresses building a design system right away, while saying the process is bound to be complicated. What personally struck me was the process of creating an interface inventory. The book introduces it as the first step in building a design system: you gather the interfaces on every page and find patterns among them. Then you build the design system from those patterns. The text names four advantages of an interface inventory. 

  * Captures all patterns and their inconsistencies
  * Gets organizational buy-in
  * Establishes a scope of work
  * Lays the groundwork to a sound interface design system

The interface inventory made quite an impression on me, since I had only been thinking of building a design system in a top-down way. The top-down way means composing components before composing screens, or, even when finding patterns in screens, finding them only within the frame of already-composed components. In other words, once I'd built the lower-level structure, I didn't really try to change it. But this approach ignores the nonlinear design process. In the course of design, there are times when you have to break existing structures at various levels and rebuild them, and I had been trying to avoid that as much as possible. If at some point the design's consistency drops or the design system feels inefficient, you need to modify the lower-level structure through a bottom-up approach, that is, finding patterns in the screens.

This chapter says the design process shouldn't be waterfall. The book talks about it at length, but this is obvious: because the design process itself is nonlinear, running a project in a linear waterfall way is bound to cause problems. The book says UX design, visual design, and development should all happen together. That doesn't mean everyone has to be equally immersed all the time. Depending on the stage, some parts may do more work and others less.

What struck me is that this chapter says development is also design. The author says HTML and CSS are not programming languages; they are code, but very different from other languages. They're just tools for design, too. On that basis, he criticizes the structure at typical companies where the design team and the development team are completely separated. 

To add a bit of my own thinking here: I think developers (at least if they do front-end development) need to know about design, and designers need to know about development. The reason is quite obvious: the design process is nonlinear to begin with, so the boundary between the two can't be cleanly divided. Discussions often mix the two. Also, the developer is ultimately the person who adds the final touch, and I think knowing even a little about design concepts like usability, rather than nothing at all, lets you build a better product. The output of someone who understands what they're building and someone who doesn't is very different. Lastly, from a designer's perspective, a designer always has two groups of customers. One is the actual users and the other is the developers. If so, naturally designers should review their design output from the developer's perspective, and to see it from the developer's perspective, they need an understanding of development.

Quite helpfully, this chapter explains concretely how to set the direction of a design system. First, you work on templates. This means designing what information should be placed where on the screen, and can be seen as designing the information architecture from a logical and a visual perspective. After that you set the visual concept, and the author introduces something called the 20-second gut test. This means looking at various websites and rating your preference based on gut feeling. After everyone rates them individually, you group the ones that got high scores and the ones that got low scores and explain the reasons for each. Through this process, you can figure out what visual direction the team is pursuing. After that, you move on to creating style tiles. A style tile is a single page that organizes which colors to use, which icons are needed, what typography to use, and so on. Once the style tile is done, you similarly create an element collage. This is a collage that gathers various components so you can see them all at once. An element collage lets you check roughly how things will feel before the actual software is finished. By setting the visual direction this way, you work toward completing the design system.

This chapter also explains the process of building a system using the TechCrunch website project the author participated in as an example. I came across a striking quote in this part.

> _Let’s change the phrase “designing in the browser” to “deciding in the browser.” -_[Dan Mall](https://the-pastry-box-project.net/dan-mall/2012-september-12)

In the end, the final output is what's implemented in software. That's why feedback on the design should also happen once it has been implemented. If there are problems when you implement it, you revise the design and implement it again. I'll stress it once more: this is an iterative process.

### Ch 5. Maintaining Design Systems

Maintaining is as important as building. The last chapter of the book talks about maintaining design systems. The author advocates _design system first_, the idea that the design system sits above the website and the library, and the team should affect the final product and the library through the design system. The advantage of this structure is that it forces you to update the library in order to update the product. If the product and the library are updated separately, the library update usually gets postponed, and the library gradually becomes useless.

[![](https://atomicdesign.bradfrost.com/images/content/workflow-system-first.png)](https://atomicdesign.bradfrost.com/images/content/workflow-system-first.png)
*Source: [Atomic Design by Brad Frost](https://atomicdesign.bradfrost.com/table-of-contents/)*

I don't think the figure above, excerpted from the book, accurately represents the relationship between the library and the product, so I redrew it as below. As I understand it, the design system is a more general concept, so when you actually build a product, you use the library. If you create a structure like the one below, changes to the design system change the library, and that leads to changes in the product, so the whole system gets updated all at once. That's how you avoid any of the components becoming useless.

[![](image.png)](image.png)

The author says that to build a design system that's easy to maintain, it should satisfy the following. I won't explain all of them, but I'll add my thoughts on just the parts that struck me.

  * Make it official.
  * Make it adaptable.
  * Make it maintainable.
  * Make it cross-disciplinary.
  * Make it approachable.
  * Make it visible.
  * Make it bigger.
  * Make it context-agnostic.
  * Make it contextual.
  * Make it last.

#### Make it adaptable

A design system keeps changing, so it should be made flexible. Being flexible means it should be easy to add new things to the design system and remove things from it. This chapter introduces the decision tree that the web team at Canonical, the company behind Ubuntu, refers to when adding a new component.

> _We thought that it would be good to document the process that a pattern should follow in order to become a Vanilla pattern, so after a little bit of brainstorming, we created a diagram that shows the different steps that should be taken from before submitting a pattern proposal to its full acceptance as a Vanilla pattern. -_[Inayaili de León Persson, Canonical](http://design.canonical.com/2016/07/getting-vanilla-ready-for-v1-the-roadmap/)

[![](https://atomicdesign.bradfrost.com/images/content/pattern-addition-flowchart.png)](https://atomicdesign.bradfrost.com/images/content/pattern-addition-flowchart.png)
*Source: [Atomic Design by Brad Frost](https://atomicdesign.bradfrost.com/table-of-contents/)*

This tree struck me because it gave me a sense of how systematically a design system needs to be managed. With our current in-house design system, decisions to add or remove something were made individually. Since everyone's criteria were different, there were times when people couldn't accept someone else's decision. But if components are added systematically like this, quality can be guaranteed no matter who modifies the design system or when.

#### Clearing technical hurdles

Personally, I think this part is very difficult. What the book talks about and the difficulties I face are a bit different, but let me briefly cover the book's content first. The book says the gap between the library and the application can be narrowed by having both use the same templating language. Templating languages are languages like _[Mustache](https://mustache.github.io/), [Handlebars](https://handlebarsjs.com/), [Underscore](https://underscorejs.org/#template), [Jade](https://github.com/dscape/jade)_ that don't define the content inside, only build the template and define how content will be filled in.

But the gap between the library and the application is relatively easy to bridge because there are many tools for it. The big problem I've been feeling lately is the gap between the design tool and the library. I sometimes wonder whether it would be solved if a design tool like Figma generated code directly, but it's really not that simple a problem. If the design tool and the library were truly connected, modifying the library's code should be reflected in the design tool. And of course the reverse should work too. But as far as I know, no such tool exists. If you can't modify the same design in both the design tool and the code, the designs the two represent can never be the same.

#### Make it cross-disciplinary

This means making it so that all the various people in the company can understand and use it. The book discusses this with the example of a carousel. Say you're changing the carousel on the main page of an online store. Then the business team has to choose the products, copywriters have to revise the UX writing, graphic designers have to create the images, FE developers have to check that the carousel works properly without usability problems, and BE developers have to check that resources load properly. Even a single component involves an enormous number of people. A design system that lets you handle this kind of complex work as simply as possible is a good system.

I really relate to this part, too. Even when trying to fix a really small part, so many parts are involved. UX writing in particular is really hard to manage. I'd like to tokenize all the UX writing so that editing it in one place is reflected in both the design tool and the library, but it's technically difficult. Not only that, in my experience, even gathering UX writing as tokens in one place is a problem, because in that case you don't know the context of where and how the text is placed, so when you actually go to fix the UX writing, you have to work while referring to the actual screens. The number of sources you have to refer to while working increases, and that means the work gets more complicated.

#### Make it approachable

This means everyone should be able to access the design system easily. It goes without saying. Recently our team also deployed our UI library with [Storybook](https://storybook.js.org/), and being able to easily check the current state of the UI library has been a big help for communication.

I'll wrap up my summary of this chapter with the quote I liked most from it.

> _The biggest existential threat to any system is neglect. -_[Alex Schleifer, Airbnb](http://airbnb.design/the-way-we-build/)

## Case Study: KRDS

Not long after reading this, I heard that version 1.0 of the [Korea Government Design System (KRDS, 대한민국 정부 디자인 시스템)](https://www.krds.go.kr/) had come out. When I went in and looked around, I felt it was in line with atomic design, and since there were also things I newly learned while looking at it, I wanted to summarize what I learned from KRDS as well. 

### Structure

First, the menu is organized as follows.

[![](image-2.png)](image-2.png)

Looking at the content, under "Components" there are atoms and small molecules. The molecules included here seemed to be ones that are too small or too generic to bother classifying at a higher level. For example, a [modal](https://www.krds.go.kr/html/site/component/component_04_05.html) is composed of [buttons](https://www.krds.go.kr/html/site/component/component_05_02.html) and other text, yet it sits under Components at the same level as the button. "Basic Patterns" contains things that correspond to organisms, and I think "Service Patterns" contains things that correspond to templates.

To be honest, I don't think it's divided into the same levels as atomic design, and I also think there's room for debate about whether the patterns and components within each level are all at an equivalent level. Personally, I think it might be better if the atom-like items and the molecule-like items under "Components" were split out separately. But what I newly learned is "Service Patterns." As the name suggests, it's a collection of patterns frequently used at the service level, such as search and login. It seems to do a good job of turning things that repeat at a fairly concrete level into patterns. I wonder if this is the role of the template that atomic design talks about. In our design system, I hadn't thought of raising the level this high, but it seems like a quite useful approach.

### Design Tokens

Another thing I learned from KRDS is about design tokens. I got some sense of how to structure design tokens and how to name them. Design tokens are exactly what atomic design doesn't talk about. Probably it's because the concept wasn't widespread when that book was written. But as far as I know, it's an indispensable concept in design systems these days. If you're curious about design tokens, I think just reading [KRDS's design token documentation](https://www.krds.go.kr/html/site/style/style_07.html) will be a big help. I think it's well written.

Design tokens are divided into three levels in total: primitive, semantic, and component. And each references the tokens below it. 

[![](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_01.png)](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_01.png)
*Source: [KRDS - Design Tokens](https://www.krds.go.kr/html/site/style/style_07.html)*

Primitive tokens are the token level that defines basic properties, and they aren't used directly. They define color, typography, numeric values, and so on. Our design system subdivides numeric values further, creating categories like spacing and width-and-height.

[![](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_02.png)](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_02.png)
*Source: [KRDS - Design Tokens](https://www.krds.go.kr/html/site/style/style_07.html)*

What I newly learned from KRDS are semantic tokens and component tokens. Semantic tokens are tokens that carry context. Component tokens are tokens used in components. 

[![](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_03.png)](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_03.png) [![](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_04.png)](https://www.krds.go.kr/resources/img/guide/contents/style/token_level_04.png)
*Source: [KRDS - Design Tokens](https://www.krds.go.kr/html/site/style/style_07.html)*

What's interesting is that semantic tokens are used only in the design tool and component tokens are used only in code. KRDS explains this as being "to maximize efficiency and enable consistent management by separating the roles of the design tool and code," and my interpretation is as follows. Separating them this way seems good because it lets you split the task of creating design tokens and the implementation task more cleanly. At the design token creation stage, you define all the tokens a component needs at once, and at the implementation stage you just take the tokens starting with that component's name and use them as-is. It seems this would simplify the process of checking detailed style definitions during implementation. For example, the button component only needs to use tokens starting with button, and since the token names make it clear which part to define and how, there seems to be no need to check the design tool again.

What I think is really important is token naming. Personally, I think naming tokens is very hard. KRDS's token naming rules are as follows.

  * Semantic tokens: {namespace}-{theme}-{category}-{component}-{type}-{modifier}
  * Component tokens: --{namespace}-{component}-{theme}-{type}-{modifier}

Each element is explained in detail in [KRDS's naming principles](https://www.krds.go.kr/html/site/utility/utility_03.html). I think it's a good reference.

[![](https://www.krds.go.kr/resources/img/guide/contents/utility/naming_token_05.png)](https://www.krds.go.kr/resources/img/guide/contents/utility/naming_token_05.png)
*Source: [KRDS - Naming Principles](https://www.krds.go.kr/html/site/utility/utility_03.html)*

## Design Systems Are Hard

When I first joined the company, I was the only member of the software team, and I wanted to build a design system from then on. In a way, I was building it bit by bit. There are still many shortcomings, but a design system does exist now. I'm not building a design system because I want to even though we don't need one; I'm building it because we really need it. 

While building the design system, I often think about how hard it is. The biggest difficulty we're currently facing is the gap between the design tool (Figma) and code. The core of the problem is that the two can't represent the same concept (components) in the same way, and you can't modify both through a single method. Explaining this in detail would take a whole post, so I'll write it up if I get the chance. Beyond that, everything from structuring the design system to how to compose atoms, molecules, and organisms is complicated. Even if you set up a structure at the beginning, a point comes over time when that structure is no longer valid. And every time that point comes, you have to change the structure appropriately, which isn't easy with limited resources. 

Reading the Atomic Design book and looking through KRDS has given me a bit of a sense of how we should revise our design system. Based on this, I should redesign the system.
