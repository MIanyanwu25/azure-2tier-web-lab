# Lab 02: Building a Secure 2-Tier Web Application

**Author:** Jhante Charles
**Estimated Time:** 60 Minutes
**Difficulty:** 🟢 Beginner

---

## 📋 Objective

In this lab, you will build a classic **IaaS (Infrastructure as a Service)** architecture. You will create a Virtual Network with two subnets — a **Public** subnet for a Web Server and a **Private** subnet for a Database Server. You will then configure **Network Security Groups (NSGs)** to ensure the Database Server is protected from the internet and can only be accessed by the Web Server.

This lab creates a working environment where you can learn and test network connectivity from the platform level. Once complete, you can extend it further — for example, actually hosting a website on the Web VM or installing Microsoft SQL on the DB VM.

---

## 🏗️ Architecture
<img width="5481" height="7101" alt="diagram" src="https://github.com/user-attachments/assets/4f07bdbf-90a9-4145-a147-4238aa3caf19" />

```

                       ┌──────────────────────────────────┐
  Internet              │         vnet-lab02 (10.0.0.0/16) │
     │                  │                                  │
     ▼                  │  ┌──────────────────────────┐    │
  Public IP ───────────►│  │  snet-web (10.0.1.0/24)  │    │
                        │  │       vm-web-01           │    │
                        │  └────────────┬─────────────┘    │
                        │               │ (internal only)   │
                        │  ┌────────────▼─────────────┐    │
                        │  │  snet-db  (10.0.2.0/24)  │    │
                        │  │       vm-db-01            │    │
                        │  │    (No Public IP) 🔒      │    │
                        │  └──────────────────────────┘    │
                        └──────────────────────────────────┘
```

---

## ✅ Prerequisites

- [ ] Active Azure Subscription
- [ ] Completed Week 2 Video Modules
- [ ] Terminal installed (macOS/Linux: built-in; Windows: Git Bash or Windows Terminal)

---

## 🏷️ Lab Variables (Naming Convention)

| Variable | Value |
|---|---|
| **Resource Group** | `rg-lab02-[yourname]` |
| **VNet Name** | `vnet-lab02` |
| **Subnet 1 (Public)** | `snet-web` — `10.0.1.0/24` |
| **Subnet 2 (Private)** | `snet-db` — `10.0.2.0/24` |
| **Web VM** | `vm-web-01` |
| **Database VM** | `vm-db-01` |
| **SSH Key** | `key-lab02` |

---

## 🚀 Step-by-Step Instructions

### Phase 1: The Network Foundation

