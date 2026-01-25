# CI/CD Workflows Documentation

This document describes the GitHub Actions workflows used in this repository for continuous integration and deployment.

---

## 1. Build Workflow (`.github/workflows/main.yaml`)

### Flow Diagram

```mermaid
flowchart TD
    A[Push to repository] --> B[Checkout code]
    B --> C[Configure AWS Credentials]
    C --> D[Set outputs (short SHA)]
    D --> E[Login to Amazon ECR]
    E --> F[Build, tag, and push Lambda image to ECR]
```

### Description
- **Trigger:** On every push.
- **Jobs:**
  - **build_and_push_image:**
    - Checks out the code.
    - Configures AWS credentials using secrets.
    - Gets the short SHA of the commit.
    - Logs in to Amazon ECR.
    - Builds, tags, and pushes a Docker image for Lambda to ECR.

---

## 2. Test Workflow (`.github/workflows/test.yaml`)

### Flow Diagram

```mermaid
flowchart TD
    A[Push to repository] --> B[lambda_tests]
    B --> B1[Checkout code]
    B1 --> B2[Install Python dependencies]
    B2 --> B3[Run Python tests (pytest)]

    A --> C[terraform_tests]
    C --> C1[Checkout code]
    C1 --> C2[Install Terraform]
    C2 --> C3[Install Go]
    C3 --> C4[Go Tidy]
    C4 --> C5[Go Mod Download]
    C5 --> C6[Go Mod Verify]
```

### Description
- **Trigger:** On every push.
- **Jobs:**
  - **lambda_tests:**
    - Checks out the code.
    - Installs Python and test dependencies.
    - Runs Python tests using pytest.
  - **terraform_tests:**
    - Checks out the code.
    - Installs Terraform and Go.
    - Runs Go module tidy, download, and verify commands to ensure Go dependencies are correct.

---

## Usage Notes
- These workflows run automatically on every push.
- Ensure required secrets (e.g., `AWS_ROLE_TO_ASSUME`, `AWS_REGION`, `ECR_REGISTRY`, `ECR_REPOSITORY`) are set in your repository settings.
- The build workflow handles Docker image creation and deployment to AWS ECR.
- The test workflow runs both Python and Go/Terraform tests to validate code and infrastructure.
