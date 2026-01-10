# GitHub K8s CI/CD Onboarding Service

> **Automated Onboarding for Kubernetes Microservices**

This repository hosts the **Onboarding Service**, a centralized automation tool designed to bootstrap microservices with a standardized CI/CD pipeline and Helm chart configuration.

By running this workflow, you can instantly provision a target repository with all the necessary configuration to build, push, and deploy to Kubernetes using our shared templates.

---

## 🚀 Key Features

*   **One-Click Onboarding**: Manually triggerable workflow to setup any repository.
*   **Standardized Charts**: Injects a production-ready Helm chart (`app-chart`).
*   **Layered CI/CD**: Sets up L1 (PR), L2 (Push), and L3 (Deploy) caller workflows.
*   **Idempotent**: Safe to run multiple times; checks for existing branches and PRs to avoid duplication.

## 🛠️ How It Works

1.  **Checkout**: The workflow checks out the [Templates Repository](https://github.com/haimazulay/github-k8s-cicd-templates) to retrieve the latest charts and workflow definitions.
2.  **Clone Target**: It clones the specified `target_repo`.
3.  **Inject Files**:
    *   Copies `helm/app-chart` to the target.
    *   Creates `.github/workflows/l1-pr.yml` (Pull Request checks).
    *   Creates `.github/workflows/l2-push.yml` (Build & Publish).
    *   Creates `.github/workflows/l3-merge.yml` (Deployment).
4.  **Pull Request**: A new branch `ci-cd-onboarding` is pushed, and a Pull Request is automatically opened in the target repository for review.

## 📖 Usage

### Triggering the Workflow

1.  Go to the **Actions** tab in this repository.
2.  Select the **"Onboard repository to Kubernetes CI/CD"** workflow.
3.  Click **Run workflow**.
4.  Fill in the inputs:

| Input | Required | Description | Example |
| :--- | :---: | :--- | :--- |
| `target_repo` | ✅ | Full repository name (owner/repo) | `haimazulay/my-microservice` |
| `base_branch` | ❌ | Base branch to open the PR against (default: `main`) | `main` |

### Post-Onboarding

Once the workflow finishes:
1.  Navigate to the **Target Repository**.
2.  Review the newly created **Pull Request**.
3.  **Merge** the PR to activate the CI/CD pipelines.

## 📂 Repository Structure

```text
.
├── .github/workflows/
│   └── onboard-repo.yml    # Main automation logic
├── README.md               # This documentation
└── ...
```

## 🔐 Permissions

This workflow requires a **Personal Access Token (PAT)** or GitHub App token with the following permissions on the *target* repository:
*   `contents: write` (to push the branch)
*   `pull-requests: write` (to open the PR)

The token must be stored in secrets as `ONBOARDING_TOKEN`.