# Jenkins CI Pipeline – Java Hello World

A simple Java project created to practice Continuous Integration (CI) using Jenkins and GitHub.

## Project Overview

This project demonstrates how to automate the compilation and execution of a Java application using a Jenkins Pipeline.

Whenever changes are pushed to the GitHub repository, a webhook notifies Jenkins to trigger the pipeline automatically.

## Technologies & Tools

- **Java** – Application development.
- **Git & GitHub** – Source code management and version control.
- **Jenkins** – CI pipeline automation.
- **ngrok** – Exposing the local Jenkins server through a public URL.
- **Groovy** – Jenkins Pipeline syntax.

## Project Structure

```text
jenkins-lab/
│
├── HelloWorld.java
├── Jenkinsfile
└── README.md
```

## Pipeline Stages

The Jenkinsfile defines two stages:

### 1. Compile
Compiles the Java source file using:

```bash
javac HelloWorld.java
```

### 2. Run
Executes the compiled Java application using:

```bash
java HelloWorld
```

## Automation Workflow

1. Make changes to the Java source code.
2. Commit and push the changes to GitHub.
3. GitHub sends a push event through the configured webhook.
4. Jenkins detects the event and triggers the pipeline.
5. Jenkins compiles and runs the Java application.

## Jenkins Configuration

- Pipeline job configured using **Pipeline script from SCM**.
- Source Code Management: Git.
- Branch: `main`.
- Script Path: `Jenkinsfile`.
- GitHub Webhook trigger enabled.

## Learning Outcomes

Through this lab, I practiced:

- Creating and configuring Jenkins Pipelines.
- Writing a Jenkinsfile with multiple stages.
- Integrating Jenkins with a GitHub repository.
- Configuring GitHub Webhooks.
- Automating builds after code changes.

---

**Project Type:** Continuous Integration (CI) Lab  
**Status:** Completed
