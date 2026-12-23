# PipeIt : My CI/CD Pipeline



**🌐 Live Site:** [View PipeIt Website](https://kosinachi.github.io/pipeit/)

A CI/CD pipeline I built with **GitHub Actions** during PipeIt Weekend by **SKILL.SCH**.

Every change I push is automatically tested, a web page is generated using **my own custom GitHub Action**, and the result is deployed to GitHub Pages.

The pipeline also runs automatically every morning on a scheduled workflow.

---

## Project Overview

This project demonstrates how to automate testing, building, and deployment using GitHub Actions.

### How It Works

The pipeline can be triggered in three ways:

- A push to the `main` branch.
- A daily scheduled workflow.
- Manually using the GitHub Actions Run Workflow button.

Once triggered, the pipeline follows three main stages:

```text
Trigger (Push / Daily Schedule / Manual)
                  |
                  v
             TEST
       bash tests/check.sh
                  |
                  v
             BUILD
    Custom GitHub Action
    .github/actions/build-card
                  |
                  v
             DEPLOY
          GitHub Pages
                  |
                  v
           Live Website
```

Each stage depends on the successful completion of the previous stage, ensuring that broken changes are not deployed.

---

## Repository Structure

Here's an overview of the important files and their purposes:

| File / Directory                        | Description                                                                      |
| --------------------------------------- | -------------------------------------------------------------------------------- |
| `.github/workflows/hello.yml`           | My first workflow. Prints a message on every push.                               |
| `.github/workflows/ci.yml`              | Runs tests on every push and pull request.                                       |
| `.github/workflows/pipeline.yml`        | Main pipeline: tests, builds with my custom action, and deploys to GitHub Pages. |
| `.github/actions/build-card/action.yml` | My custom composite GitHub Action for building the status page.                  |
| `tests/check.sh`                        | Test script that checks whether the README contains a title.                     |

---

## My Custom GitHub Action

### `build-card`

One of the highlights of this project is my own reusable **composite GitHub Action**.

The action accepts two inputs:

| Input     | Required | Description                                |
| --------- | -------- | ------------------------------------------ |
| `name`    | Yes      | The name to display on the generated page. |
| `message` | No       | An optional custom message.                |

### What It Does

- Generates `site/index.html`.
- Displays the workflow run number.
- Includes the commit information and execution time.
- Adds a summary to the GitHub Actions run page.

### Example Usage

```yaml
- uses: ./.github/actions/build-card
  with:
    name: Your Name
    message: Built automatically by my own GitHub Action
```

This demonstrates how custom GitHub Actions can be created and reused to automate project tasks.

---

## What I Learned

Building this project helped me understand several important CI/CD concepts:

- **GitHub Actions Workflows:** How workflows live inside `.github/workflows` and respond to triggers such as `push`, `pull_request`, `schedule`, and `workflow_dispatch`.
- **Job Dependencies:** How the `needs:` keyword controls job execution order and prevents deployment when tests fail.
- **Custom Actions:** How to create and reuse my own GitHub Action with inputs and outputs.
- **Debugging:** How to inspect failed workflow logs, identify errors, and fix broken builds.
- **Continuous Deployment:** How to automatically publish a website to GitHub Pages.

---

## What I Would Add Next

There is always room to improve! Here are some of the things I'd like to implement next:

- [ ] Run checks on pull requests and protect the `main` branch.
- [ ] Add a second automated test.
- [ ] Publish my custom GitHub Action so other repositories can use it.

---

## About

Built by **Kosi** during [PipeIt Weekend](https://skill-sch.com/pipeit), organized by **SKILL.SCH**.

This project represents my hands-on learning experience with GitHub Actions, CI/CD automation, custom workflows, and automated deployment.

**Thanks for checking out my project!** ⭐

If you find it interesting, feel free to explore the repository and check out the [live website](https://kosinachi.github.io/pipeit/).
