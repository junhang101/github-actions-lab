# Tutorial 21 — GitHub Actions

**Name:** Yap Jun Hang  
**Matric Number:** 305763

## Objective

The objective of this tutorial is to understand the basic concepts of GitHub Actions, including workflows, jobs, and steps.

Through this tutorial, I learned how to:

- Understand the relationship between workflows, jobs, and steps.
- Create a GitHub Actions workflow using a YAML file.
- Configure multiple jobs in a workflow.
- Observe how independent jobs can run in parallel.
- Use the `needs` keyword to control job execution order.
- Understand how job dependencies affect workflow execution.

## Part A — Create a GitHub Repository

1. Create a new GitHub repository named `github-actions-lab`.
2. Clone the repository to the local computer.
3. Create the following directory structure:

```text
github-actions-lab/
└── .github/
    └── workflows/
        └── lab-actions.yml
```

## Part B — Create the First Workflow

Create the `lab-actions.yml` file inside `.github/workflows/`.

Add the following YAML configuration:

```yaml
name: Workflow vs Job vs Step Lab

on: push

jobs:
  job-one:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job One"

      - name: Step 2 - Print another message
        run: echo "This is Step 2 in Job One"

  job-two:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job Two"
```

### Explanation

- **Workflow:** The complete automated process triggered by a push event.
- **Job:** A group of steps executed on a GitHub-hosted runner.
- **Step:** An individual task or command executed within a job.

In this configuration, `job-one` and `job-two` are independent jobs. Therefore, GitHub Actions can execute them in parallel.

## Part C — Observe the Workflow Execution

1. Commit and push the workflow file to GitHub.
2. Navigate to the repository's **Actions** tab.
3. Select `Workflow vs Job vs Step Lab`.
4. Open the latest workflow execution.
5. Inspect the execution details of both jobs.

The workflow demonstrates that:

- Both jobs are triggered by the same push event.
- The two jobs can run independently and in parallel.
- Steps within the same job execute sequentially.

## Part D — Add a Job Dependency

Modify the workflow by adding `needs: job-one` under `job-two`.

The updated YAML configuration is:

```yaml
name: Workflow vs Job vs Step Lab

on: push

jobs:
  job-one:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job One"

      - name: Step 2 - Print another message
        run: echo "This is Step 2 in Job One"

  job-two:
    runs-on: ubuntu-latest
    needs: job-one
    steps:
      - name: Step 1 - Print message
        run: echo "Job Two runs after Job One"
```

### Explanation

The `needs: job-one` keyword creates a dependency between the two jobs.

As a result:

1. `job-one` executes first.
2. GitHub Actions waits for `job-one` to complete successfully.
3. `job-two` starts after `job-one` finishes.

This demonstrates how job dependencies can control the execution order of a workflow.

## Part E — Observe the Updated Workflow

1. Save the updated `lab-actions.yml` file.
2. Commit and push the changes to GitHub.
3. Open the repository's **Actions** tab.
4. Select the latest workflow execution.
5. Observe the execution order of `job-one` and `job-two`.

**Expected result:** `job-two` waits for `job-one` to complete before starting.

## Screenshot the Output

### 1. Initial Workflow Execution Overview

This screenshot shows the initial workflow execution with two independent jobs, `job-one` and `job-two`. Both jobs can run in parallel because no dependency is configured.

![Output 1 - Initial Workflow Execution Overview](screenshots/output_1.png)

### 2. Job One Execution Details

This screenshot shows the execution details of `job-one`, including its two sequential steps and their respective output messages.

![Output 2 - Job One Execution Details](screenshots/output_2.png)

### 3. Job Two Execution Details

This screenshot shows the execution details of `job-two`, including its step and the output message printed during execution.

![Output 3 - Job Two Execution Details](screenshots/output_3.png)

### 4. Workflow Execution with Job Dependency

This screenshot shows the updated workflow execution after adding `needs: job-one`. It demonstrates that `job-two` waits for `job-one` to complete before running.

![Output 4 - Workflow Execution with Job Dependency](screenshots/output_4.png)

## Conclusion

Through this tutorial, I learned the fundamental concepts of GitHub Actions workflows, jobs, and steps.

I also learned that independent jobs can run in parallel, while the `needs` keyword allows one job to depend on another job. This helps control the execution order and organize automated tasks in a GitHub Actions workflow.

## Link of YouTube References (at least five references)

| No. | YouTube Reference | Link |
|---|---|---|
| 1 | GitHub Actions Step by Step DEMO for Beginners – Automation Step by Step | [Watch Video](https://www.youtube.com/watch?v=ylEy4eLdhFs) |
| 2 | How to use GitHub Actions – GitHub for Beginners | [Watch Video](https://www.youtube.com/watch?v=BQrohJ3PT7I) |
| 3 | GitHub Actions Tutorial – From Zero to Hero | [Watch Video](https://www.youtube.com/watch?v=TLB5MY9BBa4) |
| 4 | CI/CD with GitHub Actions – Chris Ayers | [Watch Video](https://www.youtube.com/watch?v=Zd5wwL4AD7c) |
| 5 | CI/CD Made Easy with GitHub Actions – DevOps Vijay | [Watch Video](https://www.youtube.com/watch?v=qoalS5ae7fk) |
| 6 | Introduction to GitHub Actions – DevShare Academy | [Watch Video](https://www.youtube.com/watch?v=6FZEfoRlSXc) |
