## What is GitHub Actions?
GitHub Actions is a CI/CD (Continuous Integration & Continuous Deployment) platform built into GitHub. It automates tasks like building, testing, and deploying code whenever something happens in a repository.

## Core Concepts
### 1. Workflow
- A workflow is an automated process.
- Stored in `.github/workflows/*.yml`
- Triggered by events (push, pull request, release, schedule).

```
name: Build and Test
on: [push, pull_request]
```
>A workflow is like the full course assessment plan.

### 2. Events
Common triggers:
- push
- pull_request
- workflow_dispatch (manual)
- schedule (cron)
- release

### 3. Jobs
- A workflow contains one or more jobs
- Jobs run in parallel by default
- Can depend on each other using needs
```
jobs:
  build:
    runs-on: ubuntu-latest
```
>A job is like a coursework component (Quiz, Assignment, Project).

### 4. Steps
- Jobs are made of steps
- Each step runs a command or an action in sequence
```
steps:
  - uses: actions/checkout@v4
  - run: mvn test
```
>A step is like an individual marking activity (compile, test, zip files).

### 5. Actions
Reusable automation units:
- Official actions (e.g., checkout, setup-java)
- Community actions
- Custom actions

Popular ones:
- actions/checkout
- actions/setup-java
- actions/setup-node
- docker/build-push-action

## Runners (Execution Environment)
🔸 GitHub-Hosted Runners
- ubuntu-latest (most common)
- windows-latest
- macos-latest

🔸 Self-Hosted Runners
(Run on your own server)

Useful for:
- On-premise servers
- University infrastructure
- Special software requirements

## Environment Variables & Secrets
🔐 Secrets  
Stored securely in:  
Repository → Settings → Secrets and variables

```
env:
  DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
```

## CI vs CD
| CI (Continuous Integration) | CD (Continuous Deployment) |
| --------------------------- | -------------------------- |
| Build code                  | Deploy application         |
| Run tests                   | Push Docker image          |
| Code quality checks         | Deploy to server/cloud     |

## Example
```yaml
name: Java CI

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
      - run: mvn test
```

## Summary
```
Workflow
 ├── Job 1
 │    ├── Step 1
 │    ├── Step 2
 │    └── Step 3
 └── Job 2
      ├── Step 1
      └── Step 2
```

## Execution Rules
| Level    | Execution Rule      |
| -------- | ------------------- |
| Workflow | Triggered by event  |
| Job      | Parallel by default |
| Step     | Sequential only     |

>A workflow defines the entire automation process, a job represents a major phase executed on a runner, and a step is a single command or action executed sequentially within a job.

