# CI/CD Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. GitHub Actions
3. Jenkins
4. Pipeline Patterns
5. Deployment Strategies
6. Secrets in CI/CD
7. Real-World Scenarios

---

## 1. Mental Model

**CI (Continuous Integration)** = Every time someone pushes code, automatically build it and
run tests. Catches bugs early. Think of it as a robot code reviewer that never sleeps.

**CD (Continuous Delivery)** = After CI passes, automatically prepare the code for deployment.
A human clicks "deploy" to push to production.

**CD (Continuous Deployment)** = Same as above but no human click — code goes straight to
production if tests pass. Most teams start with Delivery, not Deployment.

**Pipeline** = The sequence of automated steps: code push → build → test → deploy.
Think of it like a factory assembly line for your code.

## 2. GitHub Actions

### File location
Workflows live in `.github/workflows/` as YAML files.

### Basic workflow structure
```yaml
name: CI/CD Pipeline

# When does this run?
on:
  push:
    branches: [main, develop]      # run on push to these branches
  pull_request:
    branches: [main]               # run on PRs targeting main

# What does it do?
jobs:
  build-and-test:
    runs-on: ubuntu-latest         # the machine type to run on

    steps:
    - name: Checkout code
      uses: actions/checkout@v4     # gets your code

    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'
        cache: 'npm'

    - name: Install dependencies
      run: npm ci

    - name: Run linter
      run: npm run lint

    - name: Run tests
      run: npm test

    - name: Build
      run: npm run build

  deploy:
    needs: build-and-test          # only runs if build-and-test passes
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'  # only deploy from main

    steps:
    - name: Checkout code
      uses: actions/checkout@v4

    - name: Deploy to production
      run: |
        echo "Deploying..."
        # your deploy commands here
      env:
        DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
```

### Key concepts
- **Trigger (on)** — what event starts the pipeline (push, PR, schedule, manual)
- **Job** — a set of steps that run on the same machine
- **Step** — a single task (run a command or use a pre-built action)
- **Action** — a reusable plugin (`actions/checkout`, `actions/setup-node`, etc.)
- **needs** — defines job dependencies (job B waits for job A)
- **Secrets** — encrypted values stored in repo settings, accessed via `${{ secrets.NAME }}`
- **Artifacts** — files you want to pass between jobs or save for later

### Docker build and push (common pattern)
```yaml
  build-image:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - name: Log in to container registry
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

### Useful triggers
```yaml
# Manual trigger (adds a "Run workflow" button in GitHub UI)
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deploy to which env?'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]

# Scheduled (cron)
on:
  schedule:
    - cron: '0 2 * * 1'   # every Monday at 2 AM UTC

# Only when specific files change
on:
  push:
    paths:
      - 'src/**'
      - 'Dockerfile'
    paths-ignore:
      - '**.md'
      - 'docs/**'
```

## 3. Jenkins

### Core concepts
- **Jenkinsfile** — pipeline definition (lives in your repo root)
- **Stage** — a logical group of steps (Build, Test, Deploy)
- **Agent** — the machine/container that runs the pipeline
- **Declarative vs Scripted** — two pipeline syntaxes (use Declarative, it's cleaner)

### Declarative pipeline example
```groovy
pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'myregistry.azurecr.io'
        APP_NAME = 'my-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
            post {
                always {
                    junit 'test-results/**/*.xml'  // publish test results
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} ."
                sh "docker push ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER}"
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh "kubectl set image deployment/${APP_NAME} ${APP_NAME}=${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} -n staging"
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            input {
                message "Deploy to production?"
                ok "Yes, deploy!"
            }
            steps {
                sh "kubectl set image deployment/${APP_NAME} ${APP_NAME}=${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} -n production"
            }
        }
    }

    post {
        failure {
            slackSend channel: '#alerts', message: "Pipeline failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        success {
            slackSend channel: '#deployments', message: "Deployed ${APP_NAME}:${BUILD_NUMBER}"
        }
    }
}
```

## 4. Pipeline Patterns

### Standard pipeline stages
```
Code Push → Lint → Unit Test → Build → Integration Test → Security Scan → Deploy to Staging → Smoke Test → Deploy to Production
```

Not every project needs all stages. Start simple and add complexity as needed.

### Parallel jobs (speed things up)
```yaml
# GitHub Actions
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: ...
  test:
    runs-on: ubuntu-latest
    steps: ...
  security:
    runs-on: ubuntu-latest
    steps: ...
  deploy:
    needs: [lint, test, security]  # waits for ALL three to pass
    steps: ...
```

### Matrix builds (test multiple versions)
```yaml
strategy:
  matrix:
    node-version: [18, 20, 22]
    os: [ubuntu-latest, windows-latest]
steps:
  - uses: actions/setup-node@v4
    with:
      node-version: ${{ matrix.node-version }}
```

## 5. Deployment Strategies

### Rolling Update (default in Kubernetes)
Old pods are gradually replaced with new ones. Zero downtime, but for a moment both versions run.

### Blue/Green
Two identical environments: Blue (current) and Green (new). Deploy to Green, test it, then
switch traffic from Blue to Green. Instant rollback by switching back.

### Canary
Send a small percentage of traffic (e.g., 5%) to the new version. Monitor it. If it's healthy,
gradually increase to 100%. Low risk.

### Feature Flags
Deploy new code but hide it behind a flag. Enable for specific users or percentages. Not a
deployment strategy per se, but often used alongside them.

## 6. Secrets in CI/CD

### Golden rules
- NEVER put secrets in your code or pipeline files
- NEVER log secrets (mask them in CI output)
- Use the platform's built-in secret storage
- Rotate secrets regularly
- Use least-privilege (give the CI service account only what it needs)

### GitHub Actions secrets
Set in: Repo → Settings → Secrets and variables → Actions
Use in workflow: `${{ secrets.MY_SECRET }}`

### Jenkins credentials
Set in: Jenkins → Manage Jenkins → Credentials
Use in pipeline: `withCredentials([string(credentialsId: 'my-secret', variable: 'SECRET')])`

## 7. Real-World Scenarios

### "Set up CI for a new project"
1. Create `.github/workflows/ci.yml`
2. Start simple: checkout → install → lint → test → build
3. Run on push and PR to main
4. Add caching for dependencies
5. Add status badges to your README

### "The pipeline is failing"
1. Read the error message (seriously — it's usually clear)
2. Check which step failed
3. Look at the logs for that step
4. Common causes: flaky tests, dependency issues, expired secrets, quota limits
5. Try re-running — if it passes, you have a flaky test problem

### "Add deployment to an existing pipeline"
1. Add a deploy job that `needs` the build/test jobs
2. Use environment secrets for credentials
3. Deploy to staging first, production second
4. Add a manual approval gate for production
5. Add rollback instructions in comments for when things go wrong
