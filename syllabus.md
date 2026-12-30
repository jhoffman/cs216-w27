---
layout: default
title: "Syllabus"
---

<nav class="card toc" aria-label="On this page" markdown="1">
**On this page:** [Description](#description) · [Learning outcomes](#outcomes) · [How to succeed](#succeed) · [Course components](#components) · [Grading](#grading) · [Attendance](#attendance) · [Late policy](#late-policy) · [AI tools](#ai-tools) · [Academic integrity](#integrity) · [Copyright](#copyright) · [Communication](#communication) · [Materials](#materials) · [Accommodations](#accommodations) · [Student resources](#resources)
</nav>

<section class="card" markdown="1">
## Course description {#description}

How does a computer make sense of an image? This graduate course follows that question through the papers behind current vision systems, in five sections: supervised architectures, foundation features, detection, segmentation, and applications such as vision-language models, robot learning, and image generation.

Most sessions center on one paper that everyone reads, and reviews starting with ViT. Alongside the papers, the course teaches the working skills of a researcher: reading a paper, reviewing it, presenting it, and running a project that answers a question with a measurement.

Classical vision is covered in CS 117, and geometry and 3D in CS 217.

**Units:** 4. Plan on about 12 hours of work per week, averaged over the quarter (UC Senate Regulation 760).

**Prerequisites:**

* I&C SCI 6D
* I&C SCI 6N *or* MATH 6G *or* MATH 3A
* MATH 2B
* I&C SCI 46

No prior machine learning course is assumed. The first three paper sessions double as an introduction to supervised learning, CNNs, and attention. In practice you'll rely most on linear algebra, probability, and programming in Python.
</section>

<section class="card" markdown="1">
## Student learning outcomes {#outcomes}

Upon successful completion of the course, students should be able to:

1. Explain the core ideas behind modern vision models, and what problem each major model family was built to solve.
2. Read, review, and present research papers: place a paper in the work before and after it, ground each criticism in specific evidence, and judge where an AI-written review falls short.
3. Frame a measurable question about a vision model and answer it with an appropriate baseline, a reproducible experiment, and honest evaluation.

Outcome 1 is assessed mainly through reviews, the seminar role, and discussion. Outcome 2 is assessed through reviews, the seminar role, and proposal peer reviews. Outcome 3 is assessed through the project.
</section>

<section class="card" markdown="1">
## How to succeed in the course {#succeed}

* **Come to every session.** Sessions are discussions. They only work when people are in the room, and attendance counts toward your grade.
* **Read each paper twice.** Read once for the story, then again for the evidence: the figures, tables, and experiments your review will point to.
* **Use AI tools to check your thinking, not to replace it.** You may use them for any part of the course (with disclosure), but much of your grade depends on what you can explain and defend live.
* **Start the project early.** Run your starting repository's demo before you write anything else. Getting stuck on a repository that won't run is the most common way projects fail.
* **Write predictions before you run experiments,** and check whether the results agree with them.
* **Study with others.** Explaining a paper to a classmate is one of the best ways to understand it.
</section>

<section class="card" markdown="1">
## Course components {#components}

**Class** meets in person, {{ site.lecture_days }} {{ site.lecture_time }} in {{ site.lecture_location }}. Slides and readings are linked from the [Schedule]({{ '/schedule/' | relative_url }}).

**Reviews.** You review each paper from ViT on before its session (except the one you present). Each review is graded 0, 1, or 2, and your lowest two are dropped. See [Reviews]({{ '/seminars/' | relative_url }}#reviews).

**Seminar role.** Once in the quarter, you present a paper and run its discussion, alone or with a partner, depending on enrollment. See [Seminar roles]({{ '/seminars/' | relative_url }}#roles).

**Participation.** Every session includes discussion, in pairs and as a class, and you'll be asked once or twice to defend a point from one of your reviews. Signing up for a seminar role and joining a project group by their deadlines on the [Schedule]({{ '/schedule/' | relative_url }}) each earn 2 of the 15 participation points. See [Discussion]({{ '/seminars/' | relative_url }}#discussion).

**Project.** In a pair or trio, you answer one measurable question using open-source vision models. The final project page and code are the course's final-week activity under UCI Senate Regulation A465. See the [project instructions]({{ '/project/' | relative_url }}).

There are no programming assignments and no exam.
</section>

<section class="card" markdown="1">
## Grading {#grading}

| Component | Weight |
|---|---|
| Reviews (each graded 0, 1, or 2; lowest 2 dropped) | 15% |
| Peer review of 2 project proposals | 5% |
| Seminar role (graded live) | 15% |
| Attendance and participation, including discussion and review defenses | 15% |
| Project: proposal (graded live) | 5% |
| Project: baseline and progress session (graded live) | 10% |
| Project: final poster session (graded live) | 15% |
| Project: final project page + code | 20% |
| **Total** | **100%** |
{: .grade-table}

60% of your grade comes from live work in class. All due dates are on the [Schedule]({{ '/schedule/' | relative_url }}).

**Grade cutoffs** (final percentage, minimum for each grade):

| Grade | Plus (e.g. A+) | Base (e.g. A) | Minus (e.g. A−) |
|---|---|---|---|
| A | 97 | 94 | 90 |
| B | 87 | 84 | 80 |
| C | 77 | 74 | 70 |
| D | 67 | 64 | 60 |
| F | n/a | below 60 | n/a |
{: .cutoff-table}
</section>

<section class="card" markdown="1">
## Attendance {#attendance}

Attendance is recorded every session, except the optional office hours on the Monday of week 10, and counts toward your participation grade. You may miss up to 2 non-required sessions without penalty. Any absence beyond those needs the instructor's approval.

Four sessions are required and cannot use a free absence: your own seminar role, the proposal session, the progress session, and the final session. If you have a conflict with one of these, contact the instructor in advance.
</section>

<section class="card" markdown="1">
## Late policy {#late-policy}

All work is due at its deadline. **Late work is not accepted.** Your lowest two review grades are dropped, which covers an illness or a bad week.

Live work (your seminar role, the proposal session, the progress session, and the final session) cannot be made up without an arrangement made in advance. If a serious illness or emergency keeps you from meeting a deadline, contact the instructor as soon as you can.
</section>

<section class="card" markdown="1">
## Use of AI tools {#ai-tools}

Using AI tools (for example ChatGPT or Claude) is **permitted** for every part of this course, including reviews, slides, code, and reports. Every submission includes a required **AI-use disclosure**:

* which tools you used,
* what you used each one for, and
* what you checked or changed yourself.

If you used no tools, say so. You are responsible for everything you submit, including any error a tool introduced. Much of your grade comes from live work, where you explain and defend your own reviews, slides, and results.

Using AI tools without disclosing them is academic dishonesty.

The same goes for me. I used Claude and Cursor to help make the website, handouts, and slides, and to run the model demos. I checked and edited the materials, and any mistakes are mine.
</section>

<section class="card" markdown="1">
## Academic integrity {#integrity}

You are expected to pursue your studies with honesty and integrity, and to follow the [UCI Academic Integrity Policy](https://conduct.uci.edu/). Plagiarism is presenting the ideas, words, or work of another as your own without proper acknowledgment. It includes, but is not limited to:

* submitting work, in part or in whole, that was completed by another person;
* failing to cite sources for ideas, facts, code, or conclusions taken from others;
* closely paraphrasing or substantially reproducing someone else's work;
* submitting work purchased or obtained from outside sources or services.

Reviews are **individual work**. You may discuss papers and ideas with classmates. Seminar roles and projects are **team work**. The project builds on open-source code by design, so you must separate your team's contribution from what the original repository already did (see the [project checklist]({{ '/project/' | relative_url }}#final-page)).

Suspected academic dishonesty is handled under UCI policy. Penalties range from a zero on the assignment to failing the course, and cases may be reported to the [Office of Academic Integrity & Student Conduct](https://conduct.uci.edu/).
</section>

<section class="card" markdown="1">
## Copyright and course materials {#copyright}

Slides and handouts draw on materials shared by other instructors, credited in each one, and may be reused for academic or research purposes with those acknowledgements kept. Papers belong to their authors and are linked from their public sources. You may make your final project page and code public if you choose, though it is not required. Do not post other graded work (such as paper reviews or peer reviews) publicly, and do not share course materials on commercial note-sharing sites. See the University of California's guidance on [copyright in teaching](https://copyright.universityofcalifornia.edu/use/teaching.html) and [ownership of course materials](https://copyright.universityofcalifornia.edu/resources/ownership-course-materials.html).
</section>

<section class="card" markdown="1">
## Communication {#communication}

**[Ed Discussion]({{ site.ed_discussion }})** is the main channel for course questions: concepts, papers, assignments, and logistics. Posting there lets your classmates help, and everyone benefits from the answer. The instructor aims to reply within 24 hours on weekdays. Announcements and schedule changes are posted there too.

**Email** is for private matters, such as grading concerns or personal circumstances. Email [{{ site.staff_email }}](mailto:{{ site.staff_email }}) from your UCI address, and expect a reply within 24–48 hours on weekdays.

**In class**, ask questions at any time. Arrive on time, use laptops and phones only for course activities, and keep discussion respectful. Criticize the paper, not the presenters: a strong critique of a famous paper is welcome, and so is a defense of it. Disruptive or dismissive behavior will be addressed under UCI policy.
</section>

<section class="card" markdown="1">
## Materials and technology {#materials}

**Readings.** You don't need to buy anything. The papers are linked from the [Schedule]({{ '/schedule/' | relative_url }}), and both textbooks are free online:

* *Foundations of Computer Vision*, Antonio Torralba, Phillip Isola, and William T. Freeman (2024). Cited on the Schedule as **FCV**.
* *Computer Vision: Algorithms and Applications*, 2nd ed., Richard Szeliski (2022). Optional background reference.

Links are on the [Resources page]({{ '/resources/' | relative_url }}).

**Technology:**

* A laptop that can run Python.
* A GPU for most projects. The free tier of [Google Colab](https://colab.research.google.com/) is enough for a project scoped to it. Free GPUs aren't guaranteed and sessions are limited, so choose a project that fits the compute you have, and if you need more, say in your proposal what you need and where you plan to get it.
* A reliable internet connection.
* Accounts on Canvas and Ed Discussion, both accessed through UCI single sign-on.
</section>

<section class="card" markdown="1">
## Accommodations {#accommodations}

Students who need accommodations should register with the [UCI Disability Services Center](https://dsc.uci.edu/). Share your accommodation letter with the instructor as early in the quarter as possible, and at least a week before your seminar role.
</section>

<section class="card" markdown="1">
## Student resources {#resources}

**Campus resources**

* [UCI Libraries](https://www.lib.uci.edu/)
* [Center for Excellence in Writing and Communication](https://www.writingcenter.uci.edu/)
* [UCI Disability Services Center](https://dsc.uci.edu/)
* [Office of Information Technology (OIT)](https://www.oit.uci.edu/)
* [UCI Counseling Center](https://counseling.uci.edu/resources/resources-for-students/)
* [Student Affairs: Wellness, Health, and Counseling](https://studentaffairs.uci.edu/services-for-students/)
* [Office of Academic Integrity & Student Conduct](https://conduct.uci.edu/)

**Basic needs**

If you have trouble securing enough food or housing, and you believe this may affect your performance in the course, please contact the [Dean of Students](https://www.dos.uci.edu/) (949-824-5181) or the [UCI Basic Needs Center](https://basicneeds.uci.edu/) for support.

**Sexual violence and sexual harassment**

Title IX prohibits gender discrimination, including sexual harassment, domestic and dating violence, sexual assault, and stalking. If you have experienced sexual harassment or sexual violence, you can get confidential support and advocacy from the [Campus Advocacy Resources & Education (CARE) office](https://care.uci.edu/), by phone at (949) 824-7273 or by email at [care@uci.edu](mailto:care@uci.edu).

You can report incidents through the [Office of Equal Opportunity and Diversity](https://www.oeod.uci.edu/harassment_guide/index.php). OEOD also lists [sexual violence resources](https://www.oeod.uci.edu/sho/resources-sexual-violence.php) that are available even when campus is closed.

Under the [UC Policy on Sexual Violence and Sexual Harassment](https://policy.ucop.edu/doc/4000385/SVSH), faculty must notify the Title IX Office if they learn that a student has experienced sexual violence or sexual harassment.
</section>
