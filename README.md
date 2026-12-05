# se-lab1-Garcia-A

## About me

- **Name:** Aahron Jamez C. Garcia
- **Section:** 9413-ay225
- **Course Goal:** My goal for this course is to gain practical knowledge about software engineering, from writing clean and testable code to using Git workflows and working well on real team projects.

## Project idea

I want to build a simple group task and deadline tracker web app for college students. It helps student project teams split up assignments, see who owns each task, and catch overdue items before submission day.

## Setup

```text
git version 2.52.0.windows.1
Python 3.14.2
1.149.0
fd90a6deb021003d28f232fd2199a70348aa3d28
x64
```

## Reflection

1. **What did the AI get right, and what did it get wrong or leave out?**
   The AI wrote a working formula using `sum(grades) / len(grades)` that passed normal and single-item grade lists right away. It also set up the repository files and test structure cleanly. What it left out was the empty-list check, so passing `[]` caused a `ZeroDivisionError` instead of returning `0` as the lab required.

2. **Why should you write tests before trusting AI-generated code?**
   AI output often looks right at a quick glance, even when edge cases are broken. Writing your own tests first forces you to check the code against the actual rules you need, like handling an empty list. If a test fails, you catch the bug on your own machine before submitting or pushing broken work.

3. **Why does it matter that your commits show your real name and email?**
   Commit history links every change in a repository back to the person who made it, which is how instructors and teammates track contributions. Matching your Git email to your GitHub account also attaches those commits to your actual profile. In a team project, clear author info makes it easy to see who worked on which file when something breaks or needs review.
