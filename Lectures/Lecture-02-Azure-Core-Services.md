# ⚙️ Lecture 02 — Azure Core Services

## 📌 Overview

This lecture introduces core Azure concepts such as Resource Groups, Virtual Machines, App Services, and Access Control.

---

## 📁 Resource Group

### 💡 Definition:

A logical container for Azure resources

### 📌 Key Points:

- Every resource must belong to a Resource Group
- Used for organization and management

---

## 🌍 Regions & Availability Zones

### 🌍 Region

- Geographic location of data centers

### 🏢 Availability Zone

- Multiple data centers within a region
- Ensures high availability

---

## 🖥️ Virtual Machine (VM)

### 💡 Definition:

A virtual server in the cloud (IaaS)

---

### 🧩 Creation Steps:

1. Choose Image
   - OS (Windows/Linux)
   - Optional software (SQL Server, etc.)

2. Select Size
   - CPU
   - RAM

3. Configure Resources
   - Storage
   - Network

---

### ⚠️ Important Notes:

- VM creates multiple resources (disk, network)
- Be careful with cost

---

## 🔗 Remote Desktop Connection (RDP)

### Methods:

- Download RDP file
- Manual connection using IP and port

---

## 👥 Access Control (IAM)

### 💡 Purpose:

Control who can access resources

---

### 🔐 Roles:

- **Reader**
  - View only

- **Contributor**
  - Create and modify resources

---

### 📌 Steps:

1. Open Subscription
2. Go to Access Control (IAM)
3. Add role to user

---

## ⚙️ App Service

### 💡 Definition:

Platform to host web apps and APIs (PaaS)

---

### 🎯 Use Case:

- Hosting backend APIs (ASP.NET Core)

---

## 📦 App Service Plan

### 💡 Definition:

A group of App Services sharing same resources

---

### 📌 Key Points:

- Same region
- Same pricing tier
- Can host multiple apps

---

## 💰 Cost Factors:

- Region
- Compute resources (CPU/RAM)
- Scaling

---

## 📂 Deployment Methods

- GitHub Actions (recommended)
- Azure DevOps Pipelines
- FTPS (manual upload)
- Zip Deploy

---

## 🧠 Key Takeaways

- Resource Groups organize services
- Regions improve availability
- VM gives full control (IaaS)
- App Service simplifies deployment (PaaS)
- IAM manages access and security
