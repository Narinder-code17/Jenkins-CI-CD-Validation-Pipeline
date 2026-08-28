# Jenkins CI/CD Validation Pipeline

## 📌 Project Overview

This project demonstrates a hands-on Continuous Integration (CI) pipeline using GitHub and Jenkins.

The pipeline automatically retrieves source code from GitHub and validates application changes through separate stages:

**Checkout → Build → Test → Validation**

A GitHub Webhook is configured to automatically notify Jenkins whenever changes are pushed to the repository.

The project also demonstrates a complete real-world CI troubleshooting workflow by:

- Introducing a controlled validation error
- Observing the failed Jenkins pipeline
- Analyzing the Jenkins Console Output
- Identifying the root cause
- Fixing the issue
- Pushing the correction to GitHub
- Automatically triggering Jenkins again
- Verifying the final successful pipeline

---

## 🎯 Objectives

The objectives of this hands-on activity are:

1. Create a GitHub repository for the application.
2. Connect the GitHub repository with Jenkins.
3. Configure a GitHub Webhook.
4. Create a Jenkins Declarative Pipeline.
5. Implement separate pipeline stages:
   - Checkout
   - Build
   - Test
   - Validation
6. Push a new change to GitHub.
7. Verify that Jenkins automatically starts the pipeline.
8. Introduce a controlled error into the project.
9. Observe the failed Jenkins build.
10. Analyze the Jenkins Console Output.
11. Identify the issue causing the failure.
12. Fix the error.
13. Run the pipeline again.
14. Verify successful execution.
15. Document the complete failure → troubleshooting → resolution process.

---

## 🛠️ Technologies and Tools

| Technology / Tool | Purpose |
|---|---|
| GitHub | Source code repository |
| Git | Version control |
| Jenkins | CI/CD automation |
| Jenkins Pipeline | Automated CI workflow |
| Jenkinsfile | Pipeline as Code |
| GitHub Webhook | Automatic pipeline triggering |
| HTML | Sample application |
| PowerShell | Git and project management |
| Cloudflare Tunnel | Exposing local Jenkins to GitHub |

---

## 🔗 GitHub Repository

