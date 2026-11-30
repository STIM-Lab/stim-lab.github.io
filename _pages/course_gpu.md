---
title: "ECE 6340 - Parallel and Heterogeneous Computing"
layout: single
classes: wide
permalink: /course_gpu/
author_profile: false


topics:
  - name: Intro to Parallel Computing
    material: |-
      [**Course Introduction**](/assets/pdf/par/A-1-intro.pdf)  
      *Discussion of course expectations and resources*  
      <span class="material-divider"></span>
      [**Processor-Level Parallelism**](/assets/pdf/par/A-2-processor-level.pdf)  
      *Limitations on automated parallelism*  
      [(PDF) HW 1](/assets/pdf/par/homework/01-instruction-level-parallelism.pdf): Instruction-level dependencies and speedup  
      <span class="material-divider"></span>
      [**Software Development Platforms**](/assets/pdf/par/A-3-development.pdf)  
      *Useful platforms for building heterogeneous software*  
      [(C++) PA 1](https://codeberg.org/stimlab/phc-pa1-mie): Validate your build platform with a parallel Mie simulation  

  - name: Profiling and Memory
    material: |-
      [**B.1 Memory**](/assets/pdf/par/B-1-memory.pdf)  
      *Discussion of basic memory architecture, specifically as it relates to speed and
      parallelism. This includes memory instructions, caches and caching
      strategies, as well as how processors address memory latency with
      hyperthreading.*  
      [(PDF) HW 2](/assets/pdf/par/homework/02-vocabulary.pdf): Paradigms and memory (vocabulary)  
      [(PDF) HW 3](/assets/pdf/par/homework/03-caching.pdf): Cache planning
      <span class="material-divider"></span>
      [**B.2 CPU Profiling**](https://slides.com/stim-lab/pa-c-2-profiling)  
      Describes basic CPU timing, including high-resolution timers available in
      C++. This lecture also covers different debugging and optimization methods, with a focus
      on debugging via tracing and profiling using sampling.  
      [(C++) Profiling Demo](https://codeberg.org/stimlab/par-demo-specialfuncs): Debugging symbols, tracing, and sampling  
  
  - name: Parallel Problems
    material: |-
      **C.1 Ray Tracing**  
      *This lecture provides an overview of ray tracing, including its history and 
      challenges with parallelization.*  
      [**C.1a Path Tracing Implementation**](https://slides.com/stim-lab/pa-c-1a-pathtracing)  
      *We cover the basic mathematics behind path tracing - a method for solving
      the ray tracing problem using Monte-Carlo integration. I'll discuss algorithms for
      implementing a path tracer as a class module.*  
      [(C++) PA2: Ray Tracing](https://codeberg.org/stimlab/par-raytrace): Starting code for PA2 - PA4  
      <span class="material-divider"></span>
      **Fluid Dynamics**  
      **N-Body Simulations**  

  - name: Multithreading
    material: |-
      [**D.1 C++ Multithreading**](https://slides.com/stim-lab/d-1-multithreading)  
      *Using C++ std::thread with callback functions*  
      [(PDF) HW 4](/assets/pdf/par/homework/04-multithreading.pdf)  
      **Multithreading Strategies**  
      *Strategies for basic parallelization in ray tracing, fluid dynamics, and n-body simulations*  
      [**D.2 Heat Equation**](https://slides.com/stim-lab/d-2-heat-equation)  
      *Case study in parallelizing partial differential equations*  
      [(PDF) HW 5](/assets/pdf/par/homework/05-diffusion.pdf)  
      **Thread Optimization**  
      *Discussion of how to optimize parallel applications*  
      [**D.4 OpenMP**](https://slides.com/stim-lab/d-4-openmp)  
      *OpenMP programming in C/C++**  
      

  - name: Graphics Processing Units
    material: |-
      [**E.1 Graphics Processors**](https://slides.com/stim-lab/e-1-gpus)  
      *Evolution and architecture of GPUs*  
      [**E.2 CUDA Application Programming Interface**](https://slides.com/stim-lab/e-2-cuda-api)  
      *API calls for querying devices and accessing global memory*  
      [**E.3 CUDA API Libraries**](https://slides.com/stim-lab/e-3-cuda-libraries)  
      *NVIDIA GPU implementations of common numerical libraries and Thrust*  
      [**E.4 CUDA Threads and Kernels**](https://slides.com/stim-lab/e-4-cuda-programming)  
      *CUDA language and how kernels are implemented and run on GPUs*  
      [(PDF) HW 6](/assets/pdf/par/homework/06-cuda.pdf): CUDA language and API  
      [**E.5 CUDA Global Memory**](https://slides.com/stim-lab/e-5-cuda-global-memory)  
      *Managing global memory fetches through memory instructions and transactions*  
      [(PDF) HW 7](/assets/pdf/par/homework/07-cuda-grids.pdf): CUDA grids  
      [**E.6 CUDA Shared Memory**](https://slides.com/stim-lab/e-6-cuda-shared-memory)  
      *Allocating, declaring, and accessing shared memory on a GPU*  
      [**E.7 Multi-GPU API**](https://slides.com/stim-lab/e-7-cuda-multi-gpu)  
      *Running algorithms across multiple GPUs*  

  - name: Course Wrap-Up
    material: |-
      [**F.1 Heterogeneous Programming**](https://slides.com/stim-lab/f-1-heterogeneous-programming)  
      *Programming heterogeneous systems using OpenCL, and using GPUs in MATLAB and Python*  
  
---

<img title="a title" alt="AMD Radeon RX 6000 die shot" src="/assets/images/courses/ece6360_header.jpg">


### Office Appointments
W324 Engineering Building 1
Online and In-Person appointments via [Calendly](https://calendly.com/mayerich/office)

### Syllabus
[Fall 2026](https://uh.simplesyllabus.com/doc/qa553f8tr/Fall-2026-ECE-6360-18162-Parallel-Algorithms-for-GPUs-and-Heterogeneous-Systems?mode=view)


## Course Outline and Lectures

<head>
<table>
	<thead>
		<tr class="header">
		<th>Topic</th>
		<th>Lectures and Coursework</th>
		</tr>
	</thead>
	<tbody>
	{% for t in page.topics %}
		<tr>
			<td markdown="span"><b>{{t.name}}</b></td>
			<td markdown="span">{{t.material}}</td>
		</tr>
	{% endfor %}
	</tbody>
</table>
</head>