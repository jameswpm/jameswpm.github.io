---
title: Learning SW/HW Co-design - Part 1
summary: First post with my learning journey on SW/HW Co-design
date: 2026-11-26

authors:
  - admin

tags:
  - Study With Me
  - Lessons Learned
  - SW/HW Co-design

params:
  categories: 
    - Tech
draft: true
---
This post is the first part of my study notes and example projects while I'm learning about Sofware/Hardware (SW/HW) Co-Design. It'll potentially be a series on this blog, since I'm planning to work on this topic for some time. The general ideia is to get a general idea of the state-of-the-art in the area and exercise some of the main topics in a project-based manner.

Given my context,  I'm absolutely a software person. Of course, I have some Hardware knowledge from undergraduation (and from some earlier experiments at a time when I "built" my own home computers, buying some suspect second-hand DDR2 RAM memories, but this is history for another time) and computer architecture is a subject I have some experience in a coursework level. However, my whole experience as SWE and researcher is much more attached to the programming craft and sofware engineering.

More recentely, I started to learn about SW/HW Co-design and decided to share my main resources and some interesting discoveries.

Let's start by what it is and what exactly I plan to cover with these texts.

## What is the idea of SW/HW Co-design?

There is this "common sense" regarding the abstraction level of the computer programming and software engineering work.

Essentially, it says that we write our programs using a high-level language given instructions to the computer and these instructions are transformed in a lower level description by some tech withcraft. These low-level instructions are then again transformed in another even lower level representation and so on until we get something siliar to a full binary file (containing only 0s and 1s) that can finally be converted in electric signals and run in actual hardware.

Of course, this explanantion is uber shallow and I'm purposefully ommiting details (and differences) between code generation,compilation, transpilation, interpretation, translation, and so on. The idea is to have this vizualization of the proccess in turning the *description of a process or application* expressed in a language that we are capable of reading (very often quite close to English-like syntax, but not only) and turn it in a *instruction set* in a machine-readable format that the hardware will execute.

This is the software layer.

The Hardware development is meant to design the best integrated circuits (an assembly of electronic circuits) and the ways they interact with each other optimally to execute a *set of instructions* (the one defined by the software). They usually are combined in complex systems with input/output mechanims to allow interaction with external entities (humans, other systems, mechanical equipaments, etc).

This is the hardware layer.

One problem with this specific layer design is that more often than not, software people will try to optimize their programs (interacting with different layers  of it) to adapt it as best as possible to a existent general purpose hardware, capable of execute a huge set of different instructions.

In the other side, hardware people will concentrate their efforts in make the hardware work as best as possible, given the physical constrainsts of electronics, allowing the execution of a huge set of instructions and interacting with different input/output equipments.

Altough especialized hardware (whcih means a set of circuits highly specialized in a single instruction) are not a novelty, this mismatch is often ignored. Software is optimized for general purpose hardware and hardware is optmized regardless the software(s) running over it.

The **Co-Design** approch then intends to provide a combined view for complex systems. This menas that the teams working on the software and the teams working on hardware will somehow work together to provide a better aproach when design such type of systems. This means that the system should be developed in a way that the hardware will be optimized for a specific software and the software will be built targeting an specific type of harware, provinding optimizations in both directions.

Comtemporary systems may benefit from this approch: Systems on a Chip (SoC), FPGA-based platforms, AI accelerators and embedded systems are just a handful examples that may benefit from SW/HW Co-design.

## A high-level view on SW/HW Co-design

We may split the proccess in 5 high-level steps:

1. **Partitioning**
Decide what will run in a specific (very optimized) hardware and what will run in a standard hardware (letting the optimizations for the software layer).

2. **Co‑optimization**
The main idea here is to early choose optimization techniques that profit from both layers. IN software layer, it includes adjusts in the slgorithms to take advantage of hardware paralelism and changing while for the hardware it may include some reconfiguration to support features that simplify software.

3. **Abstraction and Modeling**
This is hugely important to avoid later errors and expensive fixes. As usual with modeling work, it may have many purposes, but a important one for SW/HW Co-Design is to help with the decisions providing visualizations, simulation and synchronization between the project design and implementation. Using modeling techniques to define the target functionalities, architecture, components intrecation and constraints are essential.

4. **Concurrency and Parallelism**
These are keywords for SW/HW Co-Design. Explore exactly how to paralelize the tasks and where dedicate more time for optimizations are key. This is the step where we look for the models and simulations built in the previous step to decide what we can change.

5. **Iterative Refinement**
As expected (and usual), this whole proccess is not meant to be done in a single-shot and demands many iterations to refine the chooses.

I plan to excercise each one of these steps in future posts deeper.

## Where to start to learn SW/HW Co-Design?

This is my personal expereince and, as I said in the begining, my experience is hugely attached to the software world and less to the hardware, so I believe a good starter point is a crash course to refresh my own understanding of the hardware parts. Of course, in this AI-piled world, we probably know the differences between a CPU and GPU and it's not hard to understand the purposes of something called "AI accelarator", but if hardware optimizations is part of the job, I need to refresh some importantd stuff about it.

I guess the opposite way is also true, so someone working mostly on hardware may benefit from some refreshs on software craft.

From my perspective, I believe I should start reading and studying about computer architecture (it inlcudes stuff from the bascis of a CPU details to the RISC-V architecture), hardware architecture, such as its interafces and registers and mainly some level of embbedded software, which means I need to learn/remember stuff regarding firmware programming and device drivers.

I don't about who is reading this blogpost, but it sounds kinda fun to me. I hope to be able to keep this series and updated you if this initial excitmenet will be kept as high in the future.

### Resources

This are the initial resources I plan to explore to achive an initial grasp of modern hardware development (without going too deep, since my interest is still more on software and modeling and not to become a hardware designer or something like that).

This list may (and provbably will) eveolve and change, but I took it from some suggestions in course syllabus around the web.

- [*Computer Organization and Design RISC-V Edition: The Hardware Software Interface*](https://dl.acm.org/doi/10.5555/3153875) by David A. Patterson and John L. Hennessy: This is a 9 year old book that I believe it will help me to understand some details of more modern hardware and computer architectures.

- [*The Elements of Computing Systems*](https://mitpress.mit.edu/9780262140874/the-elements-of-computing-systems/) by  Noam Nisan and Shimon Schocken: This is the course book of the famous [Nand2Tetris](https://www.nand2tetris.org/) coursera course that teaches the basics of hardware technology.

My idea is not to read them cover-to-cover, but use them as guides through this series. I selected these ones to start mainly to have a real refresh on hardware details that I learned a long time ago and be ready to follow any more recent material.

## Next Steps

In a next post I'll share the genral idea of a project and my initial results, hopefully with a completed refresh mind on hardware and computer architecture.
