---
tags:
  - Research Computing
  - Scientific Computing
---

# 20206-11-27 — Introducing snakemake

## Resource watched

**Title:** [Introducing snakemake](https://www.youtube.com/watch?v=NNPBDOBHlxo)

**Type:** Video

## Summary and takeaways

- Snakemake is a workflow management system. Computational workflow is a multi-step (and often multi-code and multi-tool) data analysis or data handling pipelines ([see exmplanation](https://everse.software/RSQKit/computational_workflows)). 

- I.e. instead of having a bunch of scripts in your project to run different steps (system assembly, simulation, postprocessing, various analysis stages) - you can organise them into a workflow. 

- Benefits of using Snakemake (or any workflow management system) include: reproducibility, scalability (multiple cores on a local machine or task management on clusters), automatically deployment, provenance.


**Key ideas for snakemake:**

  - snakemake reads a `Snakefile`, which defines `rules`, each `rule` has inputs, outputs and execution instruction, which can be a call to shell or Python code.
  
  - snakemake works out sequence of rules given the specified `target`

- Snakemake is not the only workflow management system. There are other systems, which may be more beneficial for particular data flow strategies and computer architectures. [Common Workflow Languae](https://www.commonwl.org/user_guide/introduction/quick-start.html#hello-world) is an example of a widely-used cross-platform workflow management approach.

- All workflow manager operate under the [Directed Acyclic Graph model](https://www.workflows.guru/workflow-types/dags-workflows) to organise and decipher the sequence of tasks.


## Resources

- [Snakemake docs](https://snakemake.readthedocs.io/en/stable/) — documentation for snakemake, lot's of helpful advice and they have their own tutorials.

- [Workflows. Intro course from Archer2](https://www.archer2.ac.uk/training/courses/260427-workflows/) — this is a more general but very informative course on workflow systems from Archer2. The materials are still available to watch/download.

- [Tutorial for snakemake with MD data](https://github.com/Aleksandr-biochem/snakemake_md_tutorial) — this covers all the key features that you need to quick start using snakemake in your work.