1. In the [Azure Portal](https://portal.azure.com), search for **Virtual Networks** → **Create**.
2. **Basics tab:**
   - **Resource Group:** Create New → `rg-lab02-[yourname]`
   - **Name:** `vnet-lab02`
   - **Region:** East US
3. **IP Addresses tab:**
   - **Address space:** `10.0.0.0/16`
   - **Subnet 1:** Name: `snet-web` | Range: `10.0.1.0/24`
   - **Subnet 2:** Name: `snet-db` | Range: `10.0.2.0/24`
4. Click **Review + create** → **Create**.

---

### Phase 2: Deploy the Web Server (Front End)

1. Search for **Virtual Machines** → **Create**.
2. **Basics tab:**
   - **Resource Group:** `rg-lab02-[yourname]`
   - **Name:** `vm-web-01`
   - **Region:** East US
   - **Image:** Ubuntu Server 20.04 LTS
   - **Size:** Standard_B1s
   - **Key pair name:** `key-lab02`
   - **Public inbound ports:** Allow selected → **HTTP (80)** and **SSH (22)**
3. **Networking tab:**
   - **Virtual Network:** `vnet-lab02`
   - **Subnet:** `snet-web`
   - **Public IP:** Create New (Standard)
4. Click **Review + create** → **Create**.

> **📥 Important:** Download the private key (`.pem`) when prompted. You will not be able to download it again.

---

### Phase 3: Deploy the Database Server (Back End)

1. Create another **Virtual Machine**.
2. **Basics tab:**
   - **Resource Group:** `rg-lab02-[yourname]`
   - **Name:** `vm-db-01`
   - **Region:** East US
   - **Image:** Ubuntu Server 20.04 LTS
   - **Size:** Standard_B1s
   - **Key pair name:** Use existing key stored in Azure → `key-lab02`
   - **Public inbound ports:** Allow selected → **SSH (22)**
3. **Networking tab (⚠️ CRITICAL):**
   - **Virtual Network:** `vnet-lab02`
   - **Subnet:** `snet-db` ← *Make sure to change this!*
   - **Public IP:** **None** ← *This server must NOT have a public IP*
4. Click **Review + create** → **Create**.

---

### Phase 4: Validate Connectivity (The "Jump")

Since `vm-db-01` has no public IP, you cannot connect to it directly from your home computer. You must SSH into the Web Server first, then **jump** to the DB server from there.

**Step 1 — Get the DB Server's Private IP:**
- Go to the `vm-db-01` resource in the portal.
- Look for **Private IP address** — it should be `10.0.2.4`. Copy it.

**Step 2 — SSH into the Web Server:**
```bash
# Navigate to the directory where your .pem key is stored
cd ~/Downloads   # or wherever you saved key-lab02.pem

# Set correct permissions on the key (required on Mac/Linux)
chmod 400 key-lab02.pem

# SSH into the web server
ssh -i key-lab02.pem azureuser@[public-ip-of-vm-web-01]
```

**Step 3 — Test internal connectivity from the Web Server:**
```bash
# From inside vm-web-01, ping the database server
ping 10.0.2.4
```

You should see replies — this confirms both VMs are communicating inside the VNet. Press `Ctrl + C` to stop.

---

### Phase 5: Configure the Firewall (NSG)

Currently `vm-db-01` accepts traffic from anywhere inside the VNet. This phase locks it down so **only the Web Subnet** can reach it.

1. Go to `vm-db-01` → **Networking** tab.
2. Click the **Network Security Group** link (e.g., `vm-db-01-nsg`).
3. Click **Inbound security rules** → **+ Add**.
4. Configure the rule:

| Field | Value |
|---|---|
| **Source** | IP Addresses |
| **Source IP / CIDR** | `10.0.1.0/24` (the Web Subnet) |
| **Source port ranges** | `*` |
| **Destination** | Any |
| **Service** | Custom |
| **Destination port ranges** | `*` (or `3306` for MySQL / `5432` for PostgreSQL) |
| **Action** | Allow |
| **Priority** | `100` |
| **Name** | `Allow-Web-Subnet` |

5. Click **Add**.

> **Note:** Because `vm-db-01` has no public IP, internet traffic is already blocked at the network layer. This NSG rule makes the allowlist explicit and enforces least-privilege access internally.

---

## 🔧 Troubleshooting

| Issue | Fix |
|---|---|
| **Ping fails between VMs** | Verify `vm-db-01` was placed in `snet-db`, not `snet-web`. Confirm both VMs are in `vnet-lab02`. |
| **Can't SSH directly into vm-db-01** | Expected — there is no public IP. SSH into `vm-web-01` first, then jump to the DB server from there. |
| **Permission denied (publickey)** | Run `chmod 400 key-lab02.pem` before connecting. The key file must not be publicly readable. |

---

## 🧹 Clean Up Resources

> **Important:** Always delete lab resources when finished to avoid charges.

1. Go to **Resource Groups** in the Azure Portal.
2. Click `rg-lab02-[yourname]`.
3. Click **Delete resource group**.
4. Type the resource group name to confirm.
5. Click **Delete**.

This removes the VNet, both VMs, their disks, NICs, NSGs, and the public IP in one action.

---

## 📁 Repository Structure

```
azure-2tier-web-lab/
├── README.md                    # Full lab SOP and instructions
└── docs/
    └── architecture-notes.md   # Deeper explanation of networking concepts
```

---

## 📚 Key Concepts Covered

- **IaaS (Infrastructure as a Service)** — You manage the VMs; Azure manages the physical hardware
- **Virtual Network (VNet)** — An isolated, private network in Azure
- **Subnets** — Logical segments of a VNet for organizing and isolating resources
- **Network Security Groups (NSGs)** — Azure's stateful firewall; controls inbound/outbound traffic with rules
- **Jump Host / Bastion pattern** — Accessing private resources through a public-facing intermediary
- **Least Privilege Networking** — Only allowing the minimum traffic necessary between tiers
