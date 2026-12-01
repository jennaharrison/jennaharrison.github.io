---
layout: essay
type: essay
title: "Design Patterns Are Like Recipes"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - ICS 314
  - Software Engineering
---

### What is a Design Pattern in Software Engineering?

A design pattern is a reusable solution to common software engineering problems. Instead of an engineer going in and fixing a problem from scratch, they can use design patterns to fix the problem and build off it to be more specific to their situation. If you've ever heard the term "If it ain't broke, don't fix it," design patterns are like that. Why try to solve a problem that has already been fixed on your own? Design patterns can also help other developers. They make your code more organized and easy to read. As projects get larger, they become harder to maintain. Using design patterns can help with that.

## A Design Pattern is Kind of Like a Recipe

<img class="img-fluid" src="../img/recipe2.jpg" style="width: 50%;">

### Following a Recipe is Easier Than Starting From Scratch

Think about the last time you wanted to make chocolate chip cookies. Chances are you will follow a recipe. Why put in all the effort to make them from memory when you can follow a written guide, right? You know that the recipe works, you know it tastes good, so why risk making something that tastes bad?

This is exactly how design patterns work. Recipes provide you with a structure. They tell you how to make the cookies. A design pattern provides a general solution to a common problem. Both of these things are not the end-all be-all, either. If the recipe calls for milk chocolate, but you want dark chocolate, nothing is stopping you from making that change. Same with design patterns. If a solution has been provided that doesn't exactly fit your problem, nothing is stopping you from tweaking it. It's a lot easier to tweak a recipe than to make one from scratch.

### Different Kinds of Recipes

Okay, so let's say you don't want to make chocolate chip cookies anymore. You want to make pancakes. Lucky for you, there is also a recipe for you to follow to make pancakes! With design patterns, there are so many different solutions to many different problems. If you find one that doesn't relate to you, go back and find one that does! 

In software engineering, design patterns are generally divided into three categories: creational, structural, and behavioral. Creational patterns focus on how objects are created. Structural patterns focus on how different parts of a program are organized and connected, and behavioral patterns focus on how different parts of a program communicate and interact with each other.

You can think of these categories as different types of recipes. Creational patterns are like recipes that explain how to prepare something from individual ingredients. Structural patterns are like instructions for arranging those ingredients and combining them into a finished dish. Behavioral patterns are like instructions for how different parts of the cooking process work together. Each category has a different purpose, but they all help developers solve problems without having to start from scratch.

## How Have I Used Design Patterns in my Own Code?

Now that we have talked about recipes and how they relate to design patterns, let's look at something I have actually built. For my final project in ICS 314, I helped develop an application called Class Detective. Class Detective is a web application designed to help University of Hawaii students determine whether they meet the prerequisites for courses they want to take. Students can upload their transcripts, search for available courses, and check their eligibility based on their academic history.

When I first started building Class Detective, I quickly realized that there were a lot of different things the application needed to do. It had to retrieve course information, process student transcripts, interpret prerequisite requirements, and determine whether students were eligible to enroll. Trying to put all of this functionality into one place would have made the application difficult to manage. Instead, I used different approaches to organize my code.

### Custom Hooks

One example is the custom React hook pattern. In Class Detective, I created a custom hook called `useCourses` to manage course-related functionality. Instead of putting all the code for retrieving and managing course information directly into my main page component, I moved that functionality into its own hook.

This is similar to having a recipe that you can reuse whenever you want to make a dish. Instead of writing out all the instructions every time, you can refer to the same recipe. Similarly, `useCourses` keeps course-related functionality separate from the components that display the information. This makes the code easier to organize and maintain, and allows me to reuse that functionality wherever it is needed.

### Separation of Concerns

Another approach I used was separation of concerns. In cooking, you might organize your ingredients before actually preparing the meal. Each task has its own purpose, and keeping everything organized makes the process easier.

I applied a similar idea when developing Class Detective by separating the prerequisite parser from the eligibility checker. The prerequisite parser is responsible for interpreting course prerequisite descriptions and breaking it down into a structure the application can understand. The eligibility checker then takes that information and compares it against the student's transcript to determine whether the student meets the requirements.

Keeping these responsibilities separate means that I can make changes to how prerequisites are interpreted without necessarily having to change how eligibility is calculated. Each part handles a specific task instead of having one piece of code responsible for everything.

### What Did I Learn From This?

Working on Class Detective helped me understand that design patterns and software design have practical applications that become much more important when building larger projects. It can be tempting to put everything into one component just to get an application working, but that approach can create problems and become confusing as more features are added.

Just like cooking, having a good recipe and keeping your ingredients organized makes the entire process easier. Developers do not need to reinvent the wheel every time they encounter a familiar problem. They can use established patterns as a starting point, adapt them to their needs, and build something of their own. Ultimately, writing code that works is not the entire project. Writing code that is organized, reusable, and easy to maintain is just as important.

## AI Use

I used AI while writing to help me fix my grammar and to proofread.
