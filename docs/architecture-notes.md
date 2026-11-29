# Architecture Notes — Lab 02

## What Is a 2-Tier Architecture?

A **2-tier (or two-tier) architecture** separates an application into two distinct layers:

| Tier | Role | This Lab |
|---|---|---|
| **Tier 1 — Presentation / Web** | Handles user-facing traffic from the internet | `vm-web-01` in `snet-web` |
| **Tier 2 — Data / Database** | Stores and processes data; never exposed to the internet | `vm-db-01` in `snet-db` |

This separation is a foundational **defense-in-depth** principle: even if the web server is compromised, an attacker still cannot directly reach the database from the internet.

---

## Why Not Just Use One VM?

You *could* run both a web server and a database on a single VM. In fact, many small hobby projects do. But this creates serious problems at scale and in production:

- **Security:** A single compromise exposes everything — web logic and all data.
- **Scaling:** You can't scale the web layer independently from the database layer.
- **Maintenance:** Patching the OS affects both services simultaneously.
- **Compliance:** Many standards (PCI-DSS, HIPAA, SOC 2) explicitly require data-tier isolation.

---

## IP Addressing Explained

```
VNet Address Space:  10.0.0.0/16
                     ↳ 65,536 total IP addresses available

  snet-web:  10.0.1.0/24  →  254 usable IPs (10.0.1.1 – 10.0.1.254)
  snet-db:   10.0.2.0/24  →  254 usable IPs (10.0.2.1 – 10.0.2.254)
```

Azure reserves the first 4 and last 1 IP in every subnet for internal use, so a /24 gives you 251 usable addresses, not 254 — but for planning purposes, /24 = ~250 hosts.

When `vm-db-01` gets a private IP of `10.0.2.4`, that's because Azure assigns IPs sequentially starting at `.4` (after the 3 reserved addresses at `.1`, `.2`, `.3`).

---

## How NSGs Work

A **Network Security Group (NSG)** is a stateful firewall that evaluates rules in **priority order** (lowest number = evaluated first).

```
Inbound traffic to vm-db-01
         │
         ▼
   Priority 100: Allow-Web-Subnet (10.0.1.0/24) → ALLOW ✓
         │
         ▼
   Priority 65000: AllowVnetInBound (Azure default) → ALLOW ✓
         │
         ▼
   Priority 65500: DenyAllInBound (Azure default) → DENY ✗
```

**Stateful** means: if an outbound connection is allowed (e.g., the DB server responds to the web server's request), the return traffic is automatically permitted without a separate inbound rule.

### Default Rules (Cannot Be Deleted)

Every NSG comes with these built-in rules:

| Priority | Name | Action | Description |
|---|---|---|---|
| 65000 | AllowVnetInBound | Allow | Allows all traffic within the VNet |
| 65001 | AllowAzureLoadBalancerInBound | Allow | Allows Azure health probes |
| 65500 | DenyAllInBound | Deny | Blocks everything else |

Our custom `Allow-Web-Subnet` rule at priority `100` runs *before* all of these, ensuring web-to-db traffic is explicitly permitted.

---

## The Jump Host Pattern

Since `vm-db-01` has no public IP, the only way to manage it is through `vm-web-01`. This is known as a **jump host** (or **bastion host**) pattern.

```
Your Computer
     │
     │  SSH (port 22)
     ▼
vm-web-01  (Public IP: x.x.x.x)
     │
     │  SSH (port 22) over private VNet
     ▼
vm-db-01  (Private IP: 10.0.2.4, No public IP)
```

**To SSH from the web server to the DB server**, you'd need to either:
1. Copy your `.pem` key onto the web server (less secure — not recommended for production)
2. Use **SSH agent forwarding**: `ssh -A -i key-lab02.pem azureuser@[web-public-ip]`, then `ssh azureuser@10.0.2.4`

> **Production alternative:** Azure offers a managed service called **Azure Bastion** that provides secure SSH/RDP access to private VMs through the browser — no public IPs and no jump hosts needed.

---

## Extending This Lab (Ideas)

Now that your 2-tier environment is running, here are ways to go further:

### Install a Web Server on vm-web-01
```bash
sudo apt update && sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
# Visit http://[public-ip] in your browser
```

### Install MySQL on vm-db-01 (jump in first)
```bash
sudo apt update && sudo apt install -y mysql-server
sudo systemctl enable mysql
```

### Add Azure Bastion
Replace the jump host pattern with Azure's managed Bastion service for safer, browser-based VM access with no public IPs on either VM.

### Add a Load Balancer
Put an **Azure Load Balancer** in front of `vm-web-01` and add a second web VM (`vm-web-02`) in `snet-web` for high availability.

---

## IaaS vs. PaaS Comparison (Lab 01 vs. Lab 02)

| | Lab 01 (Blob Storage) | Lab 02 (VMs + VNet) |
|---|---|---|
| **Service model** | PaaS / Serverless | IaaS |
| **You manage** | Only the HTML files | OS, software, networking config |
| **Azure manages** | Everything else | Physical hardware only |
| **Cost model** | Pay per GB stored + requests | Pay per VM hour (even when idle) |
| **Scalability** | Automatic | Manual (or with extra config) |
| **Use case** | Static content | Full control over compute & network |
