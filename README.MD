# 90-Day Python DSA and Data Science Roadmap

A complete guide to transform Python basics into interview-ready DSA skills and foundational Data Science capabilities. This roadmap is designed for someone who knows the basics of Python (variables, loops, functions) but has no data structures knowledge yet.

---

## Table of Contents

1. [Why This Roadmap Works](#why-this-roadmap-works)
2. [What You Will Achieve](#what-you-will-achieve)
3. [The Philosophy Behind This Plan](#the-philosophy-behind-this-plan)
4. [Phase 1: Foundation Building (Weeks 1-4)](#phase-1-foundation-building-weeks-1-4)
5. [Phase 2: Pattern Building (Weeks 5-8)](#phase-2-pattern-building-weeks-5-8)
6. [Phase 3: Advanced Patterns and Interview Prep (Weeks 9-12)](#phase-3-advanced-patterns-and-interview-prep-weeks-9-12)
7. [Resource Library](#resource-library)
8. [Practice Platforms and Problem Lists](#practice-platforms-and-problem-lists)
9. [Daily Schedule Templates](#daily-schedule-templates)
10. [Content Creation Calendar](#content-creation-calendar)
11. [Progress Tracking and Milestones](#progress-tracking-and-milestones)
12. [Tools and Communities](#tools-and-communities)
13. [Common Mistakes to Avoid](#common-mistakes-to-avoid)
14. [Burnout Prevention](#burnout-prevention)
15. [Final Words](#final-words)

---

## Why This Roadmap Works

This plan does something different. Instead of treating DSA and Data Science as separate journeys, we learn them together. There is a reason for this. When you learn hash maps in DSA, you will notice that pandas DataFrames work the same way. Both use key-value lookups. When you work with arrays in LeetCode, you will find the same logic in NumPy operations. Learning them side by side makes both concepts stick better.

The daily commitment is 1 to 2 hours. That is it. No marathon sessions. No weekend burnouts. The research is clear on this: solving 1 to 2 problems daily for 90 days beats trying to cram 10 problems in one weekend. Consistency wins every single time.

This roadmap uses the Grind 75 problem set for beginners because it starts easy and gets harder gradually. Later, we move to NeetCode 150 for complete interview coverage. For Data Science, Kaggle micro-courses are the foundation because each one takes only 3 to 4 hours and you can do them directly in your browser.

---

## What You Will Achieve

By Day 30:
- 40 to 50 LeetCode problems solved
- NumPy and Pandas basics complete
- First data cleaning project done
- 30-day GitHub commit streak

By Day 60:
- 100 to 120 problems total
- Matplotlib and Seaborn proficiency
- 2 to 3 portfolio projects complete
- First Kaggle competition submission

By Day 90:
- 150 to 200 problems solved
- 3 to 5 quality portfolio projects
- Interview-ready DSA skills
- Full ML pipeline experience
- Ability to solve 2 Medium problems in 45 minutes under pressure

---

## The Philosophy Behind This Plan

There are three principles that guide everything in this roadmap.

First, pattern recognition matters more than memorization. The goal is not to remember solutions. The goal is to see a problem and immediately know which pattern applies. Is this a two-pointer problem? Sliding window? Binary search on the answer space? Once you recognize the pattern, the solution becomes straightforward.

Second, quality beats quantity. Fifty problems that you truly understand will serve you better than 200 problems you solved by looking at solutions. If you cannot solve a problem again after one week without hints, you did not actually learn it.

Third, building in public creates accountability. Posting on LinkedIn every few days, writing weekly blogs, and maintaining a GitHub streak are not about showing off. They create external accountability that keeps you going when motivation fades.

---

## Phase 1: Foundation Building (Weeks 1-4)

This phase is about building a strong base. We focus almost entirely on Easy problems while learning the fundamental data structures and getting comfortable with NumPy and Pandas.

### Week 1: Python DSA Fundamentals and NumPy Basics

The first week is about understanding how to think about problem complexity and getting comfortable with arrays.

| Day | DSA Focus (45 minutes) | Data Science (30 minutes) | Practice Target |
|-----|------------------------|---------------------------|-----------------|
| 1-2 | Big O Notation and Arrays introduction | Start Kaggle Python course | 2 Easy problems |
| 3-4 | Array operations and Two-pointer introduction | NumPy arrays and indexing | 3 Easy problems |
| 5-6 | Array prefix sums | NumPy operations | 3 Easy problems |
| 7 | Review and consolidate everything | NumPy practice exercises | Review all solutions |

What to watch this week:
- NeetCode's DSA for Beginners playlist introduction
- Any Big O explanation video (Abdul Bari has excellent ones)

What to complete this week:
- Kaggle Python micro-course (takes about 5 hours total)
- Start Grind 75 with: Two Sum, Valid Parentheses, Merge Two Sorted Lists

The most important thing this week is to not rush. If Big O notation feels confusing, spend an extra day on it. This foundation matters.

### Week 2: Strings and NumPy Completion

Now we move to string manipulation while finishing up NumPy fundamentals.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | String manipulation basics | NumPy broadcasting | 3 Easy problems |
| 3-4 | String patterns like anagrams and palindromes | NumPy statistical operations | 3 Easy problems |
| 5-6 | Sliding window introduction | Complete NumPy course | 3 Easy problems |
| 7 | Review Week 1 and 2 | NumPy mini-project | Solve 2 problems you previously failed |

Target problems for this week:
- Valid Anagram
- Longest Common Prefix
- Valid Palindrome
- Best Time to Buy and Sell Stock

By the end of this week, you should feel comfortable creating NumPy arrays, doing basic operations, and solving simple string problems on LeetCode.

### Week 3: Hash Maps and Pandas Fundamentals

This is where things get interesting. Hash maps are one of the most important data structures for interviews, and they directly connect to how pandas works.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Hash table operations and collision handling | Pandas Series and DataFrames | 3 Easy problems |
| 3-4 | Two-sum variations and frequency counting | Pandas indexing and selection | 3 Easy or Medium |
| 5-6 | Anagram groupings and set operations | Pandas filtering and boolean masks | 3 Easy or Medium |
| 7 | Hash map pattern review | Pandas practice exercises | Review weak areas |

Here is the connection to remember: A hash map stores key-value pairs and lets you look up values instantly by their key. A pandas DataFrame does the same thing. The index is the key, the row is the value. When you understand one deeply, the other makes more sense.

### Week 4: Recursion Basics and Pandas Data Cleaning

Recursion is where many people struggle. Take it slow this week.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Recursion fundamentals and call stack | Handling missing data with fillna and dropna | 3 Easy problems |
| 3-4 | Recursive patterns like factorial and fibonacci | Data type conversions | 2 Easy and 1 Medium |
| 5-6 | Backtracking introduction | Merge, concat, and join operations | 2 Easy and 1 Medium |
| 7 | Recursion visualization practice | First data cleaning project | Consolidation day |

For recursion, the key is to trust the process. Write out the base case. Write out the recursive case. Trust that the function will handle the smaller subproblems. Draw out the call stack on paper if you need to.

### Month 1 Checkpoint

Before moving to Phase 2, make sure you have:
- Solved 40 to 50 problems (about 35 Easy and 10 to 15 Medium)
- Completed NumPy and Pandas basics
- Finished at least one data cleaning mini-project
- Completed Kaggle Python and Pandas courses
- Posted at least 10 times on LinkedIn
- Written at least 2 blog posts
- Maintained a 30-day GitHub commit streak

If you are behind on problems, that is okay. The understanding matters more than the count. But if you are significantly behind on everything, consider whether you need to adjust your daily time commitment.

---

## Phase 2: Pattern Building (Weeks 5-8)

Now we transition from pure Easy problems to a mix. The ratio becomes roughly 60 percent Easy and 40 percent Medium. This is also where we build real Data Science projects.

### Week 5: Linked Lists and Advanced Pandas

Linked lists feel strange at first because you cannot just access any element by index. But they teach you to think about pointers and references, which matters for many other problems.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Singly linked list operations | GroupBy operations | 2 Medium problems |
| 3-4 | Fast and slow pointer technique | Aggregations and pivot tables | 2 Medium problems |
| 5-6 | Linked list reversal and cycle detection | Apply, map, and transform functions | 2 Medium problems |
| 7 | Floyd's algorithm deep dive | Complete Kaggle Pandas course | Review day |

Critical problems to master this week:
- Reverse Linked List
- Linked List Cycle
- Merge Two Sorted Lists
- Remove Nth Node From End of List

The fast and slow pointer technique is especially important. It shows up in many problems beyond just linked lists.

### Week 6: Stacks and Queues with Data Visualization

Stacks and queues are simpler than linked lists, but they enable solving many interesting problems.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Stack operations and LIFO principle | Matplotlib basics and line plots | 2 to 3 problems |
| 3-4 | Monotonic stack patterns | Bar charts and histograms | 2 to 3 problems |
| 5-6 | Queue implementation and BFS preview | Seaborn statistical plots | 2 to 3 problems |
| 7 | Valid parentheses variations | Visualization project | Pattern review |

By the end of this week, you should be able to create publication-ready visualizations and solve any parentheses-matching problem confidently.

### Week 7: Binary Search and EDA Project

Binary search seems simple but has surprising depth. Many problems that do not obviously look like binary search problems can be solved with it.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Binary search fundamentals | Start Titanic EDA project | 2 to 3 Medium |
| 3-4 | Search space problems | Feature exploration | 2 to 3 Medium |
| 5-6 | Binary search on answers | Statistical analysis | 2 to 3 Medium |
| 7 | Rotated array problems | Complete EDA project | Review day |

Essential binary search problems:
- Binary Search (the basic one)
- Search in Rotated Sorted Array
- Find Minimum in Rotated Sorted Array
- Search a 2D Matrix

The Titanic project is your first real Data Science portfolio piece. Take it seriously. Document your thought process. Explain why you made each decision.

### Week 8: Trees Fundamentals and Statistics Review

Trees are everywhere in coding interviews. This week builds the foundation.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Binary tree traversals (inorder, preorder, postorder) | Descriptive statistics | 2 to 3 problems |
| 3-4 | BFS and DFS on trees | Probability distributions | 2 to 3 problems |
| 5-6 | Tree depth and diameter problems | Hypothesis testing basics | 2 to 3 problems |
| 7 | BST operations | StatQuest video review | Consolidation day |

For trees, the key insight is that most problems are either BFS (level by level) or DFS (go deep first). Learn to recognize which approach fits which problem.

### Month 2 Checkpoint

Before Phase 3, you should have:
- 100 to 120 problems total (50 Easy, 50 to 60 Medium, about 10 Hard)
- Matplotlib and Seaborn proficiency
- 2 to 3 portfolio projects complete
- Basic ML understanding
- Kaggle Data Visualization and ML intro courses done
- First Kaggle competition submission (Titanic)
- 25 or more LinkedIn posts
- 5 or more blog posts
- 60-day GitHub streak
- Around 100 LinkedIn connections in tech

---

## Phase 3: Advanced Patterns and Interview Prep (Weeks 9-12)

This is where everything comes together. We tackle the harder topics: graphs and dynamic programming. We also start doing mock interviews and polishing the portfolio.

### Week 9: Graphs Fundamentals and Scikit-learn Introduction

Graphs feel intimidating but they follow predictable patterns once you understand BFS and DFS.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Graph representations and adjacency list | Train and test split, preprocessing | 2 to 3 Medium |
| 3-4 | BFS traversal and shortest path | Linear regression basics | 2 to 3 Medium |
| 5-6 | DFS traversal and connected components | Model evaluation metrics | 2 to 3 Medium |
| 7 | Graph cycle detection | Complete Kaggle ML intro course | Review day |

The most important realization about graphs is that they are just nodes and edges. Once you can represent them (usually as an adjacency list), the traversal patterns from trees apply directly.

### Week 10: Advanced Graphs and Classification ML

Now we go deeper into both graphs and machine learning.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Topological sort | Logistic regression | 2 to 3 Medium or Hard |
| 3-4 | Dijkstra's algorithm | Decision trees and Random Forest | 2 to 3 Medium or Hard |
| 5-6 | Union-Find (Disjoint Set) | Cross-validation | 2 to 3 Medium or Hard |
| 7 | Graph problem review | Start House Prices project | First mock interview |

This week includes your first mock interview. Use Pramp (it is free) and do not skip this. Solving problems alone is different from solving them while explaining your thinking out loud.

### Week 11: Dynamic Programming

DP is the topic that scares most people. But it follows patterns just like everything else.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | DP fundamentals and memoization | Feature engineering | 2 to 3 Medium |
| 3-4 | 1D DP patterns like climbing stairs and house robber | Model tuning | 2 to 3 Medium |
| 5-6 | 2D DP introduction | XGBoost basics | 2 to 3 Medium or Hard |
| 7 | Knapsack variations | Complete Kaggle Intermediate ML | Review day |

Essential DP problems to master:
- Climbing Stairs
- House Robber
- Coin Change
- Longest Increasing Subsequence
- Word Break

The key to DP is to first write the recursive solution, then add memoization, then convert to tabulation if needed. Do not try to jump straight to the optimized solution.

### Week 12: Interview Simulation and Portfolio Polish

The final week is about putting everything together.

| Day | DSA Focus | Data Science | Practice Target |
|-----|-----------|--------------|-----------------|
| 1-2 | Timed problem practice (2 Medium in 45 minutes) | Polish GitHub portfolio | 3 to 4 problems |
| 3-4 | Mock interview on Pramp | Document all projects | 3 to 4 problems |
| 5-6 | Weak area review | Create project READMEs | 3 to 4 problems |
| 7 | Final mock interview | Portfolio review | Celebrate |

By the end of this week, you should be able to walk into a technical interview with confidence.

### Day 90 Final Targets

DSA:
- 150 to 200 problems total
- 60 Easy, 100 Medium, 30 to 40 Hard
- Can solve Medium in 20 to 25 minutes under pressure
- NeetCode 150 or Grind 75 complete
- 5 or more mock interviews completed
- All core patterns mastered: Graphs, DP, Backtracking

Data Science:
- 3 to 5 quality portfolio projects
- Full ML pipeline experience (preprocessing to training to evaluation)
- Intermediate SQL proficiency
- One end-to-end project with clear documentation
- Kaggle Intermediate ML course complete

---

## Resource Library

This section contains every resource you need, organized by category. All of these are free or have free tiers.

### DSA YouTube Channels and Playlists

**NeetCode**

This is the best channel for LeetCode pattern explanations using Python. Created by a former Google engineer, the videos are concise (10 to 15 minutes) with visual explanations. Every problem in the NeetCode 150 has a free solution video.

- Channel: https://www.youtube.com/@NeetCode
- NeetCode 150 Roadmap: https://neetcode.io/roadmap

**Striver (takeUforward)**

The most comprehensive structured curriculum available. The A2Z DSA Sheet has 456 problems organized from absolute basics to advanced, with video explanations for every single one. Thousands of students have landed FAANG offers using this resource.

- Channel: https://www.youtube.com/@takeUforward
- A2Z DSA Sheet: https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2

**Abdul Bari**

Best for algorithm theory and mathematical foundations. With 20 plus years of teaching experience, these whiteboard-style explanations cover an entire semester of algorithms in about 6 hours.

- Algorithms Playlist: https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O

**freeCodeCamp**

Comprehensive long-form courses that are completely free with no ads. Search for "Master Technical Interviews freeCodeCamp" for their 49-hour DSA course, or find the 8-hour Data Structures course by William Fiset.

- Channel: https://www.youtube.com/@freecodecamp

**William Fiset**

Best for graph algorithms. A Google engineer and ACM-ICPC world finalist, his animation-based teaching makes complex algorithms visual and understandable.

- Data Structures Playlist: https://www.youtube.com/playlist?list=PLDV1Zeh2NRsB6SWUrDFW2RmDotAfPbeHu
- GitHub with code: https://github.com/williamfiset/Algorithms

**Aditya Verma**

Best Dynamic Programming series available. Uses a pattern-based approach that covers recursion to memoization to tabulation to space optimization. Available in Hindi and English.

- Search "Aditya Verma DP" on YouTube to find the playlist

### Data Science YouTube Channels

**StatQuest with Josh Starmer**

This channel breaks complex statistics into digestible 10 to 15 minute videos, often with memorable songs. Over 200 videos covering everything from p-values to neural networks.

- Channel: https://www.youtube.com/c/joshstarmer

**Krish Naik**

Practical Data Science tutorials with over 1,100 videos. Real-world project-based content covering Python to deep learning.

- Channel: https://www.youtube.com/c/KrishNaik

**3Blue1Brown**

Stunning animations explaining linear algebra and neural networks visually. The Essence of Linear Algebra playlist is essential for understanding the math behind ML.

- Channel: https://www.youtube.com/c/3blue1brown

**Corey Schafer**

Clear, well-structured Python and Pandas tutorials. Referenced in multiple learning roadmaps as a go-to resource.

- Channel: https://www.youtube.com/c/Coreyms

### Free Courses

**Kaggle Learn Micro-Courses**

These are 100 percent free with certificates upon completion. Hands-on browser-based learning with no setup required.

- URL: https://www.kaggle.com/learn
- Python: 5 hours
- Pandas: 4 hours
- Data Visualization: 4 hours
- Intro to ML: 3 hours
- Intermediate ML: 4 hours
- Feature Engineering: 5 hours
- Intro to SQL: 3 hours
- Advanced SQL: 4 hours

**MIT 6.006 Introduction to Algorithms**

The gold standard algorithms course. Lecture videos, problem sets, and solutions are all free.

- URL: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/
- YouTube Playlist: https://www.youtube.com/playlist?list=PLUl4u3cNGP63EdVPNLG3ToM6LaEUuStEY

**Stanford Algorithms Specialization (Coursera Audit)**

Tim Roughgarden teaches with exceptional clarity. To audit for free, click Enroll, then look for "Audit the course" at the bottom of the popup.

- URL: https://www.coursera.org/specializations/algorithms

**freeCodeCamp Data Analysis Certification**

A 100 percent free certification with 5 required projects that you can add to your portfolio.

- URL: https://www.freecodecamp.org/learn/data-analysis-with-python/

**Scikit-learn MOOC**

Created by the scikit-learn developers themselves. This is the official course from the people who built the library.

- URL: https://inria.github.io/scikit-learn-mooc/
- YouTube Playlist: https://www.youtube.com/playlist?list=PL2okA_2qDJ-m44KooOI7x8tu85wr4ez4f

### Written Resources and Documentation

**Official Documentation**

These should be your primary references:
- Pandas 10 Minutes Guide: https://pandas.pydata.org/docs/user_guide/10min.html
- NumPy for Absolute Beginners: https://numpy.org/doc/stable/user/absolute_beginners.html
- Scikit-learn Tutorial: https://scikit-learn.org/stable/tutorial/basic/tutorial.html

**Tech Interview Handbook**

Includes the Grind 75 customizable problem list, interview tips, and resume templates.

- URL: https://www.techinterviewhandbook.org

**GeeksforGeeks**

Comprehensive articles with code in multiple languages.
- DSA: https://www.geeksforgeeks.org/data-structures/
- Pandas: https://www.geeksforgeeks.org/pandas-tutorial/

**GitHub Repositories Worth Bookmarking**

- Coding Interview University (290K plus stars): https://github.com/jwasham/coding-interview-university
- Python Data Science Handbook: https://github.com/jakevdp/PythonDataScienceHandbook
- Microsoft Data Science for Beginners: https://github.com/microsoft/Data-Science-For-Beginners

---

## Practice Platforms and Problem Lists

### DSA Problem Lists Compared

| List | Problems | Best For | When to Use |
|------|----------|----------|-------------|
| Grind 75 | 75 to 169 | Progressive difficulty, customizable | Weeks 1 to 6 (start here) |
| NeetCode 150 | 150 | Comprehensive interview coverage | Weeks 4 to 12 |
| Blind 75 | 75 | Quick review of essential patterns | Week 10 and later for review |
| Striver A2Z | 456 | Deep understanding from basics | Reference throughout |

**Important Links:**
- Grind 75 Customizer: https://www.techinterviewhandbook.org/grind75
- NeetCode 150: https://neetcode.io/practice

### Problem Targets by Phase

**Weeks 1 to 4 (Foundation)**

Focus exclusively on Easy problems.
- Target: 40 to 50 problems total
- Key patterns: Arrays, Strings, Hash Maps, Two Pointers
- Sample problems: Two Sum, Valid Parentheses, Valid Anagram, Best Time to Buy and Sell Stock, Merge Two Sorted Lists

**Weeks 5 to 8 (Intermediate)**

Transition to 60 percent Easy and 40 percent Medium.
- Target: 60 to 70 additional problems
- Key patterns: Linked Lists, Stacks, Binary Search, Trees
- Sample problems: Reverse Linked List, Valid BST, Binary Tree Level Order, Search in Rotated Sorted Array

**Weeks 9 to 12 (Advanced)**

Focus on 30 percent Easy review, 60 percent Medium, and 10 percent Hard.
- Target: 50 to 60 additional problems
- Key patterns: Graphs, Dynamic Programming, Backtracking
- Sample problems: Number of Islands, Course Schedule, Coin Change, Word Break

### Problem Distribution Targets

| Phase | Total | Easy | Medium | Hard |
|-------|-------|------|--------|------|
| Days 1 to 30 | 40 to 50 | 30 (75%) | 15 (37%) | 0 to 5 |
| Days 31 to 60 | 70 to 80 | 20 (25%) | 50 (65%) | 10 (12%) |
| Days 61 to 90 | 50 to 70 | 10 (15%) | 40 (60%) | 15 to 20 (25%) |
| Total | 160 to 200 | 60 (35%) | 105 (55%) | 25 to 35 (15%) |

### Data Science Datasets and Competitions

**Beginner Kaggle Competitions**

All of these are free and always available:

| Competition | Type | What You Learn | URL |
|-------------|------|----------------|-----|
| Titanic | Classification | Complete ML workflow | https://www.kaggle.com/c/titanic |
| House Prices | Regression | Feature engineering | https://www.kaggle.com/c/house-prices-advanced-regression-techniques |
| Digit Recognizer | Image Classification | Neural networks | https://www.kaggle.com/c/digit-recognizer |
| Spaceship Titanic | Classification | Modern beginner project | https://www.kaggle.com/competitions/spaceship-titanic |

**When to attempt each:**
- Titanic: Week 7 to 8 (after pandas and visualization mastery)
- House Prices: Week 10 to 11 (after ML fundamentals)
- Digit Recognizer: After basic neural networks (optional extension)

### SQL and Python Practice Platforms

**DataLemur**

Best free SQL practice available. Over 200 SQL questions free, with real company questions from Meta, Amazon, and Google.

- URL: https://datalemur.com
- Free tutorial: https://datalemur.com/sql-tutorial

**StrataScratch**

SQL and Python combined. First 50 questions free with real interview questions tagged by company.

- URL: https://www.stratascratch.com

**HackerRank**

Structured learning paths for Python, Data Structures, and SQL. All tracks are free and provide verifiable certificates.

- URL: https://www.hackerrank.com

---

## Daily Schedule Templates

These templates are designed to be copy-pasted and used immediately.

### Template A: Working Professional with 1 Hour Daily

This schedule splits your hour between morning and evening.

```
MORNING ROUTINE (30 minutes before work)

0:00 to 0:05  Review yesterday's problem (active recall)
0:05 to 0:25  Solve 1 LeetCode problem (Easy or Medium)
0:25 to 0:30  Document in tracker and note patterns

EVENING ROUTINE (30 minutes)

0:00 to 0:20  Learn new concept (video or article)
0:20 to 0:28  Practice exercises or dataset work
0:28 to 0:30  Commit to GitHub and update progress log
```

### Template B: Working Professional with 2 Hours Daily

This schedule uses the Pomodoro technique with focused sessions.

```
MORNING SESSION (1 hour)

0:00 to 0:05  Review flashcards or previous notes
0:05 to 0:30  Pomodoro 1: Solve 1 DSA problem
0:30 to 0:35  Break (stretch, water, no phone)
0:35 to 1:00  Pomodoro 2: Data Science learning

EVENING SESSION (1 hour)

0:00 to 0:25  Pomodoro 3: Solve 1 DSA problem
0:25 to 0:30  Break
0:30 to 0:55  Pomodoro 4: Practice or project work
0:55 to 1:00  Document learnings and GitHub commit
```

### Template C: Weekend Intensive (3 to 4 Hours)

Use this for deeper work on weekends.

```
SATURDAY DEEP DIVE

Hour 1: Review the week's problems and identify weak patterns
Hour 2: Deep concept learning (watch full lecture)
Hour 3: Solve 3 to 4 problems from weak areas
Hour 4: Project work or mock interview practice

SUNDAY CONSOLIDATION

Hour 1: Re-solve problems you struggled with during the week
Hour 2: Plan next week and organize notes
Optional: Light reading or podcast (rest your brain)
```

### Weekly Schedule Framework

| Day | DSA Focus | Data Science | Content |
|-----|-----------|--------------|---------|
| Monday | Current topic learning | Theory video | LinkedIn post |
| Tuesday | Practice 2 problems | Kaggle exercises | Community engagement |
| Wednesday | New pattern intro | Dataset practice | LinkedIn post |
| Thursday | Pattern problems | Project work | Draft blog post |
| Friday | Mixed review | Project work | Weekly recap post |
| Saturday | Deep dive session | Complete project milestone | Publish blog |
| Sunday | Light review or rest | Plan next week | Batch content creation |

---

## Content Creation Calendar

Building in public is not optional. It creates accountability and builds your professional network.

### LinkedIn Posting Strategy

Post every 2 to 3 days. Here are templates you can adapt.

**Template 1: Daily Progress Update**

```
Day [X] of my 90-Day DSA and Data Science Challenge

Today I tackled: [Problem Name] on LeetCode

Key insight: [One specific learning]

The pattern I recognized: [Two-pointer, Sliding window, etc.]

Time complexity: O(n) | Space: O(1)

What DSA pattern are you working on?

#100DaysOfCode #DSA #Python #LeetCode #DataScience
```

**Template 2: Weekly Recap**

```
Week [X] Recap: 90-Day Coding Challenge

Problems solved: [Number]
New patterns learned: [List 2 to 3]
Biggest win: [Specific accomplishment]
Biggest struggle: [What you're working on]

Here's what I learned about [specific concept]:
[2 to 3 sentences of insight]

What's your biggest coding win this week?

#100DaysOfCode #SoftwareEngineering #TechCareers
```

**Template 3: Milestone Celebration**

```
Day 30 Milestone: 50 LeetCode Problems Complete

When I started 30 days ago, I couldn't solve a Two Sum variation.

Now I can:
- Recognize 5 or more DSA patterns instantly
- Solve Easy problems in under 15 minutes
- Explain time and space complexity confidently

Key resources that helped:
- [Resource 1]
- [Resource 2]

If you're starting your DSA journey, here's my advice:
[One actionable tip]

#CareerGrowth #TechJourney #CodingInterview
```

### Blog Post Ideas by Week

**Weeks 1 to 4:**
- Why I'm Learning DSA and Data Science Together (90-Day Plan)
- Understanding Big O Notation: The Guide I Wish I Had
- Hash Maps Demystified: From LeetCode to Pandas DataFrames
- My First Month of LeetCode: 50 Problems, 10 Patterns, Countless Lessons

**Weeks 5 to 8:**
- The Sliding Window Pattern: 5 Problems That Finally Made It Click
- Binary Search Beyond Arrays: When to Use It on Answer Spaces
- Building My First Data Science Portfolio Project: Lessons Learned
- Tree Traversals: BFS vs DFS Explained with Real Examples

**Weeks 9 to 12:**
- Dynamic Programming for Beginners: Start with These 5 Problems
- My Complete Data Science Portfolio: 3 Projects in 90 Days
- From Zero to Interview-Ready: What 150 LeetCode Problems Taught Me
- The Ultimate 90-Day DSA and Data Science Roadmap (With Resources)

### Blog Platform Recommendations

**Hashnode** is recommended as the primary blog. It offers free custom domain support, built-in SEO optimization, and GitHub backup integration.
- URL: https://hashnode.com

**Dev.to** works well as a secondary platform for community reach. It has the largest active developer community and fastest engagement for new writers.
- URL: https://dev.to

---

## Progress Tracking and Milestones

### Day 30 Checkpoint (Foundation Complete)

**DSA Metrics:**
- [ ] 40 to 50 problems solved
- [ ] 30 or more Easy, 10 to 15 Medium completed
- [ ] Can solve Easy in under 15 minutes consistently
- [ ] Understand Big O notation and can analyze any solution
- [ ] Patterns mastered: Arrays, Strings, Hash Maps, Two Pointers

**Data Science Metrics:**
- [ ] NumPy fundamentals complete
- [ ] Pandas basics complete (filtering, groupby, merging)
- [ ] 1 data cleaning mini-project complete
- [ ] Kaggle Python and Pandas courses done

**Content Metrics:**
- [ ] 10 or more LinkedIn posts published
- [ ] 2 or more blog posts published
- [ ] 30-day GitHub commit streak
- [ ] Joined 2 or more community Discord servers

### Day 60 Checkpoint (Intermediate Ready)

**DSA Metrics:**
- [ ] 100 to 120 problems total
- [ ] 50 Easy, 50 to 60 Medium, 10 Hard completed
- [ ] Can solve Medium in under 30 minutes consistently
- [ ] Patterns mastered: Linked Lists, Stacks, Queues, Binary Search, Trees
- [ ] Started: Graphs and DP basics

**Data Science Metrics:**
- [ ] Matplotlib and Seaborn proficient
- [ ] 2 to 3 portfolio projects complete
- [ ] Basic ML understanding (regression, classification)
- [ ] Kaggle Data Visualization and ML intro courses done
- [ ] First Kaggle competition submission (Titanic)

**Content Metrics:**
- [ ] 25 or more LinkedIn posts published
- [ ] 5 or more blog posts published
- [ ] 60-day GitHub streak
- [ ] 100 or more LinkedIn connections in tech

### Day 90 Checkpoint (Interview Ready)

**DSA Metrics:**
- [ ] 150 to 200 problems total
- [ ] 60 Easy, 100 Medium, 30 to 40 Hard completed
- [ ] Can solve Medium in 20 to 25 minutes under pressure
- [ ] NeetCode 150 or Grind 75 complete
- [ ] 5 or more mock interviews completed
- [ ] All core patterns mastered: Graphs, DP, Backtracking

**Data Science Metrics:**
- [ ] 3 to 5 quality portfolio projects
- [ ] Full ML pipeline experience (preprocessing to training to evaluation)
- [ ] Intermediate SQL proficient
- [ ] One end-to-end project with clear documentation
- [ ] Kaggle Intermediate ML course complete

**Interview Readiness Signs:**
- [ ] Can solve 2 Medium problems in 45 minutes (interview simulation)
- [ ] Can explain solutions clearly while coding
- [ ] Time complexity analysis is automatic
- [ ] Recognize patterns before starting to code
- [ ] Comfortable with behavioral question frameworks

---

## Tools and Communities

### Progress Tracking Tools

**Notion Templates**

Notion offers free templates for tracking your progress:
- LeetCode Tracker: Search "LeetCode Tracker 2024" on Notion templates
- 100 Days of Code Journal: Search "100 Days of Code" on Notion templates

Custom tracking columns to include: Problem name, Date, Difficulty, Pattern, Time spent, Review status, Notes

**Built-in Trackers**

- NeetCode Roadmap at https://neetcode.io/roadmap has checkboxes for completion
- LeetCode has built-in study plans with progress tracking
- Kaggle Notebooks save your progress on micro-courses automatically

**GitHub Profile Enhancement**

To maintain and show off your streak:
- GitHub Streak Stats: https://github.com/DenverCoder1/github-readme-streak-stats
- Enable "Private contributions" in GitHub Settings under Profile to count all commits

### Community Discord Servers

| Server | Members | Focus | How to Join |
|--------|---------|-------|-------------|
| NeetCode | 30,000 plus | DSA, LeetCode, interviews | Via https://neetcode.io |
| The Coding Den | 172,000 plus | General programming | https://discord.com/invite/code |
| The Algorithms | 7,400 plus | Open-source algorithms | https://discord.com/invite/the-algorithms-808045925556682782 |

### Reddit Communities

- r/learnprogramming for general learning support
- r/leetcode for problem discussions and interview experiences
- r/cscareerquestions for career advice (use critically, can be negative)
- r/datascience for Data Science career and learning

### Mock Interview Platforms

**Free Options:**

**Pramp** offers 5 free peer interviews per month. You practice with real people, which is invaluable.
- URL: https://www.pramp.com

**LeetCode Contests** run weekly and provide timed problem-solving practice.

**Google Interview Warmup** is AI-powered practice for common interview questions.

Start mock interviews at Day 60 and aim to complete 5 or more before real interviews.

---

## Common Mistakes to Avoid

### Mistake 1: Jumping to Solutions Too Quickly

Spend a minimum of 15 to 20 minutes on Easy problems and 30 to 45 minutes on Medium problems before looking at hints. Try brute force first, then optimize. The struggle is where learning happens. If you look at solutions too quickly, you rob yourself of the learning.

### Mistake 2: Memorizing Instead of Understanding Patterns

Focus on WHY solutions work, not just WHAT they are. Classify every problem by pattern (Two Pointers, Sliding Window, Binary Search, etc.). Re-solve problems after 3 to 7 days to test true understanding. If you cannot solve it again without hints, you did not actually learn it.

### Mistake 3: Tutorial Hell

This is when you endlessly watch videos but never actually build anything. The rule is: for every 30 minutes of video, spend 60 minutes coding. After learning a concept, immediately solve 2 to 3 related problems. Build projects, even small ones, to apply knowledge.

### Mistake 4: Staying on Easy Problems Too Long

Transition to Medium when you can solve Easy in under 15 minutes consistently. Day 30 should be your transition point from Easy-focus to Medium-focus. The target distribution is 35 percent Easy, 55 percent Medium, and 10 percent Hard.

### Mistake 5: Ignoring Time and Space Complexity

Always state Big O for every solution you write. Practice explaining complexity verbally because this is an interview skill. Optimize brute force solutions after getting them working first.

### When to Move from Easy to Medium

You are ready when:
- You have solved 30 or more Easy problems
- You consistently solve Easy in under 15 minutes
- You can explain solutions without looking at code
- You recognize basic patterns before coding

The transition approach:
- Do not abandon Easy entirely. Use them for warm-ups.
- Start with "Easy Medium" problems (those with higher acceptance rates)
- Expect Medium to take 2 to 3 times longer initially. This is normal.

### Quality vs Quantity

Research consensus is clear: 50 deeply understood problems beat 200 superficially solved ones.

Quality indicators:
- You can solve the problem again after 1 week without hints
- You can explain the approach to someone else clearly
- You can identify the pattern and apply it to variations
- You know the time and space complexity immediately

Recommended targets:
- 150 to 200 total problems for solid interview preparation
- Pattern recognition matters more than raw problem count
- Review and re-solve matters as much as solving new problems

---

## Burnout Prevention

### Sustainable Pace Principles

**The 40-hour rule:** Even during intensive learning periods, do not exceed 40 hours per week of focused study. Marathon sessions lead to diminishing returns and burnout.

**The consistency formula:** 1 hour daily for 90 days equals 90 hours of practice. Compare this to 8-hour weekends only, which equals 64 hours with much more mental fatigue. Consistency wins.

**Recovery after intensity:** If you push hard for a week, schedule a lighter week to follow. Think of learning like physical training. Rest is when growth happens.

### Structured Breaks

**Pomodoro for coding:** 25 minutes work followed by 5 minute break. During breaks, do physical movement, not phone scrolling.

**Modified for flow states:** 45 to 50 minutes work followed by 10 minute break. This works better for complex problems where you need to maintain context.

**Weekly rest:** Take at least one full day off per week from intensive coding.

**Phase breaks:** After each 30-day phase, take 1 to 2 lighter days to reflect and plan.

### Warning Signs That Require Rest

Stop and take a break if you notice:
- 3 or more consecutive days of frustration with no progress
- Physical symptoms like persistent headaches, eye strain, or back pain
- Dread when thinking about opening your laptop
- Declining quality of work despite equal effort
- Comparing yourself negatively to others constantly

### Mindset Shifts for Sustainability

**Progress over perfection:** Missing one day does not break your streak if you continue the next day. The goal is learning, not rigid rule-following.

**Think in phases:** 90 days equals three 30-day chunks. Having visible end points prevents the "when will this end" fatigue.

**Celebrate small wins:** Every problem solved is progress. Keep a "wins" log to review when motivation dips.

**Community over isolation:** Accountability partners, Discord engagement, and LinkedIn sharing create support systems that sustain motivation when internal drive wavers.

---

## Final Words

This 90-day roadmap combines insights from NeetCode, Striver, freeCodeCamp, Kaggle, Tech Interview Handbook, and numerous successful developer journeys. The interleaved approach of learning DSA patterns alongside Data Science fundamentals creates reinforcing mental models while building two marketable skill sets at the same time.

Here is what matters most:

Start with Grind 75 for progressive difficulty. Commit to 1 to 2 hours daily without fail. Focus on pattern recognition over memorization. Build in public to create accountability.

The developers who land offers are not necessarily the smartest. They are the ones who showed up consistently for 90 days.

Start today. Day 1 is now.

---

## Quick Reference Links

**Problem Lists:**
- Grind 75: https://www.techinterviewhandbook.org/grind75
- NeetCode 150: https://neetcode.io/practice
- Striver A2Z: https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2

**Learning Platforms:**
- Kaggle Learn: https://www.kaggle.com/learn
- freeCodeCamp: https://www.freecodecamp.org
- MIT OCW Algorithms: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/

**Practice Platforms:**
- LeetCode: https://leetcode.com
- HackerRank: https://www.hackerrank.com
- DataLemur: https://datalemur.com

**YouTube Channels:**
- NeetCode: https://www.youtube.com/@NeetCode
- Striver: https://www.youtube.com/@takeUforward
- StatQuest: https://www.youtube.com/c/joshstarmer

**Communities:**
- NeetCode Discord: Via https://neetcode.io
- The Coding Den: https://discord.com/invite/code

**Blogging:**
- Hashnode: https://hashnode.com
- Dev.to: https://dev.to

---

*This roadmap was created with research from multiple sources and real developer experiences. It will be updated as new resources become available.*
