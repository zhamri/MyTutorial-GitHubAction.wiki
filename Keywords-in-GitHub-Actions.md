## 1. Workflow-Level Keywords
| Keyword       | Purpose                            |
| ------------- | ---------------------------------- |
| `name`        | Name of the workflow               |
| `on`          | Event that triggers the workflow   |
| `permissions` | Access rights for workflow         |
| `env`         | Global environment variables       |
| `defaults`    | Default shell or working directory |
| `concurrency` | Control parallel runs              |


## 2. Event Keywords (on)
| Keyword             | Purpose            |
| ------------------- | ------------------ |
| `push`              | Trigger on push    |
| `pull_request`      | Trigger on PR      |
| `workflow_dispatch` | Manual trigger     |
| `schedule`          | Cron-based trigger |
| `release`           | Trigger on release |


## 3. Job-Level Keywords
| Keyword             | Purpose               |
| ------------------- | --------------------- |
| `jobs`              | Define all jobs       |
| `runs-on`           | Runner environment    |
| `needs`             | Job dependency        |
| `timeout-minutes`   | Max job time          |
| `if`                | Conditional execution |
| `strategy`          | Matrix builds         |
| `continue-on-error` | Allow failure         |


## 4. Step-Level Keywords
| Keyword | Purpose               |
| ------- | --------------------- |
| `steps` | List of steps         |
| `name`  | Step name             |
| `run`   | Execute shell command |
| `uses`  | Use an action         |
| `with`  | Inputs for an action  |
| `env`   | Step-level variables  |
| `id`    | Step identifier       |
| `shell` | Shell type            |


## 5. Action Keywords
| Keyword | Purpose             |
| ------- | ------------------- |
| `uses`  | Reference an action |
| `with`  | Action parameters   |


## 6. Secrets & Context Keywords
| Keyword   | Purpose               |
| --------- | --------------------- |
| `secrets` | Secure secrets        |
| `github`  | GitHub context        |
| `env`     | Environment variables |
| `vars`    | Repository variables  |


## 7. Expression & Control Keywords
| Keyword       | Purpose           |
| ------------- | ----------------- |
| `if`          | Conditional logic |
| `always()`    | Always run        |
| `success()`   | Run on success    |
| `failure()`   | Run on failure    |
| `cancelled()` | Run if cancelled  |


## 8. Artifact Keywords
| Keyword                     | Purpose        |
| --------------------------- | -------------- |
| `actions/upload-artifact`   | Upload files   |
| `actions/download-artifact` | Download files |
| `path`                      | File location  |
| `name`                      | Artifact name  |


## 9. Matrix & Strategy Keywords (Advanced)
| Keyword     | Purpose               |
| ----------- | --------------------- |
| `strategy`  | Define build strategy |
| `matrix`    | Multiple environments |
| `include`   | Add matrix values     |
| `exclude`   | Remove matrix values  |
| `fail-fast` | Stop on failure       |


## 10. Common Reserved Runner Labels
| Keyword          | Purpose        |
| ---------------- | -------------- |
| `ubuntu-latest`  | Linux runner   |
| `windows-latest` | Windows runner |
| `macos-latest`   | macOS runner   |


