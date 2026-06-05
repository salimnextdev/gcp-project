# VProfile — Production 3-Tier Web App on GCP

A fully automated, production-grade deployment of the VProfile Java Spring MVC application on Google Cloud Platform using bash scripts and gcloud CLI.

---

## Architecture Overview

```
Internet
   │
   ▼
[Cloud DNS / Namecheap]
   │
   ▼
[Global HTTPS Load Balancer] ── Certificate Manager (Wildcard SSL)
   │          URL Map
   ▼
[Backend Service] ── Health Check (port 8080)
   │
   ▼
[Managed Instance Group (MIG)] ── Auto-scaling (2–4 instances)
   │  (Private Subnet – no public IP)
   │
   ├──► [Cloud SQL MySQL 8.0]     (Private IP via VPC Peering)
   ├──► [Memorystore Memcache]    (Private IP)
   └──► [RabbitMQ]                (Self-hosted on private VM)

[Bastion Host] ── Only SSH entry point (Public Subnet)
[Cloud NAT + Router] ── Outbound internet for private instances
```

---

## GCP Resources

| Resource | Name | Details |
|---|---|---|
| VPC | `vprofile-vpc` | Custom mode, no auto subnets |
| Public Subnets | `public-01`, `public-02` | `172.20.1.0/24`, `172.20.2.0/24` |
| Private Subnets | `private-01`, `private-02` | `172.20.3.0/24`, `172.20.4.0/24` |
| Cloud Router | `vprofile-router` | `us-central1` |
| Cloud NAT | `vprofile-nat` | Auto external IPs, all subnet ranges |
| Bastion Host | `bastion` | `e2-micro`, Ubuntu 24.04, public subnet |
| Cloud SQL | `vprofile-db` | MySQL 8.0, `db-f1-micro`, private IP only |
| Memorystore | `vprofile-memcache` | Memcache 1.6, 1 node, 2 CPU, 2GB |
| Golden VM | `vprofile-golden` | Used to build the app image |
| Snapshot | `vprofile-snapshot` | Created from golden VM disk |
| Custom Image | `vprofile-image` | Built from snapshot |
| Instance Template | `vprofile-template` | `e2-micro`, private subnet, no public IP |
| MIG | `vprofile-mig` | 2–4 instances, CPU autoscaling at 60% |
| Health Check | `vprofile-hc` | HTTP on port 8080, path `/` |
| Backend Service | `vprofile-backend` | Global, HTTP protocol |
| URL Map | `vprofile-urlmap` | Routes all traffic to backend |
| HTTP Proxy | `vprofile-http-proxy` | Port 80 |
| HTTPS Proxy | `vprofile-https-proxy` | Port 443, with certificate map |
| Static IP | `vprofile-lb-ip` | Global, attached to forwarding rules |
| SSL Certificate | `cert-vprogcp` | Google-managed wildcard via Certificate Manager |
| Certificate Map | `map-vprogcp` | Maps wildcard domain to certificate |
| Private DNS Zone | `vprofile-private` | `vprofile.internal` |
| DNS A Records | `vprodb`, `vpromc` | Internal resolution for DB and Memcache |
| VPC Peering | `google-psa-range` | `/16` range for Private Service Access |

---

## Firewall Rules

| Rule | Protocol/Port | Source | Target |
|---|---|---|---|
| `allow-ssh-internet` | TCP 22 | `0.0.0.0/0` | `bastion` tag |
| `allow-ssh-bastion` | TCP 22 | `bastion` tag | `app` tag |
| `allow-lb-to-app` | TCP 8080 | GCP LB ranges | `app` tag |

---

## Application Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring MVC |
| App Server | Apache Tomcat 10.1 |
| Build Tool | Maven 3.9 |
| Database | MySQL 8.0 (Cloud SQL) |
| Cache | Memcached (Memorystore) |
| Messaging | RabbitMQ |
| OS | Ubuntu 24.04 LTS |

---

## Scripts

| Script | Purpose |
|---|---|
| `VPC.sh` | Creates VPC, subnets, Cloud NAT, firewall rules, and bastion host |
| `backend.sh` | Creates VPC peering, Cloud SQL, Memcache, and initializes the database |
| `frontend_1.sh` | Creates private DNS, golden VM, snapshot, image, MIG, backend service, URL map, HTTP proxy, and DNS authorization |
| `frontend_2.sh` | Creates SSL certificate, certificate map, HTTPS proxy, forwarding rules, and outputs the LB IP |

---

## Prerequisites

- GCP project with billing enabled
- `gcloud` CLI authenticated (`gcloud auth login`)
- A domain registered on Namecheap (or any registrar)
- An SSH key pair (`ssh-keygen -t ed25519`)
- The following APIs enabled:
  - `compute.googleapis.com`
  - `dns.googleapis.com`
  - `sqladmin.googleapis.com`
  - `memcache.googleapis.com`
  - `certificatemanager.googleapis.com`
  - `servicenetworking.googleapis.com`

---

## Deployment Steps

### 1. Configure variables
Edit the configuration section at the top of each script:
```bash
PROJECT_ID="your-gcp-project-id"
DOMAIN="yourdomain.com"
SUBDOMAIN="vprogcp"
SSH_KEY="ssh-ed25519 <your-public-key>"
DB_PASSWORD="your-secure-password"
```

### 2. Deploy VPC and networking
```bash
bash VPC.sh
```

### 3. Deploy backend services
```bash
bash backend.sh
```
Then SSH into the bastion and initialize the database:
```bash
ssh -i ~/.ssh/id_ed25519 devops@<BASTION_EXTERNAL_IP>
wget https://raw.githubusercontent.com/hkhcoder/vprofile-project/refs/heads/gcp/src/main/resources/db_backup.sql
apt update && apt install mysql-client -y
mysql -h <DB_PRIVATE_IP> -u root -p<DB_PASSWORD> accounts < db_backup.sql
```

### 4. Deploy frontend (Part 1) — MIG, LB, DNS auth
```bash
bash frontend_1.sh
```
Add the CNAME records output by the script to your Namecheap DNS.

### 5. Deploy frontend (Part 2) — SSL cert and HTTPS
```bash
bash frontend_2.sh
```
Wait for the certificate to reach `ACTIVE` state, then add an A record on Namecheap pointing `vprogcp.yourdomain.com` to the LB IP.

---

## DNS Setup (Namecheap)

| Type | Host | Value |
|---|---|---|
| CNAME | `<output from frontend_1.sh>` | `<output from frontend_1.sh>` |
| A | `vprogcp` | `<LB_IP from frontend_2.sh>` |

---

## Internal DNS Resolution

App instances resolve services by hostname, not IP:

| Hostname | Resolves To |
|---|---|
| `vprodb.vprofile.internal` | Cloud SQL private IP |
| `vpromc.vprofile.internal` | Memcache discovery endpoint IP |

---

## Security Design

- App servers have **no public IPs** — only reachable via bastion
- Cloud SQL accessible only via **private IP through VPC peering**
- Memorystore accessible only within the **authorized VPC**
- Cloud NAT handles outbound traffic — **no inbound exposure**
- Firewall rules enforce **least-privilege** access at every layer
- SSH access locked to **bastion → app** pattern only

---

## Cleanup

To delete all resources and avoid charges:
```bash
bash rollback.sh
```
