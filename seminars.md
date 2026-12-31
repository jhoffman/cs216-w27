---
layout: default
title: "Seminars"
description: "How paper sessions run in CS 216: segments, roles, skill lessons, reviews, and discussion."
---

<nav class="card toc" aria-label="On this page" markdown="1">
**On this page:** [How a session runs](#session) · [Seminar roles](#roles) · [Preparing your session](#prepare) · [Skill lessons](#lessons) · [Reviews](#reviews) · [Discussion](#discussion)
</nav>

<section class="card" markdown="1">
## How a session runs {#session}

The papers are grouped into five sections: supervised architectures, foundation features, detection, segmentation, and applications.

About 20 minutes of each 80-minute session are reserved for the instructor. The first session in a section is an **opener**, which starts with a framing lecture on what you need to read that section's papers. Later sessions end with a **mini lesson** on a research skill instead. Overall, class time is budgeted roughly like this (the instructor segment moves to the end on mini-lesson days, and discussion is woven throughout as well as after the presentation):

<div class="table-scroll" role="region" aria-label="Session segments table" tabindex="0">
<table class="data-table stack text-rows" role="table">
  <caption class="visually-hidden">Segments of a paper session, with the approximate time for each and who runs it</caption>
  <thead role="rowgroup">
    <tr role="row"><th role="columnheader" scope="col">Segment</th><th role="columnheader" scope="col">Time</th><th role="columnheader" scope="col">Who</th></tr>
  </thead>
  <tbody role="rowgroup">
    <tr role="row"><th role="rowheader" scope="row">Framing lecture (openers) or mini lesson (later sessions)</th><td role="cell" data-label="Time">About 20 min</td><td role="cell" data-label="Who">Instructor</td></tr>
    <tr role="row"><th role="rowheader" scope="row">Background and the paper: method and key results</th><td role="cell" data-label="Time">15 min</td><td role="cell" data-label="Who">Presenters</td></tr>
    <tr role="row"><th role="rowheader" scope="row">Related work or a demo</th><td role="cell" data-label="Time">10 min</td><td role="cell" data-label="Who">Presenters</td></tr>
    <tr role="row"><th role="rowheader" scope="row">What made it work: the presenters' argument and 5 discussion points</th><td role="cell" data-label="Time">5 min</td><td role="cell" data-label="Who">Presenters</td></tr>
    <tr role="row"><th role="rowheader" scope="row">Discussion: throughout the presentation and at the end</th><td role="cell" data-label="Time">30 min</td><td role="cell" data-label="Who">Everyone, run by the presenters with the instructor</td></tr>
  </tbody>
</table>
</div>

The instructor presents the first three papers, and students present the other ten. The papers are on the [Schedule]({{ '/schedule/' | relative_url }}).
</section>

<section class="card" markdown="1">
## Seminar roles {#roles}

You present one paper during the quarter, and it is graded live. Each paper has one or two **presenters**, depending on enrollment. If there are two of you, split the work evenly. You cover:

* background and the paper
* related work or a demo
* what made the paper work
* the discussion, with the instructor, who will pause you during the presentation to open up discussion

[Preparing your session](#prepare) explains each one. The rubric is in the [Canvas]({{ site.canvas }}) assignment.

**Sign-up.** Sign up on Canvas in the first week; the deadline is on the [Schedule]({{ '/schedule/' | relative_url }}). Every paper needs one presenter before any paper gets a second. If you add the course after the deadline, contact the instructor for a slot.

**Slides.** Submit your slides on [Canvas]({{ site.canvas }}) by **5pm the day before your session**.

**Attendance.** You must be there for your own session. If a conflict comes up, contact the instructor in advance. You don't write a review for a session where you hold a role.
</section>

<section class="card" markdown="1">
## Preparing your session {#prepare}

Everyone else in the room has read the paper and written a review. Your job is to make the hard part clear and then work with the instructor to facilitate discussion.

### Background and the paper (15 minutes)

1. The problem: what could people already do, and what was missing? Name the one or two earlier papers this one follows.
2. The method: spend most of your time on the one idea the paper depends on. Draw it, or walk through one example input from start to finish.
3. The evidence: pick the 2 or 3 results that matter most. For each one, say what is being compared, on what data, and what would have counted against the claim.

### Related work or a demo (10 minutes)

Choose one.

**Related work.** Compare the paper with 2 or 3 others. Choose at least one that came later, so the class sees what lasted. Put all of them in one table with the same columns: the question asked, the key idea, the training data, and one comparable result. Finish with what the session's paper did first or did better, and what it missed.

**Demo.** Run the paper's code, or a maintained version of it, on inputs you choose.

1. Pick a claim from the paper to test.
2. Choose 5 to 10 inputs that should be easy, hard, or outside what the model was trained on.
3. Show each input and have the class predict the output before you reveal it.
4. Show the failures, and say what you think caused them.
5. Save the outputs in your slides. Don't depend on a live run.

Credit the repository and give the command you ran. The [Project page]({{ '/project/' | relative_url }}#repos) lists repositories we have checked and known install problems.

### What made it work? (5 minutes)

Argue for the one thing that mattered most to the paper's results: the idea, the data, the scale, or the training recipe. Show the evidence for your answer, and name one other explanation the paper doesn't rule out. Then bring 5 discussion points. Each point should name a figure, table, or design choice in the paper.

### Discussion (30 minutes) {#run-discussion}

1. Pose one prompt to the whole class. Give everyone 2 minutes to talk it over with a neighbor, then open it up.
2. Ask someone who disagrees to respond, or ask for a point from someone's review. If the room goes quiet, pose another prompt and go back to pairs for 2 minutes.
3. Close by saying whether the discussion changed your position.

A prompt works when two people who read the paper carefully could answer it differently.

| Doesn't start a discussion | Starts one |
|---|---|
| What did you think of DINO? | DINO's attention maps follow object outlines. Does that show the model understands objects? What result would convince you either way? |
| What are the limitations of YOLO? | YOLO makes more localization errors than Fast R-CNN and fewer background errors. For which application is that the right trade? |

### Timeline

| When | What |
|---|---|
| About a week before | If there are two of you, meet, agree on an even split, and choose related work or a demo |
| A few days before | Have your argument, the 5 points, and first demo results or a draft comparison table. Practice together once |
| 5pm the day before | Submit slides on Canvas, both of you if there are two, including the AI-use disclosure and image credits |
| The day of the session | You don't write a review for this paper |

If something may keep you from presenting, contact the instructor before the day. A live session can't be made up without an arrangement made in advance.

You may use AI tools to prepare. Put the disclosure on your last slide: which tools you used, what for, and what you checked or changed. You will be asked questions live, so don't present anything you can't explain.
</section>

<section class="card" markdown="1">
## Skill lessons {#lessons}

The lessons, in order:

1. Reading papers in the age of LLMs, as a class discussion
2. How to write a review, with pairs checking each other's reviews
3. Reviewing with an LLM and critiquing its review
4. Peer feedback on strengths and weaknesses
5. Making presentations, before the proposal decks are due
6. Keeping up with arXiv
7. Designing experiments, before the baseline is due
8. Elevator pitches and posters, at the progress session
9. Making figures

The image generation session has an introduction to how diffusion works instead of a lesson.
</section>

<section class="card" markdown="1">
## Reviews {#reviews}

There are 12 paper reviews, one for each paper session from ViT on. You are excused from the review for the paper you present, so you write 11 in all. The template is on [Canvas]({{ site.canvas }}).

* Reviews are due at **12pm on the day of the session**, two hours before class.
* Late reviews are not accepted, because a review prepares you for the discussion.
* Each review is graded 0, 1, or 2, and your lowest two of the 11 are dropped.

| Grade | What it means |
|---|---|
| **2** | Your own reading of the paper. It completes all parts of the review template and makes specific points about this paper. |
| **1** | Submitted, but incomplete, too generic to be about this paper, or mostly copied from an AI tool. |
| **0** | Not submitted by the deadline. |

Four of the reviews have special instructions; the rest use the standard template:

| Review | What you do |
|---|---|
| **ViT:** first attempt | Write a full review on your own, then add a short note comparing it with the paper's [public ICLR reviews on OpenReview](https://openreview.net/forum?id=YicbFdNTTy). |
| **Swin:** checking weaknesses | Write a standard review. In class, you and a partner trade reviews and check each other's weaknesses against the checklist below. |
| **CLIP:** critique an AI review | Instead of a standard review, generate a review with an AI tool, then annotate what is generic, wrong, or missing. Discussion opens with what the AI reviews got wrong. |
| **YOLO:** strengths and weaknesses | Write a standard review. In class, you and a partner trade reviews and critique the strengths and weaknesses each of you wrote. |
| **All other papers** | Write a standard review on the template. |

Separate from paper reviews, you also peer-review two other groups' project proposals; see [Proposal peer review]({{ '/project/' | relative_url }}#peer-review).

### Review checklist {#checklist}

Look beyond the experiments. Is the problem important? Is the idea sound and well motivated? Does the evidence support the claims?

Then check each weakness you list against three tests:

1. It points to a specific part of the paper: a claim, a design choice, a figure, a table, or an equation.
2. It proposes a concrete experiment or fix.
3. The authors would learn something from it.
</section>

<section class="card" markdown="1">
## Discussion {#discussion}

Everyone is expected to take part in discussion, during the presentation and after it. The presenters give the class a prompt, you talk about it with a neighbor for 2 minutes, and then the whole class discusses it.

The instructor also calls on a few students each session to defend a point from their review. Expect to be called on once or twice during the quarter, and bring your review to class.

Participation is recorded each session and is part of your [attendance and participation grade]({{ '/syllabus/' | relative_url }}#grading). Criticize the paper, not the presenters. A strong critique of a famous paper is welcome, and so is a defense of it.
</section>