**Repository:** [Jenkins-CI-CD-Validation-Pipeline](https://github.com/Narinder-code17/Jenkins-CI-CD-Validation-Pipeline)

The repository contains the application source code, Jenkinsfile, troubleshooting documentation, README documentation, and screenshot evidence.

---

## 📂 Project Structure

    Jenkins-CI-CD-Validation-Pipeline/
    │
    ├── app/
    │   └── index.html
    │
    ├── docs/
    │   └── troubleshooting-summary.md
    │
    ├── screenshots/
    │   ├── 01-github-repository.png
    │   ├── 02-github-jenkins-integration.png
    │   ├── 03-github-webhook-success.png.png
    │   ├── 04-successful-pipeline.png
    │   ├── 05-validation-stage.png
    │   ├── 05-validation-stage1.png
    │   ├── 06-validation-stage.png
    │   ├── 07-failed-pipeline .png
    │   ├── 07-failed-pipeline1.png
    │   ├── 08-failed-console-output.png
    │   ├── 09-fixed-pipeline-success.png
    │   └── 10-final-validation-success.png
    │
    ├── Jenkinsfile
    └── README.md

---

# 1. GitHub Repository Setup

A GitHub repository was created to store the application source code and Jenkins pipeline configuration.

The repository contains:

- `app/index.html`
- `Jenkinsfile`
- `README.md`
- `docs/troubleshooting-summary.md`
- `screenshots/`

### Evidence

![GitHub Repository](screenshots/01-github-repository.png)

---

# 2. GitHub–Jenkins Integration

Jenkins was configured to connect to the GitHub repository using Git Source Code Management.

The repository URL was configured in Jenkins and the required GitHub credentials were configured using Jenkins Credentials.

The configured branch was:

    */main

Jenkins successfully connected to the GitHub repository, fetched the source code, and checked out the `main` branch during pipeline execution.

### Evidence

![GitHub Jenkins Integration](screenshots/02-github-jenkins-integration.png)

---

# 3. GitHub Webhook Configuration

A GitHub Webhook was configured to notify Jenkins whenever changes were pushed to the repository.

The webhook configuration used:

    Content-Type: application/json
    Event: Push

A Cloudflare Quick Tunnel was used to expose the locally running Jenkins server so that GitHub could communicate with Jenkins.

The communication flow was:

    GitHub
       ↓
    GitHub Webhook
       ↓
    Cloudflare Tunnel
       ↓
    Local Jenkins
       ↓
    Jenkins Pipeline

The webhook delivery was successfully received by Jenkins.

### Evidence

![GitHub Webhook Success](screenshots/03-github-webhook-success.png.png)

---

# 4. Jenkins CI Pipeline

The CI pipeline was implemented using a Declarative Jenkinsfile.

The pipeline contains the required stages:

    Checkout
       ↓
    Build
       ↓
    Test
       ↓
    Validation
       ↓
    Post Actions

---

## Stage 1 — Checkout

The Checkout stage retrieves the latest source code from the GitHub repository.

Jenkins performs the following operations:

- Connects to GitHub
- Fetches the repository
- Checks out the `main` branch
- Makes the source code available in the Jenkins workspace

Example output:

    Checking out source code from GitHub...

---

## Stage 2 — Build

The Build stage verifies that the required application file is available.

The application file is:

    app/index.html

If the file exists, the build completes successfully.

Example output:

    Application build completed successfully.

---

## Stage 3 — Test

The Test stage verifies that the application file exists.

Successful output:

    TEST PASSED: Application file exists.

If the application file is missing, the Test stage returns an error and the pipeline stops.

---

## Stage 4 — Validation

The Validation stage provides an additional quality check before the pipeline is considered successful.

The validation checks whether:

    app/index.html

exists in the Jenkins workspace.

Successful output:

    VALIDATION PASSED: Required application file is available.

---

# 5. Successful Pipeline Execution

The initial Jenkins pipeline execution completed successfully.

The pipeline stages completed successfully:

    Checkout SCM ✓
    Checkout ✓
    Build ✓
    Test ✓
    Validation ✓
    Post Actions ✓

The final Jenkins result was:

    Finished: SUCCESS

### Evidence

![Successful Pipeline](screenshots/04-successful-pipeline.png)

---

# 6. Additional Validation Stage

A separate **Validation** stage was implemented in addition to the Build and Test stages.

The purpose of this stage is to provide an additional quality gate and confirm that the required application file is available before the pipeline finishes.

Successful validation output:

    Running validation checks...
    VALIDATION PASSED: Required application file is available.

### Evidence

![Validation Stage](screenshots/06-validation-stage.png)

---

# 7. Controlled Error Introduction

To demonstrate CI/CD failure handling, a controlled error was intentionally introduced into the Validation stage.

The actual application file in the repository is:

    app/index.html

The Validation stage was intentionally changed to check for:

    app/missing.html

The file `missing.html` does not exist.

Therefore, the Validation stage was expected to fail.

This controlled error simulates a configuration or validation mistake that can occur during real-world CI/CD development.

---

# 8. Failed Pipeline

After introducing the controlled error, the change was committed and pushed to GitHub.

Jenkins retrieved the updated Jenkinsfile and executed the pipeline.

The following stages completed successfully:

    Checkout SCM ✓
    Checkout ✓
    Build ✓
    Test ✓

The Validation stage failed:

    Validation ✗

The Jenkins build result was:

    Finished: FAILURE

### Evidence

![Failed Pipeline](screenshots/07-failed-pipeline1.png)

---

# 9. Failure Analysis

The Jenkins Console Output was inspected to identify the reason for the failed build.

The Validation stage was checking:

    if exist app\missing.html

Because the file did not exist, Jenkins displayed:

    VALIDATION FAILED: Required application file is missing.

The script returned:

    script returned exit code 1

The final pipeline result was:

    Finished: FAILURE

### Root Cause

The root cause was an incorrect file path in the Validation stage.

The pipeline was checking for:

    app\missing.html

instead of the actual application file:

    app\index.html

### Evidence

![Failed Console Output](screenshots/08-failed-console-output.png)

---

# 10. Troubleshooting Process

The failure was analyzed using the Jenkins Stage View and Console Output.

### Step 1 — Identify the Failed Stage

The Jenkins pipeline showed:

    Checkout SCM ✓
    Checkout ✓
    Build ✓
    Test ✓
    Validation ✗

This confirmed that the failure occurred specifically in the Validation stage.

### Step 2 — Inspect Console Output

The Console Output showed:

    VALIDATION FAILED: Required application file is missing.

### Step 3 — Locate the Validation Command

The Console Output showed that Jenkins was checking:

    app\missing.html

### Step 4 — Compare With the Repository

The actual application file in the repository was:

    app\index.html

### Step 5 — Identify the Root Cause

The Validation stage contained an incorrect file name.

Therefore, the failure was caused by an incorrect validation path.

---

# 11. Error Resolution

The incorrect validation path was corrected.

### Incorrect Path

    app\missing.html

### Correct Path

    app\index.html

The corrected Validation stage is:

    stage('Validation') {
        steps {
            echo 'Running validation checks...'
            bat '''
            if exist app\\index.html (
                echo VALIDATION PASSED: Required application file is available.
            ) else (
                echo VALIDATION FAILED: Required application file is missing.
                exit /b 1
            )
            '''
        }
    }

The corrected Jenkinsfile was committed and pushed to GitHub.

---

# 12. Final Successful Pipeline

After fixing the validation path, the corrected code was pushed to GitHub.

The GitHub Webhook triggered Jenkins automatically and a new pipeline execution started.

The final pipeline successfully completed:

    Checkout SCM ✓
    Checkout ✓
    Build ✓
    Test ✓
    Validation ✓
    Post Actions ✓

The final result was:

    Finished: SUCCESS

### Evidence

![Fixed Pipeline Success](screenshots/09-fixed-pipeline-success.png)

---

# 13. Final Validation Evidence

The final Jenkins execution confirmed that all required pipeline stages completed successfully.

    Start
      ↓
    Checkout SCM ✓
      ↓
    Checkout ✓
      ↓
    Build ✓
      ↓
    Test ✓
      ↓
    Validation ✓
      ↓
    Post Actions ✓
      ↓
    End

### Evidence

![Final Validation Success](screenshots/10-final-validation-success.png)

---

# 14. Complete CI/CD Workflow

The complete implemented workflow is:

    Developer
        ↓
    Modify Application / Pipeline
        ↓
    Git Commit
        ↓
    Git Push
        ↓
    GitHub Repository
        ↓
    GitHub Webhook
        ↓
    Cloudflare Tunnel
        ↓
    Jenkins
        ↓
    Checkout
        ↓
    Build
        ↓
    Test
        ↓
    Validation
        ↓
    Pipeline Result

For a successful change:

    Pipeline Result → SUCCESS

For the controlled error:

    Pipeline Result → FAILURE
            ↓
    Console Output Analysis
            ↓
    Root Cause Identification
            ↓
    Fix
            ↓
    Git Push
            ↓
    Jenkins Automatic Trigger
            ↓
    Pipeline Result → SUCCESS

---

# 15. Failure → Troubleshooting → Resolution Summary

| Phase | Result | Description |
|---|---|---|
| Initial Pipeline | SUCCESS | All CI stages completed successfully |
| Controlled Error | FAILURE | Validation checked for an incorrect file |
| Failed Stage | Validation | Required file was not found |
| Console Analysis | Identified | Console Output showed the validation failure |
| Root Cause | Identified | Incorrect `missing.html` path |
| Fix | Completed | Validation path changed to `index.html` |
| GitHub Push | Completed | Corrected Jenkinsfile pushed to GitHub |
| Automatic Trigger | Verified | GitHub Webhook triggered Jenkins |
| Final Pipeline | SUCCESS | All stages completed successfully |

---

# 16. Troubleshooting Summary

### Problem

The Jenkins Validation stage failed after a controlled error was introduced.

### Error Message

    VALIDATION FAILED: Required application file is missing.

### Root Cause

The Validation stage was checking for:

    app/missing.html

instead of:

    app/index.html

### Solution

The incorrect validation path was replaced with:

    app/index.html

### Verification

The corrected Jenkinsfile was committed and pushed to GitHub.

The GitHub Webhook automatically triggered Jenkins.

The pipeline then completed successfully:

    Checkout ✓
    Build ✓
    Test ✓
    Validation ✓

Final result:

    Finished: SUCCESS

---

# 17. Key Learning Outcomes

Through this hands-on activity, the following concepts were demonstrated:

- GitHub repository management
- Git version control
- GitHub–Jenkins integration
- Jenkins job configuration
- Declarative Jenkins Pipeline
- Jenkinsfile and Pipeline as Code
- Checkout stage
- Build stage
- Test stage
- Additional Validation stage
- GitHub Webhook configuration
- Automatic Jenkins pipeline triggering
- Controlled CI/CD failure simulation
- Jenkins Console Output analysis
- Root-cause identification
- CI/CD troubleshooting
- Error resolution
- Re-running and validating a corrected pipeline
- Maintaining screenshot-based project evidence

---

# 18. Conclusion

This hands-on activity successfully demonstrated a complete CI validation workflow using **GitHub and Jenkins**.

The pipeline retrieves source code from GitHub and validates the application through separate **Checkout, Build, Test, and Validation** stages.

A GitHub Webhook was configured to automatically trigger Jenkins whenever changes were pushed to the repository.

A controlled validation error was intentionally introduced to simulate a real-world CI/CD failure. The Jenkins Console Output was analyzed, the failed Validation stage was identified, and the root cause was determined to be an incorrect file path.

The issue was corrected by changing:

    app/missing.html

to:

    app/index.html

After pushing the fix to GitHub, the webhook automatically triggered Jenkins again and the complete pipeline successfully finished.

The complete failure → troubleshooting → resolution workflow was successfully demonstrated.

---

# 19. Screenshot Evidence

| No. | Evidence | Screenshot |
|---:|---|---|
| 1 | GitHub Repository | [View Screenshot](screenshots/01-github-repository.png) |
| 2 | GitHub–Jenkins Integration | [View Screenshot](screenshots/02-github-jenkins-integration.png) |
| 3 | GitHub Webhook Success | [View Screenshot](screenshots/03-github-webhook-success.png.png) |
| 4 | Successful Pipeline | [View Screenshot](screenshots/04-successful-pipeline.png) |
| 5 | Validation Stage Evidence | [View Screenshot](screenshots/05-validation-stage.png) |
| 6 | Additional Validation Stage | [View Screenshot](screenshots/06-validation-stage.png) |
| 7 | Failed Pipeline | [View Screenshot](screenshots/07-failed-pipeline1.png) |
| 8 | Failed Console Output | [View Screenshot](screenshots/08-failed-console-output.png) |
| 9 | Fixed Pipeline Success | [View Screenshot](screenshots/09-fixed-pipeline-success.png) |
| 10 | Final Validation Success | [View Screenshot](screenshots/10-final-validation-success.png) |

---

# 20. Activity Submission Checklist

| Requirement | Status |
|---|---|
| GitHub Repository Link | ✅ Completed |
| GitHub Webhook Screenshot | ✅ Completed |
| Successful Pipeline Screenshot | ✅ Completed |
| Failed Pipeline Screenshot | ✅ Completed |
| Console Output Screenshot | ✅ Completed |
| Additional Validation Stage Screenshot | ✅ Completed |
| Troubleshooting Summary | ✅ Completed |
| Error Resolution | ✅ Completed |
| Final Successful Pipeline | ✅ Completed |

---

## 👨‍💻 Project Status

**Project:** Jenkins CI/CD Validation Pipeline

**Status:** Completed

**Branch:** `main`

**Pipeline Type:** Declarative Jenkins Pipeline

**Final Build Result:** `SUCCESS`

**Failure Scenario:** Successfully demonstrated

**Troubleshooting:** Successfully completed

**Error Resolution:** Successfully verified

**Automatic Webhook Trigger:** Successfully verified