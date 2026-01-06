## Part A: Repository Setup
1. Create a new GitHub repository
- Name: github-actions-lab
- Public repository
- Add a README file

2. Inside the repository, create this folder:
```
.github/workflows/
```
3. Create a file named:
```
lab-actions.yml
```

## Part B: Create Your First Workflow
Paste the following code into `lab-actions.yml`:
```yml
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
>Commit and push the file.

## Part C: Observe the Execution
1. Go to Actions tab in GitHub
2. Click the running workflow
3. Observe:
   - The workflow name
   - Two jobs running in parallel
   - Steps executing top to bottom inside each job

## Part D: Add Job Dependency
Now modify job-two so it runs after job-one. Update the file:
```yml
job-two:
  needs: job-one
  runs-on: ubuntu-latest
  steps:
    - name: Step 1 - Print message
      run: echo "Job Two runs after Job One"
```
>Commit and push again.

## Part E: Compare Results
You should now observe:
- job-one runs first
- job-two waits until job-one finishes