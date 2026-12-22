# How this course works

## Welcome

Cybersecurity 101 is a 40-hour, hands-on foundation course. It runs as a virtual live cohort: 10 sessions of 4 hours (suggested schedule: two sessions a week over 5 weeks). Each session combines concept teaching, a real-world case study and an isolated lab. This lesson explains how the course works on the academy. Read it before Session 1.

## How the course is organised

The course has 12 modules, shown in this order:

- **Start here** — this lesson.
- **Session 01** to **Session 10** — one module per live session. Each module holds:
    - **Session NN notes** — the reading for the session: objectives, numbered sections, a case study, key terms, a summary and references.
    - **Lab NN** — the lab instructions, with any lab files to download under the lesson.
    - **Session NN quiz** — 10 questions on the session.
    - **Lab NN deliverable** — the practical where you submit your lab answers.
- **Final exam** — the rules for the final exam and its three parts.

Your instructor may release modules week by week. A module you cannot open yet has not been released for your cohort.

A typical session runs 240 minutes: a 15-minute warm-up, two 50-minute teaching blocks with a 10-minute break, about 85 minutes of lab and 30 minutes for the quiz and wrap-up. Session 10 shortens teaching and the lab to make room for the final exam.

## Your lab environment

The labs assume you have your own lab virtual machines (VMs), as listed in the course prerequisites. You need a laptop with 16 GB RAM (8 GB minimum), 60 GB free disk space and virtualisation enabled in BIOS/UEFI. In Lab 01 you build the lab used for the rest of the course:

- Oracle VirtualBox as the hypervisor.
- An Ubuntu Desktop 24.04 LTS VM (the defender and target).
- A Kali Linux VM (the tools), on a private NAT network shared only by your two VMs.

If your laptop cannot run the VMs, tell your instructor in Session 1. If you use a Mac with Apple silicon, tell your instructor before Session 1 so they can give you an alternative.

### No lab VM? The evidence pack is a partial fallback

Several labs include a section called "No lab VM? Use the evidence pack". It lets you work through some of the lab with synthetic files you download from the lab lesson. The evidence pack is a partial fallback, not a replacement for your VM:

- Some lab parts can only be done on a VM. They are scored accordingly, so without a VM you cannot earn those marks.
- Each lab's evidence-pack section says which parts of the lab it covers.
- Plan to have a working VM for every lab. If your VM breaks, ask your instructor for help early.

## Lab safety and the law

- Work only on your own isolated lab VMs and the files provided in the course.
- Never scan, probe, test or log in to any system you do not own. Unauthorised access to systems is a crime under UAE Federal Decree-Law No. 34 of 2021.
- Never upload confidential files to online services. Where a lab uses an online lookup, it tells you exactly what to look up (for example, a hash), never to upload a file.
- The lab files are synthetic or public sample files, and the organisations in the lab scenarios are fictional.

## How you are assessed

Your overall result combines three parts:

| Component | Weight | What it is |
| --- | --- | --- |
| Session quizzes | 20% | 10 quizzes of 10 questions, one per session, open-book |
| Lab completion | 30% | 10 lab deliverables, one per session, marked by your instructor |
| Final exam | 50% | 50 questions in three parts, closed-book |

To pass the course you need **at least 70% overall** and **at least 65% on the final exam**. Your instructor calculates and confirms this weighted result from your quiz scores, lab marks and the first attempt at each final-exam part.

The academy issues your ESLabs Academy certificate of completion when you have completed every lesson, passed every session quiz (70%) and every final-exam part (65%), and had every lab deliverable reviewed by your instructor with a score of at least 80%.

### Quizzes

- Each session quiz has 10 multiple-choice questions and a pass mark of 70%.
- The academy shuffles the order of the questions and of the answer options for every attempt, so your options may appear in a different order from a classmate's.
- Each question has an explanation you can read after you submit. Use it to review.

### Lab deliverables

- Each lab ends with a deliverable checklist. Submit your answers in the **Lab NN deliverable** practical for that session.
- Practical submissions are text only. Copy the worksheet template from the practical, fill it in, and paste command output as text. You cannot attach screenshots or images, so describe anything you cannot paste.
- Never paste passwords, password hashes or other secrets from your own systems. Follow the lab's instructions for shortening sensitive lines.
- The practical page shows the evaluation criteria your instructor uses.

### Final exam

- The final exam is the separate **Final exam** module at the end of the course. It has 50 questions in three parts: **Final exam — part 1** (17 questions), **part 2** (17 questions) and **part 3** (16 questions).
- Each part has a pass mark of 65%. Your instructor combines the three parts into one final exam score, and you need at least 65% on it to pass the course.
- **Only your first attempt at each part counts** towards your result. The academy lets you retake a part and shows the explanations after each attempt, so later attempts are for review only.
- The final exam questions are new: they are not repeated from the session quizzes.
- Read the **Final exam: rules and readiness** lesson before you start.

## Security+ and this course

The course covers all five CompTIA Security+ SY0-701 domains at introductory depth. It is a foundation for Security+ study, not full exam preparation on its own. The certificate of completion is an ESLabs Academy certificate; it is not a CompTIA certification. CompTIA lists the next version of the exam, SY0-801, as launching on or around 17 November 2026. Check the [CompTIA Security+ page](https://www.comptia.org/en/certifications/security/v8/) before you book an exam.

## Getting help

- Ask questions in the live sessions or in the discussion area of a lesson.
- Your instructor reviews every lab deliverable and gives feedback on it.
- If a lab step does not work on your VM, note the exact error message and ask your instructor. Do not weaken a security control to make a step work.
