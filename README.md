# GitHub Actions Lab - Dhruvi Jariwala

## Overview

This repository demonstrates the use of GitHub Actions workflows to automate software processes. Two workflows were created to showcase job dependencies and multi-platform execution.

---

## Workflow 1: Dependent Jobs Workflow

### Purpose
This workflow demonstrates how to control job execution order using the `needs` keyword.

### Trigger
- Runs on: `push`
- Branch: `main`

### Jobs
1. **build**
   - Simulates building the application.
2. **test**
   - Depends on `build`
   - Simulates running tests.
3. **deploy**
   - Depends on `test`
   - Simulates deployment.

### Key Concept Demonstrated
- `needs`: Creates job dependencies and enforces execution order.
- `runs-on`: Specifies the operating system for each job.

Execution Order:



---

## Workflow 2: Multi-Platform Testing

### Purpose
This workflow demonstrates running independent jobs simultaneously on different operating systems.

### Trigger
- Runs on: `pull_request`
- Branch: `main`

### Jobs
1. **ubuntu-job** → Runs on `ubuntu-latest`
2. **windows-job** → Runs on `windows-latest`
3. **macos-job** → Runs on `macos-latest`

Each job:
- Checks out the repository using `actions/checkout@v4`
- Prints OS information
- Runs an OS-specific command
- Creates and displays a simple file

### Key Concepts Demonstrated
- Parallel job execution (no `needs`)
- `runs-on` for multi-platform testing
- Use of GitHub-hosted runners
- Workflow triggers (`push`, `pull_request`)

---

## Challenges Faced

- Ensuring correct YAML indentation to avoid syntax errors.
- Understanding the difference between dependent jobs (`needs`) and independent jobs.
- Adjusting commands for Windows PowerShell vs Linux/macOS bash environments.

These challenges were resolved by validating YAML syntax and reviewing workflow logs in the Actions tab.

---

## Conclusion

This lab demonstrates:
- Job dependencies using `needs`
- Parallel execution across multiple platforms
- Workflow triggers and job configuration
- Automation using GitHub Actions
