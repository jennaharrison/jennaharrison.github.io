---
layout: project
type: project
image: img/class-detective/class-detective3.png
title: "Class Detective"
date: 2026
published: true
labels:
  - ICS 314
  - Web Development
  - UH Manoa
  - Software Engineering
summary: "Class Detective is a web application that helps University of Hawaii students determine their eligibility for courses by comparing their academic transcripts against course prerequisites. It provides course browsing, detailed course information, and eligibility results to make academic planning and registration easier."
---

## Project Overview

Class Detective is a web application I helped develop for my Software Engineering class (ICS314) to help University of Hawaii students determine whether they meet the prerequisites for courses they are interested in taking. Students can browse available courses, search and filter by different criteria, view detailed course information, and check their eligibility using their academic transcripts. The application compares a student's completed coursework against the prerequisites of a selected course and helps identify which requirements they have already fulfilled and which ones they still need. The goal is to make course planning easier and help students make more informed decisions when registering for classes.

<img class="img-fluid" src="../img/class-detective/class-detective2.png" style="width: 75%;">

## My Contributions

For this project, I contributed to both the frontend and backend development. I worked on improving the course search interface, adding filters for things like meeting days, times, instructors, and course credits, and integrating course information from the University of Hawaii's course availability system. I also developed the prerequisite parser and eligibility checker, which interpret course requirements and compare them against a student's transcript. In addition, I worked on setting up the PostgreSQL database and connecting it to the application so that student accounts, transcripts, and saved courses could be supported.

## Challenges and What I Learned

One of the more challenging parts of this project was figuring out how to interpret prerequisites, since they can be written in many different formats and contain combinations of requirements. I had to account for things like alternative prerequisites, minimum grades, consent requirements, and corequisites. Working through these challenges helped me become more comfortable with debugging, breaking complicated problems into smaller pieces, and writing code that could handle different situations.

Through developing Class Detective, I gained experience working with a full web application stack, including Next.js, React, TypeScript, CSS, Prisma, PostgreSQL, and Vercel. More importantly, I learned that software engineering involves much more than simply writing code. It requires planning, testing, maintaining existing features, solving unexpected problems, and continuously improving an application as new requirements come up. This project gave me a better understanding of the development process and the experience of taking an idea and turning it into a working application.

## Technologies Used

- Next.js
- React
- TypeScript
- CSS
- Prisma
- PostgreSQL

## Screenshots

### Course Search Page
<img class="img-fluid" src="../img/class-detective/course-search.png" style="width: 75%;">

### Course Details Page
<img class="img-fluid" src="../img/class-detective/course-details.png" style="width: 75%;">

### Course Filters
<img class="img-fluid" src="../img/class-detective/course-filters.png" style="width: 75%;">

### Project Homepage
[Class Detective Github Homepage](https://class-detective.github.io/)

