# ☁️ Lecture 01 — Cloud Fundamentals

## 📌 Overview

This lecture covers the basics of Cloud Computing, deployment models, and responsibility models.

---

## ☁️ Cloud Deployment Models

### 🌍 Public Cloud

- Infrastructure is owned by a cloud provider (e.g., Azure)
- Shared across multiple customers

### 🔒 Private Cloud

- Dedicated to a single organization
- Can be hosted on-premises or externally

### 🔗 Hybrid Cloud

- Combination of Public + Private cloud
- Used for flexibility and security

---

## ⚖️ Shared Responsibility Model

Defines who is responsible for what in cloud environments.

| Model       | Your Responsibility       | Cloud Provider Responsibility |
| ----------- | ------------------------- | ----------------------------- |
| On-Premises | Everything                | Nothing                       |
| IaaS        | OS, Runtime, Applications | Hardware, Network             |
| PaaS        | Application, Data         | OS, Runtime, Infrastructure   |
| SaaS        | Usage only                | Everything                    |

---

## 🧱 Service Models

### 🖥️ On-Prem (Packaged Software)

- Full control over infrastructure and software
- High cost and maintenance

---

### 🧱 IaaS (Infrastructure as a Service)

- You manage OS and applications
- Example: Virtual Machines

---

### ⚙️ PaaS (Platform as a Service)

- Focus on code and data only
- No need to manage OS or servers
- Example: App Services

---

### 📱 SaaS (Software as a Service)

- Ready-to-use applications
- No management required
- Examples:
  - OneDrive
  - GitHub
  - LinkedIn

---

## 🌐 Cloud Connectivity

### 🌍 Internet

- Standard public access

### 🔐 VPN

- Secure connection between on-prem and cloud

### ⚡ ExpressRoute

- Private dedicated connection
- More secure and faster than internet

---

## 🔄 Disaster Recovery (DR)

### 💡 Definition:

Ability to recover systems after failure

### 📌 Includes:

- Backup
- Replication
- Failover

---

## 💰 CapEx vs OpEx

### 💰 CapEx (Capital Expense)

- Upfront investment (buying servers)

### 💸 OpEx (Operational Expense)

- Pay-as-you-go model
- Used in cloud computing

---

## 🧠 Key Takeaways

- Cloud reduces infrastructure management
- Responsibility depends on service model
- PaaS is ideal for backend developers
- Cloud uses OpEx instead of CapEx
