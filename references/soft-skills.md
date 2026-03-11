# Soft Skills & Workplace Survival — Junior DevOps Survival Guide

## Table of Contents
1. Day 1 Mindset
2. Standups & Meetings
3. Reading & Working Tickets
4. Incident Response
5. Communication
6. Learning on the Job
7. Common Fears (and Why They're Normal)

---

## 1. Day 1 Mindset

You got hired. That means someone looked at your background, your projects, your potential,
and said "yes, this person can do this." Trust that decision.

### What nobody tells you
- Every senior engineer was once where you are. Every single one.
- Imposter syndrome is so common in tech that it's basically a shared experience.
- Your fresh perspective is valuable — you'll spot things that veterans overlook.
- The transition from learning to working is always jarring. It gets better quickly.
- Having managed teams, worked in high-pressure hospitality, and learned tech from scratch
  already proves you can handle steep learning curves.

### Survival kit for week 1
- A notebook (physical or digital) — write EVERYTHING down
- Your team's communication channels bookmarked
- The monitoring dashboard URL pinned in your browser
- A list of "safe" environments where you can experiment
- The name of your go-to person for questions

## 2. Standups & Meetings

### Daily standup (5-15 minutes)
Answer three questions:
1. **What did I do yesterday?** (Keep it brief — one or two sentences)
2. **What am I doing today?** (Your plan, not a wishlist)
3. **Any blockers?** (Things preventing progress — ASK FOR HELP here)

### Good standup examples
"Yesterday I worked on setting up the CI pipeline for the new service. Today I'll finish
the test stage and open a PR. No blockers."

"Yesterday I investigated the pod crash issue in staging. I found it's an OOM problem.
Today I'll increase the memory limits and test. I could use a second pair of eyes on
the resource allocation — could someone review my PR?"

### Bad standup examples
"I was just doing stuff." (Too vague)
"I spent 8 hours reading documentation about Kubernetes networking including the CNI
specification and..." (Too detailed — save it for a conversation after standup)

### Other meetings you'll encounter
- **Sprint planning** — deciding what to work on next (2 weeks usually)
- **Retrospective** — what went well, what didn't, what to improve
- **Architecture review** — discussing technical decisions
- **Incident review / Postmortem** — learning from outages (blameless!)

### Meeting tips
- It's OK to say "I don't understand, can you explain?"
- Take notes — especially action items assigned to you
- If you're not sure why you're in a meeting, ask
- Camera on if the team culture expects it

## 3. Reading & Working Tickets

### Understanding a ticket
A ticket (Jira, Linear, GitHub Issue) typically has:
- **Title** — what needs to be done
- **Description** — details, context, acceptance criteria
- **Priority** — how urgent it is
- **Assignee** — who's doing it (you!)
- **Labels/tags** — categorization (bug, feature, infrastructure)
- **Story points / estimate** — rough effort level

### Working a ticket
1. **Read it carefully** — understand what's being asked
2. **Ask questions** if anything is unclear (before you start!)
3. **Break it down** — identify the steps needed
4. **Estimate** — how long will it take? (it's OK to be wrong)
5. **Update the status** — move it to "In Progress"
6. **Do the work** — commit often, push often
7. **Open a PR** — link it to the ticket
8. **Update the ticket** — add notes about what you did
9. **Move to "Review"** — let the team know it's ready

### Ticket tips for juniors
- Pick up smaller tickets first to build confidence
- Don't let a ticket sit "In Progress" for days without updates
- If you're stuck for more than 30 minutes, ask for help
- "I don't know how to do this" is a valid update — it leads to learning

## 4. Incident Response

### When prod breaks (and it will)

**Step 1: Don't panic.** Seriously. Panicking makes everything worse.

**Step 2: Assess**
- What's affected? (one service? everything?)
- When did it start? (check monitoring)
- What changed recently? (deployments, config changes)

**Step 3: Communicate**
- Alert the team in the incident channel
- Keep updates regular, even if it's "still investigating"
- Be factual, not emotional: "API latency increased 10x at 14:30" not "everything is on fire"

**Step 4: Mitigate**
- Can you rollback? (`kubectl rollout undo`, revert the last deployment)
- Can you scale up? (add more replicas)
- Can you restart? (sometimes it really does fix it)
- Do the quickest safe thing first, investigate root cause later.

**Step 5: Resolve and document**
- Write a postmortem (what happened, why, how it was fixed, how to prevent it)
- Postmortems are BLAMELESS — it's about the system, not the person
- Every incident is a gift — it shows where the system is weak

### As a junior during an incident
- Don't be afraid to join the incident channel and observe
- Take notes (this is genuinely helpful)
- If you're asked to do something specific, do it and report back
- Don't run commands in production unless explicitly asked and confirmed
- Ask "is there anything I can help with?" — even fetching coffee counts
- You'll learn more from one incident than a week of tutorials

## 5. Communication

### Asking good questions
Bad: "It doesn't work."
Good: "I'm trying to deploy the user-service to the dev namespace. When I run
`kubectl apply -f deployment.yaml`, I get an ImagePullBackOff error. I've checked that
the image exists in ACR and I can pull it locally. Here's the describe output: [paste]"

**The formula:**
1. What are you trying to do?
2. What did you try?
3. What happened? (include error messages)
4. What did you expect to happen?

### Communicating status
- "I'm working on it" → add what you've tried and what's next
- "I'm stuck" → say where you're stuck and what you've tried
- "I need more time" → give an updated estimate and explain why
- "I don't know" → perfectly valid, follow with "but I'll find out"

### Slack/Teams etiquette
- Thread your replies (don't clutter the main channel)
- Use code blocks for commands, logs, and error messages
- Don't DM for things the team should see (use channels)
- React with an emoji to acknowledge messages
- Update your status when you're away

## 6. Learning on the Job

### The 70-20-10 model
- **70%** of learning comes from doing the work
- **20%** from feedback and working with others
- **10%** from formal training (courses, docs)

### How to learn faster
- **Read the docs** — boring but effective. Skim first, deep-dive when needed.
- **Read the code** — your team's repos are the best learning material
- **Pair with seniors** — even 30 minutes of pair debugging teaches a lot
- **Build a lab** — use free tier cloud resources to experiment safely
- **Write things down** — maintain a personal wiki/notes system
- **Teach what you learn** — explaining to others solidifies your knowledge

### Resources to bookmark
- Kubernetes docs: https://kubernetes.io/docs/
- Terraform docs: https://developer.hashicorp.com/terraform/docs
- Docker docs: https://docs.docker.com/
- AWS docs: https://docs.aws.amazon.com/
- Azure docs: https://learn.microsoft.com/azure/
- GitHub Actions docs: https://docs.github.com/actions

## 7. Common Fears (and Why They're Normal)

### "I'll break production"
Everyone fears this. That's why we have: staging environments, CI/CD safeguards, code reviews,
rollback mechanisms, and monitoring. The system is designed to catch mistakes. And if something
slips through — that's a process problem, not a you problem.

### "Everyone else knows so much more"
They've had years of practice. Also, they're Googling things constantly too. The difference
between a junior and a senior isn't that seniors know everything — it's that seniors know
how to find answers faster and recognize patterns from experience.

### "I'm too slow"
Speed comes with practice. Right now, focus on doing things correctly. A slow, correct
deployment is infinitely better than a fast, broken one. Your speed will naturally increase
as patterns become familiar.

### "My questions are stupid"
There are no stupid questions. There are only undiscovered knowledge gaps. A 5-minute question
now prevents a 5-hour outage later. The best engineers ask the most questions — they've just
learned to ask them more efficiently.

### "I came from a completely different field"
This is actually a strength. You bring problem-solving skills, people management experience,
communication abilities, and a fresh perspective. Tech skills can be learned; the soft skills
you already have are much harder to teach.
