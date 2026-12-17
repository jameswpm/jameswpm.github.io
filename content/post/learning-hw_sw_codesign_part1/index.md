---
title: Learning HW/SW Co-Design - Part 1
summary: First post in my learning journey on HW/SW Co-Design
date: 2026-12-17

authors:

  - admin

tags:
  - Study With Me
  - Lessons Learned
  - HW/SW Co-Design

params:
  categories: 
    - Tech
---

This post is the first part of my study notes and example projects as I learn about Hardware/Software (HW/SW) Co-Design. It may become a series on this blog, since I plan to work on this topic for some time. I want to understand the state of the art and explore main topics through projects.

Given my background, I am very much a software person. I do have some hardware knowledge from my undergraduate years and from earlier experiments[^1] (I also remember when I followed some technical bootcamps and DIY foruns trying to "build" my own computers using some questionable second-hand DDR2 RAM, but that is a story for another time).

I have some coursework-level experience with computer architecture, but my experience as a SWE and researcher is much more closely tied to the craft of programming and software engineering.

More recently, I started learning about HW/SW Co-Design and decided to share my main resources and a few interesting discoveries.

Let's start with what it is and what I plan to cover in these texts.

## What is the idea of HW/SW Co-Design?

There is this "common sense" regarding the abstraction level of computer programming and software engineering work.

Essentially, it says that we write our programs in a high-level language and give the computer instructions. These instructions are transformed into a lower-level description by some tech wizardry. Then those low-level instructions become an even lower-level representation, and so on, until we end up with something similar to a full binary file. That file, containing only 0s and 1s, can finally be converted into electrical signals and run on actual hardware.

Of course, this explanation is very shallow, and I am purposefully omitting details and differences between code generation, compilation, transpilation, interpretation, translation, and so on. The idea is to visualize the process of turning the *description of a process or application* into an *instruction set* in a machine-readable format that hardware can execute.

This is the software layer.

Hardware development focuses on designing integrated circuits and optimizing how their components interact. The goal is to execute a *set of instructions* defined by the software. They are usually integrated into complex systems with input/output mechanisms that enable interaction with external entities, such as humans, other systems, and mechanical equipment.

This is the hardware layer.

One problem with this specific layered design is that, more often than not, software people will try to optimize their programs to adapt them as well as possible to existing general-purpose hardware built to handle many kinds of workloads.

On the other hand, hardware people will focus on making the hardware work as well as possible, given the physical constraints of electronics. They aim to enable the execution of a set of instructions and interaction with different input/output equipment. The tasks in hardware design involve creating it for specific workloads in integrated circuits.

Although specialized hardware for specific operations or workloads is not a novelty, this mismatch is often ignored. Historically, you can generalize and say that software tends to be optimized for general-purpose hardware. Hardware is optimized regardless of the software running on it. This independent optimization is exactly where we miss opportunities for cross-layer optimization.

The **Co-Design** approach then aims to bring these two perspectives together for complex systems. This means that software and hardware teams work together to design such systems more effectively. In practice, the system should be developed so that hardware is optimized for specific software, and software is built for specific hardware. Optimizations should go in both directions.

Contemporary systems may benefit from this approach. Systems-on-a-Chip (SoC), FPGA-based platforms, AI accelerators, and embedded systems are just a handful of examples that may benefit from HW/SW Co-Design.

## A high-level view of HW/SW Co-Design

We can identify five recurring activities in a typical HW/SW Co-Design process[^2]:

1. **Partitioning**
Decide what will run on specific (very optimized) hardware and what will run on standard hardware (leaving the optimizations for the software layer).

2. **Co‑optimization**
The main idea here is to choose optimization techniques early. In the software layer, adjustments to the algorithms take advantage of hardware parallelism and other architectural features. For hardware, this may include some reconfiguration to support features that simplify software.

3. **Abstraction and Modeling**
This is hugely important to avoid later errors and expensive fixes. As with any modeling work, it may serve many purposes. For HW/SW Co-Design, an important one is supporting decision-making through visualizations, simulations, and synchronization between project design and implementation. Using modeling techniques to define the target functionalities, architecture, component integration, and constraints is essential.

4. **Concurrency and Parallelism**
These are keywords for HW/SW Co-Design. Exploring exactly how to parallelize the tasks and where to dedicate more time for optimizations is key. This is the step where we review the models and simulations built in the previous step. We then determine what we can change.

5. **Iterative Refinement**
As expected, this whole process is not meant to be done in a single shot. It demands many iterations to refine the choices.

I plan to cover each of these steps in more depth in future posts.

## Where to start to learn HW/SW Co-Design?

This is my personal experience, and, as I said at the beginning, it is closely tied to software and less to hardware. So I believe a good starting point is a crash course to refresh my understanding of hardware. In this AI-piled world, we probably know the differences between a CPU and GPU. It is not hard to understand the purpose of something called an "AI accelerator", but if hardware optimization is part of the job, I need to refresh some important things about it.

I guess the opposite way is also true, so someone working mostly on hardware may benefit from some refreshers on software craft.

From my perspective, I should start studying computer architecture. That includes topics from the basics of a CPU to the RISC-V architecture, hardware architecture such as interfaces and registers, and some level of embedded software. That means I need to learn or remember things like how to program firmware and work with device drivers.

I don't know who's reading this blog post, but this sounds kinda fun to me. Even though it probably means getting back to some C code after more than a decade! I hope to keep this series updated and let you know whether this initial excitement will remain high.

### Resources

These are the resources I plan to explore to gain an initial grasp of modern hardware development, without going too deep, since my interest is still more in software and modeling than in becoming a hardware designer.

This list may (and probably will) evolve, but I drew it from suggestions in an online course syllabus.

- [*Computer Organization and Design RISC-V Edition: The Hardware Software Interface*](https://dl.acm.org/doi/10.5555/3153875) by David A. Patterson and John L. Hennessy: This is a 9 year old book, and I believe it will help me understand some details of more modern hardware and computer architectures.

- [*The Elements of Computing Systems*](https://mitpress.mit.edu/9780262140874/the-elements-of-computing-systems/) by  Noam Nisan and Shimon Schocken: This is the course book of the famous [Nand2Tetris](https://www.nand2tetris.org/) Coursera course that teaches the basics of hardware technology.

One provides a traditional computer architecture perspective, while the other offers a more hands-on understanding of how computing systems are built.

My idea is not to read them cover to cover. I want to use them as guides through this series. I selected these mainly to have a real refresh of the hardware details I learned a long time ago and to be ready to follow any more recent material.

## Next Steps

In a future post, I'll share the general idea of a project for a small embedded system for fault detection and my initial results. I hope to do that with a refreshed understanding of hardware and computer architecture.

[^1]: Years ago, I even taught some low-level digital logic, although without any hands-on experience with physical hardware.

[^2]: I adapted it from the [Wikipedia](https://en.wikipedia.org/wiki/Hardware/software_co-design) to my own use-case. In future iterations, this may be updated.
