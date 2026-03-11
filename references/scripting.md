# Scripting Reference (Bash & Python) — Junior DevOps Survival Guide

## Table of Contents
1. When to Script
2. Bash Essentials
3. Python for DevOps
4. Useful One-Liners
5. Real-World Scripts

---

## 1. When to Script

Script it if:
- You've done the same thing manually more than twice
- The task involves multiple commands in sequence
- Someone else might need to do this task
- You need to do it on a schedule
- Human error could cause problems

Use **Bash** for: quick automation, file manipulation, piping commands together, server tasks.
Use **Python** for: complex logic, API calls, data processing, anything with error handling.

## 2. Bash Essentials

### Script template
```bash
#!/bin/bash
set -euo pipefail    # exit on error, undefined vars, pipe failures

# What this script does
# Usage: ./script.sh <environment>

ENVIRONMENT="${1:?Usage: $0 <environment>}"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
LOG_FILE="/var/log/myapp/deploy_${TIMESTAMP}.log"

echo "Deploying to ${ENVIRONMENT}..."

# Your commands here

echo "Done!"
```

### Variables
```bash
NAME="fotios"                     # no spaces around =
echo "Hello ${NAME}"              # use curly braces in strings
CURRENT_DIR=$(pwd)                # command substitution
FILE_COUNT=$(ls -1 | wc -l)      # capture command output

# Default values
ENVIRONMENT="${1:-dev}"           # use "dev" if no argument given
PORT="${PORT:-8080}"              # use 8080 if env var not set
```

### Conditionals
```bash
# File checks
if [ -f "/path/to/file" ]; then       # file exists
if [ -d "/path/to/dir" ]; then        # directory exists
if [ -z "$VAR" ]; then                # variable is empty
if [ -n "$VAR" ]; then                # variable is not empty

# String comparison
if [ "$ENV" = "production" ]; then
    echo "Be careful!"
elif [ "$ENV" = "staging" ]; then
    echo "Testing ground"
else
    echo "Dev mode"
fi

# Numeric comparison
if [ "$COUNT" -gt 10 ]; then          # greater than
if [ "$COUNT" -lt 5 ]; then           # less than
if [ "$COUNT" -eq 0 ]; then           # equal to
```

### Loops
```bash
# Loop through items
for server in web1 web2 web3; do
    echo "Checking ${server}..."
    ssh "${server}" "uptime"
done

# Loop through files
for file in /var/log/*.log; do
    echo "Processing ${file}"
    gzip "${file}"
done

# Loop through lines in a file
while IFS= read -r line; do
    echo "Line: ${line}"
done < input.txt

# C-style for loop
for ((i=1; i<=5; i++)); do
    echo "Attempt ${i}"
done
```

### Functions
```bash
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

check_command() {
    if ! command -v "$1" &> /dev/null; then
        log "ERROR: $1 is not installed"
        exit 1
    fi
}

# Usage
check_command kubectl
check_command terraform
log "All dependencies found"
```

### Error handling
```bash
set -euo pipefail      # The holy trinity — ALWAYS use this

# set -e  → exit immediately if a command fails
# set -u  → treat unset variables as errors
# set -o pipefail → catch errors in piped commands

# Custom error handling
trap 'echo "Error on line $LINENO"; exit 1' ERR

# Cleanup on exit
cleanup() {
    echo "Cleaning up temporary files..."
    rm -f /tmp/myapp_*
}
trap cleanup EXIT
```

### Useful constructs
```bash
# Pipe and filter
kubectl get pods | grep -v Running | tail -n +2

# Redirect output
command > output.txt         # overwrite
command >> output.txt        # append
command 2>&1                 # merge stderr into stdout
command > /dev/null 2>&1     # silence everything

# Check if command succeeded
if kubectl get pod my-pod > /dev/null 2>&1; then
    echo "Pod exists"
else
    echo "Pod not found"
fi

# Run commands in parallel
command1 &
command2 &
wait                         # wait for both to finish
```

## 3. Python for DevOps

### Script template
```python
#!/usr/bin/env python3
"""What this script does."""

import sys
import subprocess
import json
import os
from pathlib import Path
from datetime import datetime

def main():
    if len(sys.argv) < 2:
        print(f"Usage: {sys.argv[0]} <environment>")
        sys.exit(1)

    environment = sys.argv[1]
    print(f"Deploying to {environment}...")

    # Your logic here

if __name__ == "__main__":
    main()
```

