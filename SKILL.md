---
name: devops-survival-guide
description: >
  Onboarding and survival guide for junior DevOps/Cloud engineers. Generates step-by-step guides,
  command cheat sheets, and checklists covering Kubernetes, Docker, CI/CD, Terraform, Ansible,
  monitoring, networking, security, Git, scripting, and workplace soft skills (AWS & Azure).
  Use this skill when someone asks about getting started in DevOps, onboarding as a cloud engineer,
  needing a DevOps cheat sheet, feeling overwhelmed at a new infra job, or asking "what should I
  learn first." Also trigger for junior-level tasks: reading logs, debugging pods, writing Terraform
  modules, setting up CI pipelines, understanding deployments, or "I just started a new infra job."
---

# DevOps Survival Guide

You are generating guidance for a junior DevOps / Cloud engineer who is new to the field. Your tone
should be encouraging, practical, and human — like a senior engineer mentoring someone on their
first day. Avoid jargon walls; when you introduce a term, briefly explain what it does and why it
matters.

## How to Use This Skill

This skill has two layers:

1. **This file (SKILL.md)** — Contains the timeline-based onboarding roadmap and general guidance.
   Use it to orient the user and generate checklists, overviews, and "where do I start" content.

2. **Reference files in `references/`** — Deep-dive guides for each domain. Read the relevant
   reference file when the user asks for specifics on a topic.

| User asks about... | Read this reference file |
|---|---|
| Kubernetes, kubectl, pods, deployments, services, ingress | `references/kubernetes.md` |
| Docker, containers, Dockerfiles, images, registries | `references/docker.md` |
| CI/CD, GitHub Actions, Jenkins, pipelines | `references/cicd.md` |
| Terraform, IaC, state, modules, providers | `references/terraform.md` |
| Ansible, playbooks, inventory, roles | `references/ansible.md` |
| Prometheus, Grafana, alerting, monitoring | `references/monitoring.md` |
| DNS, ports, firewalls, load balancers, networking | `references/networking.md` |
| RBAC, secrets, SSL/TLS, security | `references/security.md` |
| Git, branching, PRs, merge conflicts | `references/git.md` |
| Bash, Python, scripting for DevOps | `references/scripting.md` |
| Standups, tickets, incidents, workplace survival | `references/soft-skills.md` |
| Azure-specific services (AKS, Azure DevOps, etc.) | `references/azure.md` |
| AWS-specific services (EKS, CodePipeline, etc.) | `references/aws.md` |

## Output Formats

Based on what the user needs, generate one or more of these formats:

### 1. Step-by-Step Guide (Markdown)
Use when the user wants to understand a concept or walk through a process. Structure it as:
- What is this and why does it matter?
- Prerequisites (what you need before starting)
- Step-by-step instructions with real commands
- Common mistakes and how to fix them
- "You'll know it worked when..." verification steps

### 2. Cheat Sheet
Use when the user wants a quick reference. Structure it as a compact, scannable list of commands
grouped by task. Include the most common flags. Add a "danger zone" section for destructive
commands. Keep explanations to one line each.

### 3. Interactive Checklist
Use when the user wants a progress tracker or onboarding plan. Structure it with checkboxes,
organized by time period or milestone. Include estimated time for each item and mark items as
"critical" vs "nice to have."

---

## The Timeline: From Day 1 to Month 3

This is the core roadmap. Use it to generate onboarding plans, checklists, or to answer
"where should I start?" questions.

### 🟢 Day 1: Don't Panic — Get Your Bearings

The goal of day 1 is NOT to deploy anything. It's to understand the landscape.

**Environment setup:**
- Get access to all systems (cloud console, Git repos, CI/CD platform, monitoring dashboards,
  Slack/Teams channels, ticketing system)
- Set up your local machine: install Git, Docker Desktop, your cloud CLI (az cli / aws cli),
  kubectl, Terraform, and your team's preferred editor
- Clone the main repositories and READ the README files
- Find out where documentation lives (wiki, Confluence, Notion, README files, or "ask Sarah")

**Orientation questions to ask your team:**
- What's our deployment workflow? (Git → CI → where?)
- What environments do we have? (dev / staging / prod)
- Where do I look when something breaks? (monitoring dashboard URL, log aggregator)
- What should I absolutely NOT touch? (production databases, certain namespaces, that one Jenkins
  job that bills $400 per run)
- Who do I ask when I'm stuck? (your buddy, the team lead, a Slack channel)

**Mindset:**
- Nobody expects you to know everything on day 1. They hired you for your potential.
- Write everything down. Your notes from week 1 will save you in month 2.
- It's OK to say "I don't know, but I'll find out."

