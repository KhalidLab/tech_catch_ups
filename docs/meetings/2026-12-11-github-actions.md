---
tags:
  - Tooling
  - CI/CD
---

# 2026-12-11 — GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker

## Resource watched

**Title:** [
GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker](https://www.youtube.com/watch?v=R8_veQiYBjI)

**Type:** Video

## Summary and takeaways

GitHub Actions is a powerful toolset for automating and maintaining code projects. There are similar frameworks on other platforms such as GitLab.

- Probably the most common use for Actions is to implement an automated continuous integration and continuous delivery pipeline (CI/CD; build-test-deploy pipeline). 

- GitHub Actions workflows are defined in `.yaml` files and stored under `.github/workflows` directory in a repository. A project can have many workflows triggered on various kinds of events (Issue being raised, new collaborator joining, pull-request or commit etc.)

- There are ready-to use action templates hosted on GitHub for common tasks (such is linking a Python application, creating a Docker image etc.) and they can be conveniently called from the `.yaml` file. 

- A good starting point apart from the tutorial is to look for some relevant projects and see how they implement their pipelines.


## Resources

- [GitHub Actiobs Docs](https://docs.github.com/en/actions/get-started/understand-github-actions) — get started with documentation and tutorials from GitHub.
- [Workflows in MDanalysis repository](https://github.com/MDAnalysis/mdanalysis/tree/develop/.github/workflows) — examples of workflows in a mature and widely used project.
