# 🛡️ DevOps Survival Guide

**A comprehensive onboarding companion for junior DevOps & Cloud engineers starting their first job.**

> *"Nobody expects you to know everything on day 1. They hired you for your potential."*

---

## What Is This?

This is a structured, practical guide that takes you from **"I just got hired, now what?"** to **"I just deployed a cluster and it's running."**

It was born from a simple reality: bootcamps teach you the tools, but nobody prepares you for the moment someone says *"hey, can you check the cluster?"* and your inner voice goes *"...which cluster?"*

Whether you use it as a [Claude Skill](#-use-as-a-claude-skill), a standalone reference, or just a confidence booster before your first day — it's here for you.

## 📋 What's Covered

### Core Technologies
| Topic | What You'll Learn |
|-------|------------------|
| **Kubernetes** | kubectl commands, debugging CrashLoopBackOff/ImagePullBackOff, YAML manifests, Services, Ingress, Helm |
| **Docker** | Dockerfiles, multi-stage builds, Docker Compose, registries (ACR, ECR, Docker Hub) |
| **CI/CD** | GitHub Actions, Jenkins, pipeline patterns, deployment strategies (rolling, blue/green, canary) |
| **Terraform** | HCL basics, state management, modules, Azure & AWS examples |
| **Ansible** | Playbooks, inventory, roles, common modules, Jinja2 templates |

### Infrastructure & Operations
| Topic | What You'll Learn |
|-------|------------------|
| **Monitoring** | Prometheus, Grafana, PromQL, alerting, the RED method, golden signals |
| **Networking** | DNS, ports, firewalls, load balancers, cloud networking (VPC/VNet) |
| **Security** | RBAC, secrets management, SSL/TLS, cert-manager, container security |
| **Git** | Branching strategies, PRs, merge conflicts, undoing mistakes, .gitignore |
| **Scripting** | Bash & Python templates, one-liners, real-world automation scripts |

### Cloud Platforms
| Topic | What You'll Learn |
|-------|------------------|
| **Azure** | AKS, ACR, Azure DevOps, VNets, NSGs, Key Vault, cost management |
| **AWS** | EKS, ECR, VPC, IAM, S3, Security Groups, cost management |

### Workplace Survival
| Topic | What You'll Learn |
|-------|------------------|
| **Soft Skills** | How to do standups, read tickets, handle incidents, ask good questions, and deal with imposter syndrome |

## 🗺️ The Roadmap

The guide follows a timeline-based structure:

```
🟢 Day 1      → Don't Panic — Get Your Bearings
🟡 Week 1     → Get Your Hands Dirty (Safely)
🟠 Weeks 2-3  → Start Contributing
🔴 Month 1-3  → Level Up
```

Each phase tells you exactly what to focus on, what commands to learn, and what questions to ask your team.

## 📁 Repository Structure

```
devops-survival-guide/
├── SKILL.md                          # Main guide with timeline roadmap
├── devops-survival-guide.skill       # Installable Claude Skill package
└── references/
    ├── kubernetes.md                 # kubectl, pods, debugging, YAML
    ├── docker.md                     # Dockerfiles, Compose, registries
    ├── cicd.md                       # GitHub Actions, Jenkins, pipelines
    ├── terraform.md                  # HCL, state, modules, examples
    ├── ansible.md                    # Playbooks, inventory, roles
    ├── monitoring.md                 # Prometheus, Grafana, alerting
    ├── networking.md                 # DNS, firewalls, load balancers
    ├── security.md                   # RBAC, secrets, SSL/TLS
    ├── git.md                        # Branching, PRs, merge conflicts
    ├── scripting.md                  # Bash & Python for DevOps
    ├── soft-skills.md                # Standups, incidents, communication
    ├── azure.md                      # AKS, ACR, Azure CLI, networking
    └── aws.md                        # EKS, ECR, AWS CLI, IAM
```

## 🚀 How to Use

### 📖 As a Standalone Reference
Just browse the markdown files! Each reference file is self-contained and covers one topic from basics to real-world scenarios. Start with `SKILL.md` for the roadmap, then dive into whichever topic you need.

### 🤖 Use as a Claude Skill
If you use [Claude](https://claude.ai), you can install this as a skill so Claude automatically uses it when you ask DevOps questions:

1. Download `devops-survival-guide.skill` from this repo
2. Go to Claude → Settings → Skills
3. Upload the `.skill` file
4. Ask Claude things like:
   - *"I start my first DevOps job on Monday, give me a checklist"*
   - *"My pod is in CrashLoopBackOff, how do I debug it?"*
   - *"Walk me through writing my first Terraform module"*
   - *"What should I say in my first standup?"*

### 🖨️ Print a Cheat Sheet
Each reference file works great as a printed cheat sheet pinned to your desk. The command sections are designed to be scannable at a glance.

## 🤝 Contributing

Found a mistake? Want to add a topic? PRs are welcome!

Some ideas for contributions:
- Add more real-world scenarios
- Add a `references/linux.md` for Linux fundamentals
- Add cloud-specific examples (GCP, DigitalOcean)
- Translate to other languages
- Add troubleshooting flowcharts

## 📝 License

MIT — Use it, share it, adapt it. If it helps even one person survive their first week in DevOps, it was worth it.

## 👋 About

Created by [Fotios Pongas](https://fotiospongas.dev) — a DevOps & Cloud Computing bootcamp graduate from [Ironhack](https://www.ironhack.com/) who built this because he wished it existed before his first day.

- 🌐 [fotiospongas.dev](https://fotiospongas.dev)
- 💻 [GitHub](https://github.com/Kabamaru2372)

---

*Remember: every senior engineer was once a junior who didn't know what `kubectl` was. You've got this.* 💪
