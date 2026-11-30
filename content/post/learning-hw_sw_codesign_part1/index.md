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
This post is the first part of my notes and example projects while I'm learning about Sofware/Hardware (SW/HW) Co-Design. It'll potentially be a series on this blog, since I'm planning to work on this topic for some time.

Given my context,  I'm absolutely a software person. Of course, I have some Hardware knowledge from undergraduation (and from some earlier experiments at a time when I "built" my own home computers, buying some suspect second-hand DDR2 RAM memories, but this is history for another time) and computer architecture is a subject I have some experience in a coursework level. However, my whole experience as SWE and researcher is much more attached to the programming craft and sofwae engineering.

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

The **Co-Design** approch then intends to provide a combined view for complex systems. This menas that the teams working on the software and the teams working on hardware will