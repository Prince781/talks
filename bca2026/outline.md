# BCA Career Day - Compiler Development Engineer @ NVIDIA

## Who am I?

- Compiler Development Engineer @ NVIDIA
- Live in Redmond, Washington
- Grew up in Hillsdale and Paramus
- Went to BCA from 2011-2015
- AAST, but hung out with ATCS kids a lot

## Working at NVIDIA

### What's a compiler engineer?

A: A software engineer who works on a compiler.

- But what's a compiler?
  - A compiler is just a **translator**
  - A tool that translates an input program into some equivalent form
  - Allows us to write programs at a higher level of abstraction
  - Can also **optimize** the program to be:
    - Faster
    - Smaller
    - More memory efficient
    - More power efficient
  - (this is where it gets really interesting)

### Where are compilers?

- Almost every programming language needs a compiler. Even interpreters are
  compilers (although this is getting into semantics).
- Compilers are the foundation of all software because they allow us to use
  abstractions. Without them, we would have to write everything in assembly.

### NVIDIA

I work on the CUDA compiler. My job is to make it easy to write programs for
NVIDIA GPUs that are fast and efficient.

### What is CUDA?

CUDA is a software platform for executing general-purpose programs on NVIDIA
GPUs.

It's basically two things:
  - A programming language (CUDA C++) for writing "kernels"
  - APIs and a driver for executing these

Practically all of the AI software uses this for training and inference.
ChatGPT, Claude, Deepseek, etc.

### Why is this so important?

- For AI, GPUs are faster than CPUs
- NVIDIA GPUs are faster than GPUs from competitors
- Software integration (CUDA) is best in its class
  - Developers developers developers!

### Why are GPUs faster than CPUs for AI?

GPUs are **matrix-multiply machines**. They were originally designed for
graphics shaders, for computing the 2D positions of many 3D points. 

A long time ago people realized that training AI models, which also involves
a lot of matrix multiplications, can be done more efficiently on these GPUs.

### What's it like working at NVIDIA

- What I work on:
  - Functional issues (miscompile, crash)
  - Perf regressions (program is slower with a new version of the compiler)
    - Includes work on graphics shaders! (makes your video games run fast)
  - New features (make it easier to write fast programs)

- I always feel like I'm doing something important.
- Very important industries outside of AI:
  - Physics simulations
    - Climate modeling, fluid dynamics, etc
  - Medicine:
    - Medical imaging, protein folding
  - Gaming

- Very flexible work: can work remotely or in office
- Hours are very flexible
- Everything's flexible except the deadlines
- Kind of like being in college, but less intense

### What do I need to know?

- Compiler theory:
  - Graph theory
  - Algorithms complexity
- Computer organization:
  - What is a processor?
  - How is memory organized?
  - How/why does a program run fast/slow on a processor?

### Do I have to have a 200IQ/4.0GPA to work at NVIDIA?

No. I'm proof of this. I had like a 3.5 GPA at BCA. I improved that in
college to like a 3.8. Still never a 4.0.

## Background

### Interests and hobbies

Middle school interests:
- Linux distros
- Scripting
- Web development
- Graphics and video games

I never had it figured out. I developed my interests over time.

### BCA

At BCA I took courses on
- Data Structures with Dr. Nevard (Junior)
- Assembly programming with Ben Isecke (Senior)

Competitions:
- ACSL with Karen Marain

### Internships

Through BCA's internship program, I worked at
- BrightLogic
  - Learned C programming
  - Unity3D development

### University of Rochester (2015-2019)

- Attended weekly systems seminars
  - Talks on distributed computing, operating systems, programming languages,
    compilers, security
  - Helped me develop interests and network with professors
  - Did research with some professors
- Software architecture and design / parallel computing using GPUs w/ Sreepathi Pai
  - Sparked my interest in compilers and GPUs
  - It was fascinating to see how the sausage is made: how programs go from
    source code to binary

### Internship at Cray (2019)

- Worked on their compiler
- Was offered a job at the end of it
- Still wanted to learn more

### NYU (2020-2022)

- Abstract Interpretation w/ Patrick Cousot
  - Advanced technique for analyzing programs and making them safe
  - Really important for flight control software, nuclear power plants, medical
    devices, etc
  - Really cool that it's possible to guarantee no bugs
- Computer Vision w/ Rob Fergus
  - Introduced to PyTorch, neural networks

### Applying to companies

- I wanted something that felt important and relevant to what I learned in college.
- Got "accepted" by:
  - Google
    - Told me I'd be working on YouTube - this didn't sound interesting.
  - NVIDIA and Mathworks
    - Both interested me because they're both compiler companies. I ultimately
      chose NVIDIA because they were working on more interesting things.
    - **I had no idea it would become this important.** When I joined in 2022
      I thought I was there to focus on scientific computing and video games.

## Future thoughts

- How is programming like in the era of AI?
  - Coding is less relevant. I no longer write code directly. I just review it.
  - I now spend my time designing **whole features and systems**. This is
    something AI can't replace, at least not yet.

## Takeaways

- If you're not sure what you want to do, don't worry.
- Nurture your passions. Develop your skills.
- Be open to new directions.
- Have some faith in yourself. You're more capable than you think.
- Find a niche field within an industry.
- School and grades are not everything.
  - I interview lots of people. I really can't predict who's going to do well
    just from looking at their resume.
