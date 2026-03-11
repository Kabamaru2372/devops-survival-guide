# Networking Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. DNS
3. Ports & Protocols
4. Firewalls & Security Groups
5. Load Balancers
6. Debugging Network Issues
7. Cloud Networking (Azure & AWS)
8. Real-World Scenarios

---

## 1. Mental Model

Network traffic is like mail delivery:
- **IP address** = street address (where to send it)
- **Port** = apartment number (which application receives it)
- **DNS** = the phone book (translates names to addresses)
- **Firewall** = the security guard (decides what gets in and out)
- **Load balancer** = the receptionist (distributes incoming visitors across multiple offices)

## 2. DNS

DNS translates human-readable names (google.com) to IP addresses (142.250.80.14).

### DNS record types
- **A** — maps a name to an IPv4 address (`app.example.com → 1.2.3.4`)
- **AAAA** — maps to an IPv6 address
- **CNAME** — alias for another name (`www.example.com → example.com`)
- **MX** — mail server for the domain
- **TXT** — text records (used for verification, SPF, DKIM)
- **NS** — nameserver for the domain

### DNS debugging
```bash
# Look up a domain
nslookup example.com
dig example.com                    # more detailed
dig +short example.com             # just the IP

# Check specific record types
dig example.com MX
dig example.com TXT
dig example.com CNAME

# Trace the resolution path
dig +trace example.com

# Check which DNS server you're using
cat /etc/resolv.conf

# Flush DNS cache (macOS)
sudo dscacheutil -flushcache

# Flush DNS cache (Linux)
sudo systemd-resolve --flush-caches
```

### DNS in Kubernetes
Inside a cluster, services get DNS names automatically:
- `my-service` → works in the same namespace
- `my-service.my-namespace.svc.cluster.local` → full DNS name

## 3. Ports & Protocols

### Well-known ports
| Port | Protocol | Service |
|------|----------|---------|
| 22 | TCP | SSH |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 27017 | TCP | MongoDB |
| 8080 | TCP | Common alt HTTP |
| 9090 | TCP | Prometheus |
| 3000 | TCP | Grafana (default) |

### TCP vs UDP
- **TCP** — reliable, ordered delivery (HTTP, SSH, databases). Like certified mail.
- **UDP** — fast, no guarantees (DNS, video streaming, gaming). Like postcards.

## 4. Firewalls & Security Groups

### Concepts
- **Inbound rules** — what traffic can come IN (from the internet to your server)
- **Outbound rules** — what traffic can go OUT (from your server to the internet)
- **Default deny** — if no rule matches, traffic is blocked (safest approach)
- **Stateful** — if you allow outbound traffic, the response is automatically allowed back in

### Linux firewall (iptables/ufw)
```bash
# UFW (simpler)
sudo ufw status
sudo ufw allow 22/tcp               # allow SSH
sudo ufw allow 80,443/tcp           # allow HTTP and HTTPS
sudo ufw deny 3306/tcp              # block MySQL from outside
sudo ufw enable

# iptables (more control)
sudo iptables -L -n                  # list rules
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -s 10.0.0.0/8 -j ACCEPT  # SSH only from internal
```

### Cloud security groups
In Azure (NSGs) and AWS (Security Groups), you define rules in the cloud console or via Terraform.

```hcl
# Azure NSG example (Terraform)
resource "azurerm_network_security_rule" "allow_http" {
  name                        = "allow-http"
  priority                    = 100
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"
  destination_port_range      = "80"
  source_address_prefix       = "*"
  destination_address_prefix  = "*"
  resource_group_name         = azurerm_resource_group.main.name
  network_security_group_name = azurerm_network_security_group.main.name
}

# AWS Security Group example (Terraform)
resource "aws_security_group_rule" "allow_http" {
  type              = "ingress"
  from_port         = 80
  to_port           = 80
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.main.id
}
```

## 5. Load Balancers

### Types
- **Layer 4 (TCP/UDP)** — routes based on IP and port. Fast, simple. (Azure Load Balancer, AWS NLB)
- **Layer 7 (HTTP/HTTPS)** — routes based on URL path, headers, hostname. Smarter. (Azure App Gateway, AWS ALB)

### How they work
```
Client → Load Balancer → Server 1
                       → Server 2
                       → Server 3
```

The load balancer distributes traffic across healthy servers. If a server fails health checks,
it stops sending traffic to it.

### Health checks
Load balancers ping your servers periodically. If a server doesn't respond, it's marked unhealthy.
Configure: endpoint (e.g., `/health`), interval (e.g., 30s), threshold (e.g., 3 failures).

## 6. Debugging Network Issues

### Essential tools
```bash
# Is the host reachable?
ping 10.0.1.10
ping -c 4 google.com              # 4 pings then stop

# Is a port open?
telnet 10.0.1.10 80               # old school but works
nc -zv 10.0.1.10 80               # netcat (better)
curl -v http://10.0.1.10:80       # HTTP-specific

# Trace the route
traceroute google.com
mtr google.com                    # real-time traceroute (better)

# DNS resolution
nslookup myservice.default.svc.cluster.local
dig myservice.my-namespace.svc.cluster.local

# Check listening ports
ss -tlnp                          # what's listening on this machine
netstat -tlnp                     # older alternative

# Download and test HTTP
curl -v https://example.com        # verbose HTTP request
curl -I https://example.com        # headers only
curl -k https://self-signed.com    # skip TLS verification (dev only!)
wget -O- https://example.com       # alternative to curl

# Check your own IP and network
ip addr show                       # network interfaces and IPs
ip route show                      # routing table
```

### Debugging flowchart
```
Can't reach service?
  ├─ Is DNS resolving? → nslookup / dig
  ├─ Is the host reachable? → ping
  ├─ Is the port open? → telnet / nc
  ├─ Is the firewall blocking? → check security groups / NSGs
  ├─ Is the service running? → systemctl status / kubectl get pods
  └─ Is the app listening on the right port/interface? → ss -tlnp
```

## 7. Cloud Networking

### Azure
- **VNet** (Virtual Network) — your private network in Azure
- **Subnet** — a segment of a VNet
- **NSG** (Network Security Group) — firewall rules
- **Azure Load Balancer** — L4 load balancing
- **Application Gateway** — L7 load balancing with WAF
- **Azure DNS** — managed DNS service

### AWS
- **VPC** (Virtual Private Cloud) — your private network in AWS
- **Subnet** — public (internet-accessible) or private (internal only)
- **Security Group** — stateful firewall rules per resource
- **NACL** (Network ACL) — stateless firewall rules per subnet
- **ALB** (Application Load Balancer) — L7 load balancing
- **NLB** (Network Load Balancer) — L4 load balancing
- **Route 53** — managed DNS service

### Common cloud networking pattern
```
Internet
  ↓
Load Balancer (public subnet)
  ↓
Application servers (private subnet)
  ↓
Database (private subnet, no internet access)
```

## 8. Real-World Scenarios

### "Users can't reach our website"
1. Check DNS: `dig yoursite.com` — does it resolve?
2. Check the load balancer — is it healthy? Are backends registered?
3. Check security groups — is port 443 open?
4. Check the application — is it running? Check pods/services in Kubernetes.
5. Check certificates — is the SSL cert expired?

### "Two services can't talk to each other in Kubernetes"
1. Are both services running? `kubectl get pods`
2. Does the service have endpoints? `kubectl get endpoints <svc-name>`
3. Can you curl from one pod to the other? `kubectl exec -it <pod> -- curl http://<service>:<port>`
4. Check NetworkPolicies — are they blocking traffic?
5. Check namespaces — are they in different namespaces? Use the full DNS name.
