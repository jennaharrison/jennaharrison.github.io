---
layout: essay
type: essay
title: "Software Engineering Is More Than Just Writing Code"
# All dates must be YYYY-MM-DD format!
date: 2026-12-16
published: true
labels:
  - ICS 314
  - Software Engineering
  - Reflection
---

Before taking ICS 314, I mostly thought software engineering was about knowing how to program and being able to turn an idea into a working application. Of course I knew that larger projects involved planning and teamwork, but I didn't fully understand how much those things affected the development process and how much of that was considered software engineering. In ICS 314, I worked on a project called Class Detective. This was a site used to help students find what classes they're eligible to take by just uploading their transcript. Working on Class Detective helped me realize that writing code is only one part of software engineering. There is also a lot of work involved in organizing a project, communicating with teammates, managing changes, and making sure the code is easy to maintain. Three topics that stood out to me were Agile Project Management, Configuration Management, and Design Patterns.

## Agile Project Management

Agile Project Management is an approach to software development where a large project is divided into smaller tasks that can be completed over time. Instead of trying to build everything at once, developers work on individual features, review their progress, and make adjustments as needed. This makes it easier to manage a project, especially when requirements change or unexpected problems come up.

I saw the importance of this while working on Class Detective with my group. At the beginning, there were so many things we wanted the application to do that it would have been difficult to keep track of everything without some organization. We used GitHub Issues and milestones to break the project into smaller tasks. For example, instead of having one general task to build the course search feature, we could separate the work into smaller issues involving course data, search filters, and the user interface.

I also learned that working in a group requires more communication than I initially expected. Just because everyone has their own task does not mean the pieces will automatically work together. There were times when I would make changes to one part of the application without realizing that someone else was working on something related. This meant that my change could potentially break whatever they were doing. Using issues, branches, and pull requests helped us keep track of our work and review changes before adding them to the main project.

I think Agile Project Management is useful because it gives developers a way to stay organized without having to plan every single detail of a project in advance. It can be used for much more than web applications, including mobile apps, video games, and larger software systems. Any project with multiple features, developers, or changing requirements can benefit from breaking the work into smaller pieces.

## Configuration Management

Configuration Management is the process of tracking and organizing changes to a project. It helps developers manage different versions of their code, dependencies, and project settings so that everyone can work with a consistent version of the software.

Before working on Class Detective, I understood the basic idea of Git, but I did not realize how important version control would become when working with other people. Our group used GitHub to manage the project, and I regularly created branches for my changes before merging them back into the main branch. This allowed me to work on features without immediately affecting everyone else's code. I even created a rule that in order for a pull request to be approved, it had to be reviewed by at least one other person.

One thing I definitely became more familiar with was merge conflicts. There were times when I pulled the latest changes from the repository and discovered that someone else had modified the same file I was working on. I had to go through the conflicting sections and figure out which changes to keep or how to combine them. At first, merge conflicts were frustrating because it was not always obvious what had happened. However, they helped me understand why it is important to communicate with teammates and check what has changed before merging code.

I also learned that configuration management involves more than just Git. Class Detective uses several technologies and dependencies, so keeping the project setup consistent is important. For example, developers need to make sure they have all the correct settings for the application to run properly. This becomes especially important when someone new joins a project or when the application is being deployed to a different environment.

Configuration Management is useful in almost every area of software development. A company developing software for different operating systems, for example, needs to keep track of the configurations required for each environment. Without a way to manage changes and settings, it would be much harder to work together, reproduce problems, or maintain different versions of a program.

## Design Patterns

Design Patterns are reusable approaches to solve common problems in software development. They are not necessarily pieces of code that developers can copy and paste. Instead, they provide general ideas for how to structure a solution. I like thinking of design patterns as recipes. A recipe gives you a starting point and explains how to put things together, but you can still adjust it depending on what you are trying to make.

While working on Class Detective, I started to understand why separating different responsibilities in a program is so important. Our application has several different parts, including displaying courses, checking course eligibility, and parsing prerequisite descriptions. Keeping these responsibilities separate makes it easier to work on one part without accidentally breaking another.

For example, the prerequisite parser was one of the more complicated parts of our project. It needed to interpret different prerequisite formats, including AND and OR requirements, nested parentheses, and consent requirements. As I worked on this feature, I realized that putting all of the logic in one place would make it extremely difficult to understand and update. Separating the parsing logic from the eligibility-checking logic made the code more manageable. It also made it easier to test each part and track down problems when the results were incorrect.

This changed how I think about writing code. Before, I was mostly focused on getting a feature to work. Now, I also think about whether the code is organized in a way that will make sense when I come back to it later. I have learned that something can work correctly and still be poorly designed if it is difficult to understand or update.

Design patterns are useful beyond web development, too. They can help organize code in video games, mobile applications, desktop programs, and large systems. The specific problems might be different, but developers often run into similar challenges when trying to organize complicated code and make it easier to maintain.

## Conclusion

Overall, ICS 314 changed the way I think about software engineering. I used to focus mostly on the programming itself, but working on Class Detective showed me how much planning, communication, and organization go into building an application. Agile Project Management helped me understand how to break a large project into manageable tasks and work with a team. Configuration Management showed me why tracking changes and coordinating code is so important, especially when multiple people are working on the same files. Design Patterns helped me think more carefully about how I structure my code instead of only focusing on whether it works.

I think the biggest thing I learned is that getting a program to work is not the same as building good software. A feature might work when I first write it, but that does not mean it will be easy for someone else to understand or for me to change later. These concepts helped me look beyond the code itself and think about the entire development process. I know I will continue using these ideas in future projects, especially when working with other developers.

## AI Usage

I used AI to help me rearrange my thoughts for this essay and correct my grammar.