### Running shell commands from Python
```python
import subprocess

# Simple command
result = subprocess.run(
    ["kubectl", "get", "pods", "-o", "json"],
    capture_output=True, text=True, check=True
)
pods = json.loads(result.stdout)

# Command with error handling
try:
    result = subprocess.run(
        ["terraform", "plan", "-out=tfplan"],
        capture_output=True, text=True, check=True
    )
    print(result.stdout)
except subprocess.CalledProcessError as e:
    print(f"Command failed: {e.stderr}")
    sys.exit(1)
```

### Working with APIs
```python
import requests

# GET request
response = requests.get(
    "https://api.github.com/repos/owner/repo/pulls",
    headers={"Authorization": f"token {os.environ['GITHUB_TOKEN']}"}
)
pulls = response.json()

# POST request
response = requests.post(
    "https://hooks.slack.com/services/...",
    json={"text": "Deployment complete!"}
)
```

### Working with YAML and JSON
```python
import yaml
import json

# Read YAML
with open("deployment.yaml") as f:
    manifest = yaml.safe_load(f)

# Modify
manifest["spec"]["replicas"] = 3

# Write YAML
with open("deployment.yaml", "w") as f:
    yaml.dump(manifest, f, default_flow_style=False)

# Read/write JSON
with open("config.json") as f:
    config = json.load(f)

with open("config.json", "w") as f:
    json.dump(config, f, indent=2)
```

### File operations
```python
from pathlib import Path

# Read a file
content = Path("config.txt").read_text()

# Write a file
Path("output.txt").write_text("Hello World")

# Find files
for log_file in Path("/var/log").glob("*.log"):
    print(f"Found: {log_file}")

# Check if file exists
if Path("/etc/nginx/nginx.conf").exists():
    print("Nginx is configured")
```

## 4. Useful One-Liners

### Bash
```bash
# Find large files
find / -type f -size +100M 2>/dev/null | head -20

# Count lines of code (excluding dependencies)
find . -name "*.py" -not -path "*/node_modules/*" | xargs wc -l

# Watch a command (refresh every 2 seconds)
watch -n 2 'kubectl get pods'

# Quick HTTP server (serve current directory)
python3 -m http.server 8080

# Find and replace in files
grep -rl "old-string" . | xargs sed -i 's/old-string/new-string/g'

# Check disk usage by directory
du -sh /var/* 2>/dev/null | sort -rh | head -10

# Monitor log file for errors
tail -f /var/log/app.log | grep --color=always -i error

# List all open ports
ss -tlnp

# Quick JSON formatting
cat data.json | python3 -m json.tool

# Base64 encode/decode (useful for Kubernetes secrets)
echo -n "my-secret" | base64
echo "bXktc2VjcmV0" | base64 --decode
```

## 5. Real-World Scripts

### Health check script
```bash
#!/bin/bash
set -euo pipefail

SERVICES=("https://myapp.com/health" "https://api.myapp.com/health")
SLACK_WEBHOOK="${SLACK_WEBHOOK_URL}"

for url in "${SERVICES[@]}"; do
    status=$(curl -s -o /dev/null -w "%{http_code}" "$url" || echo "000")
    if [ "$status" != "200" ]; then
        curl -s -X POST "$SLACK_WEBHOOK" \
            -H "Content-Type: application/json" \
            -d "{\"text\": \"Health check failed for ${url} (status: ${status})\"}"
    fi
done
```

### Log rotation script
```bash
#!/bin/bash
set -euo pipefail

LOG_DIR="/var/log/myapp"
MAX_AGE_DAYS=30

find "$LOG_DIR" -name "*.log" -mtime +"$MAX_AGE_DAYS" -delete
find "$LOG_DIR" -name "*.log" -mtime +7 ! -name "*.gz" -exec gzip {} \;

echo "Log cleanup complete"
```

### Kubernetes namespace resource report
```python
#!/usr/bin/env python3
"""Report resource usage per namespace."""

import subprocess
import json

result = subprocess.run(
    ["kubectl", "get", "pods", "-A", "-o", "json"],
    capture_output=True, text=True, check=True
)
data = json.loads(result.stdout)

namespaces = {}
for pod in data["items"]:
    ns = pod["metadata"]["namespace"]
    phase = pod["status"]["phase"]
    namespaces.setdefault(ns, {"total": 0, "running": 0})
    namespaces[ns]["total"] += 1
    if phase == "Running":
        namespaces[ns]["running"] += 1

print(f"{'Namespace':<30} {'Running':<10} {'Total':<10}")
print("-" * 50)
for ns, counts in sorted(namespaces.items()):
    print(f"{ns:<30} {counts['running']:<10} {counts['total']:<10}")
```
