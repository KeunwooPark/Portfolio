---
layout: blog_post
lang: en
title: "Anti-Intuitive Design"
permalink: /blog/anti-intuitive-design/en.html
publish_date: 2025-07-26
excerpt: "Starting from Casey Muratori's critique of OOP, I lay out my thoughts on how intuitive system design isn't always the best, and how there are cases where anti-intuitive design is needed."
---
Recently I watched the video [Casey Muratori – The Big OOPs: Anatomy of a Thirty-five-year Mistake](https://youtu.be/wo84LFzx5nI?si=9t7BqqeWSF-xV9Fj) online. I enjoyed it quite a bit, and I want to write down some thoughts that grew out of it. What I took away from the video is that intuitive system design isn't always good. In other words, **there are cases where anti-intuitive design is needed.**

[Casey Muratori – The Big OOPs: Anatomy of a Thirty-five-year Mistake](https://youtu.be/wo84LFzx5nI?si=9t7BqqeWSF-xV9Fj)

To summarize Muratori's video: 

> Modern Object-Oriented Programming (OOP) emphasizes the pattern of compile time encapsulation that matches domain model, but this pattern has limitations, and it wasn't what OOP proposed in its early days.

Compile time encapsulation that matches domain model, simply put, refers to a class inheritance structure that carries the domain model over as-is. The simplest example is shapes. In textbook examples, you create a top-level class called Shape and then create subclasses such as Square, Circle, and Rectangle that inherit from it. When you build an inheritance structure like this, [encapsulation](https://blog.itcode.dev/posts/2021/08/08/encapulation) of the data happens at compile time. And that encapsulation matches the domain model.

But there's no need for encapsulation to match the domain model. An alternative structure is the [Entity Component System (ECS)](https://en.wikipedia.org/wiki/Entity_component_system). In this approach, you make classes out of the elements that are independent of each other across the whole system, and then compose them to create components.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/23/ECS_Simple_Layout.svg/1920px-ECS_Simple_Layout.svg.png)
*Source: [Wikipedia - Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system)*

Encapsulating in a way that matches the domain model is like encapsulating at the component level in the image above, whereas the ECS structure is like encapsulating at the entity level.

The advantage of ECS is that you can manipulate whatever entities you want without constraints. Let's go back to the shape example. If you implement it to match the domain model, you could implement it like this.
    
    
    // Architecture 1
    
    abstract class Shape {
      protected x: number;
      protected y: number;
    
      constructor(x: number, y:number) {
        this.x = x;
        this.y = y;
      }
    
      abstract area(): number;
    }
    
    class Circle extends Shape {
      private r: number;
     
      constructor(x: number, y: number, r: number) {
        super(x, y);
        this.r = r;
      }
    
      area() {
        return 3.14 * this.r * this.r;
      }
    }
    
    class Rectangle extends Shape {
      private w: number;
      private h: number;
     
      constructor(x: number, y: number, w: number, h: number) {
        super(x, y);
        this.w = w;
        this.h = h;
      }
    
      area() {
        return this.w * this.h;
      }
    }

Now suppose you want to implement a constraint that the Circle's radius and the Rectangle's width are always the same. Then whenever the size of either the Circle or the Rectangle changes, we have to keep changing the size of the other object. Or suppose you want to create a constraint that makes the centers of the two shapes the same. The same problem comes up. You'd probably need yet another object for this.

On the other hand, suppose you create entity objects called Point and Value. Then you can implement the constraint quite simply by having the two entities share a single Point or Value object. You just have the Circle and the Rectangle hold the Point or Value that the constraint applies to.
    
    
    // Architecture 2
    
    class Value {
      private v: number;
    
      constructor(value: number) {
        this.v = value;
      }
    
      get() {return v;}
      set(value) {this.v = value;}
    }
    
    class Point {
      private x: number;
      private y: number;
    
      constructor(x: number, y:number) {
        this.x = x;
        this.y = y;
      }
    
      set(x: number, y:number) {
        this.x = x;
        this.y = y;
      }
    }
    
    abstract class Shape {
      protected center: Point;
      constructor(p: Point) {
        this.center = p;
      }
    
      abstract area(): number;
    }
    
    class Circle extends Shape {
      private r: Value;
     
      constructor(c: Point, r: Value) {
        super(c);
        this.r = r;
      }
    
      area() {
        return 3.14 * this.r.get() * this.r.get();
      }
    }
    
    class Rectangle extends Shape {
      private w: Value;
      private h: Value;
     
      constructor(c: Point, w: Value, h: Value) {
        super(c);
        this.w = w;
        this.h = h;
      }
    
      area() {
        return this.w.get() * this.h.get();
      }
    }

This latter structure feels unintuitive compared to the former. The reason is that when we perceive the real world, we perceive individual objects as independent, and we rarely think that they could share properties. But there are cases where this kind of unintuitive approach is more useful. For reference, Muratori goes so far as to say that you don't even need Circle and Rectangle classes in the first place, and that it's better to use [Discriminated Unions](https://radlohead.gitbook.io/typescript-deep-dive/type-system/discriminated-unions). Something like this:
    
    
    // Architecture 3
    
    interface Value {
      v: number;
    }
    
    interface Point {
      x: number;
      y: number;
    }
    
    interface Circle {
      kind: "circle";
      center: Point;
      radius: Value;
    }
    
    interface Rectangle {
      kind: "rectangle";
      center: Point;
      width: Value;
      height: Value;
    }
    
    type Shape = Circle | Rectangle;
    
    function area(s: Shape) {
      if (s.kind === "rectangle") {
        return s.width.v * s.height.v;
      }
      else {
        return 3.14 * s.radius.v * s.radius.v;
      }
    }

Implementing it the third way does have the drawback that the area function grows as the number of shapes increases, but the second approach also has the problem that the number of classes gets too large. And even if the function grows, if you implement a separate function for computing each shape's area, managing the code itself may not be difficult. The core point of this story is that designing objects to match the domain model is not necessarily the right answer.

In the video, Muratori traces the history of OOP to find the origin of why the OOP pattern that follows the domain model became so prevalent, and he goes all the way back to [Ivan Sutherland's Sketchpad](https://youtu.be/6orsmFndx_o?feature=shared). I won't summarize the history of OOP here, but it's very interesting, so I recommend watching Muratori's video yourself. I knew about the Sketchpad research because it's so famous in HCI, but I had no idea how its software was structured. And I especially didn't know what it meant from an OOP perspective. If you look at Sketchpad's data structure, it has the concept of a class, but it's implemented in a way similar to a discriminated union.

[Ivan Sutherland's Sketchpad video](https://youtu.be/6orsmFndx_o?feature=shared)

But as soon as I saw Sketchpad in Muratori's video, I thought of the [Object Oriented Drawing](https://youtu.be/WgzdFoXLX9c?si=McK7izqXa7pleOpz) (OOD) research. I was quite surprised when I first saw this research at a conference. At the time, it struck me as quite innovative.

[Object Oriented Drawing video](https://youtu.be/WgzdFoXLX9c?si=McK7izqXa7pleOpz)

When I saw the OOD research back then, I focused only on the touch interaction. The research itself also focuses its presentation on a drawing interface that's well suited to touch interaction. But after watching Muratori's talk, I realized that OOD was able to create an interface well suited to touch interaction because it has an ECS structure. The traditional form-filling style of interface may be suitable for a structure that follows the domain model, but it doesn't seem like a good fit for ECS. OOD is a case of an ECS-based drawing interface designed well for a touch environment. OOD's interaction feels intuitive, but conceptually it's actually very different from real drawing. Directly manipulating and connecting properties is a concept that doesn't exist at all in reality. The interaction is intuitive, but the concept is anti-intuitive.

Sutherland also said that drawing with a computer is completely different from actual drawing. When you actually draw, it's impossible to move the position of a line or shape. You have to erase and redraw it, but on a computer you don't need to. From this perspective, the act of moving a line's position could, in a way, be unintuitive. Erasing and redrawing is closer to reality and more intuitive.

I learned that there are times when you shouldn't fall into the trap of intuitiveness and should design anti-intuitively. ECS is an anti-intuitive structure. OOD and Sketchpad are also anti-intuitive. But they're useful. Sometimes the anti-intuitive approach can be more useful. Thinking about it this way, you can see how dangerous it can be to use intuitiveness as the criterion when designing systems or interactions. I too sometimes choose based on how intuitive something is when architecting a system or designing an interaction, and from now on I should be careful not to. 

Finally, this perspective also applies to the natural-language chat interfaces that have become popular recently with the rise of AI. Many people seem to think chat interfaces are good because they're intuitive. There are certainly times when a natural-language interface is good, but if so, it's because of some other reason, not because of its intuitiveness. Conversely, if you think you should choose a natural-language interface because it's intuitive, that's likely to lead to inefficient interaction.