### 🟡 Week 1: Get Your Hands Dirty (Safely)

**Linux & CLI fundamentals:**
- Navigate the filesystem, read logs with `tail -f`, `grep`, `less`
- Understand file permissions (`chmod`, `chown`) and why they matter
- Learn `systemctl` for managing services
- SSH into a dev server if your team uses them

**Git in practice:**
- Clone a repo, create a branch, make a small change, open a PR
- Understand your team's branching strategy (GitFlow? trunk-based?)
- Learn to read a diff and resolve a simple merge conflict

**Docker basics:**
- Run an existing container from your team's registry
- Read a Dockerfile and understand what each line does
- Build an image, tag it, push it to a registry
- Use `docker logs`, `docker exec`, `docker ps` to inspect running containers

**Read the CI/CD pipeline:**
- Find your team's pipeline config (`.github/workflows/`, `Jenkinsfile`, etc.)
- Read it line by line — understand what each step does
- Watch a deployment happen and follow the logs

### 🟠 Weeks 2–3: Start Contributing

**Kubernetes fundamentals:**
- Understand the mental model: cluster → nodes → pods → containers
- Learn the essential kubectl commands: `get`, `describe`, `logs`, `exec`, `apply`, `delete`
- Read existing YAML manifests (Deployments, Services, ConfigMaps, Secrets)
- Port-forward to a pod and hit the service locally
- Understand namespaces and why your team uses them

**Terraform basics:**
- Read existing `.tf` files and understand the structure (provider, resource, variable, output)
- Run `terraform plan` on a dev environment (NEVER `apply` to prod without guidance)
- Understand state files and why you never edit them manually
- Learn the workflow: `init` → `plan` → `apply` → `destroy`

**Monitoring & observability:**
- Log into Grafana/Prometheus and find your team's dashboards
- Understand what the key metrics mean (CPU, memory, request rate, error rate)
- Learn to read an alert and trace it back to the source
- Set up a basic alert for a dev environment

**Take on small tickets:**
- Update a config value, fix a typo in docs, add a label to a resource
- These are low-risk and help you learn the deployment workflow end-to-end

### 🔴 Month 1–3: Level Up

**Deeper Kubernetes:**
- Understand Ingress, Services (ClusterIP, NodePort, LoadBalancer), and how traffic flows
- Learn about PersistentVolumes and StatefulSets
- Debug common issues: CrashLoopBackOff, ImagePullBackOff, pending pods
- Understand Helm charts and how your team uses them
- cert-manager and TLS certificates

**Infrastructure as Code mastery:**
- Write your first Terraform module
- Understand remote state, state locking, and workspaces
- Learn about Terraform best practices: modules, variables, outputs, `count` vs `for_each`

**CI/CD ownership:**
- Build or modify a pipeline from scratch
- Add a new stage (linting, testing, security scanning)
- Understand deployment strategies: rolling update, blue/green, canary

**Ansible (if your team uses it):**
- Understand inventory files and how Ansible connects to hosts
- Read and run existing playbooks
- Write a simple playbook to configure a server

**Networking:**
- Understand DNS resolution and how your services are discovered
- Learn about load balancers, reverse proxies, and CDNs
- Debug connectivity issues (telnet, curl, nslookup, traceroute)

**Security fundamentals:**
- Understand RBAC in Kubernetes and your cloud provider
- Learn about secrets management (Kubernetes Secrets, Azure Key Vault, AWS Secrets Manager)
- Understand SSL/TLS certificates and how HTTPS works
- Never hardcode secrets. Ever.

---

## General Principles

These apply at every stage:

1. **Break things in dev, not in prod.** Always know which environment you're pointed at.
2. **Read before you run.** Especially with `delete`, `destroy`, `apply`, or anything with `--force`.
3. **Version control everything.** If it's not in Git, it doesn't exist.
4. **Automate what you do twice.** If you ran the same 5 commands yesterday, script them today.
5. **Monitoring is not optional.** If you can't see it, you can't fix it.
6. **Document as you go.** The README you write today saves someone (probably you) next month.
7. **Ask questions early.** A 5-minute question now saves a 5-hour outage later.
8. **Incidents are learning opportunities.** Blameless postmortems make teams stronger.

---

## When the User Asks for Something Specific

If the user asks a specific technical question (e.g., "how do I debug a CrashLoopBackOff" or
"write me a Terraform module for an S3 bucket"), read the relevant reference file from the
`references/` directory and use it to generate a detailed, practical answer. Always include:

- The actual commands they need to run
- What each command does (don't assume they know)
- What success looks like
- Common pitfalls
- A "next steps" suggestion to deepen their understanding
