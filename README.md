# Spring Boot CI/CD Starter

A tiny Java 21 + Spring Boot REST API created for learning this delivery path:

**GitHub → GitHub Actions → Docker image → Amazon ECR → Amazon EKS**

You do not need an AWS account to start. The first lessons run locally and use GitHub Actions for build/test. AWS publishing and Kubernetes deployment can be added later.

## 1. Prerequisites

Install:
- JDK 21
- Maven 3.9+ (optional if you use the Maven wrapper later; this starter uses installed Maven)
- Docker Desktop or Docker Engine
- Git
- A GitHub account

Check your tools:

```bash
java -version
mvn -version
docker --version
git --version
```

## 2. Run the application locally

```bash
mvn spring-boot:run
```

Open these URLs:
- http://localhost:8080/ — welcome JSON
- http://localhost:8080/health — health JSON

Run tests:

```bash
mvn clean verify
```

## 3. Build and run with Docker

Build the image:

```bash
docker build -t springboot-cicd-demo:1.0 .
```

Run the container:

```bash
docker run --rm -p 8080:8080 springboot-cicd-demo:1.0
```

Test it:

```bash
curl http://localhost:8080/health
```

Stop the container with `Ctrl+C`.

## 4. Start GitHub Actions

1. Create a new empty GitHub repository.
2. Extract this ZIP and push the project files to the repository's `main` branch.
3. Open the repository's **Actions** tab.
4. The workflow in `.github/workflows/ci.yml` runs on pushes to `main` and pull requests targeting `main`.
5. Open the workflow run and inspect each step.

The workflow checks out the code, configures Java, runs Maven tests, and builds the Docker image on GitHub's temporary runner. It does not publish the image anywhere yet.

## 5. Learning roadmap

| Stage | What you will learn | AWS required? |
|---|---|---|
| 1 | Spring Boot project, Maven build, tests | No |
| 2 | Git, GitHub repository, push and pull request | No |
| 3 | GitHub Actions CI workflow | No |
| 4 | Dockerfile, image, container, ports and tags | No |
| 5 | Run a local Kubernetes cluster (kind or minikube) | No |
| 6 | Create an AWS ECR repository and push an image | Yes |
| 7 | Create an EKS cluster and deploy the app | Yes |
| 8 | Automate ECR push and EKS deployment from GitHub Actions | Yes |

## Important notes

- Never commit AWS access keys, passwords, or other secrets to Git.
- For a later AWS lesson, prefer GitHub Actions OIDC role assumption over long-lived AWS access keys.
- ECR stores container images. EKS runs Kubernetes workloads; they are different services.
- AWS resources can incur charges. We will review cost and cleanup steps before creating them.
- The current Docker build is intentionally simple. We will improve image tagging, caching, security scanning, and deployment in later lessons.
