# 🚀 Lecture 03 — Azure Deployment & Database

## 📌 Overview

This lecture covers how to publish applications from Visual Studio to Azure, and how to work with Azure SQL Database.

---

# 🚀 Application Deployment from Visual Studio

## 💡 Publishing Options

From Microsoft Visual Studio, you can publish your application using:

- Azure (direct deployment)
- Import (local files / folder / zip)

---

## ☁️ Publish to Azure

### 📌 Steps:

1. Right-click on project → Publish
2. Choose **Azure**
3. Select target:
   - App Service (recommended)
   - Virtual Machine (VM)

---

## 🔐 Sign in to Azure

When you sign in:

- Visual Studio shows:
  - Subscriptions
  - Resource Groups
  - Existing App Services

---

## ⚡ Create App Service from Visual Studio

You can:

- Select existing App Service  
  OR
- Create a new one directly from Visual Studio

---

## 📦 Publish Without Sign-in

### 💡 Using Publish Profile

- You can deploy without logging in
- Download **Publish Profile (.xml)** from Azure Portal

### 📌 Then:

- Import profile into Visual Studio
- Deploy directly

---

# 🗄️ Azure SQL Database

## 💡 Definition:

Managed relational database in Azure

---

## ⚙️ Creation Steps:

1. Create SQL Server (logical server)
   - Name
   - Admin username
   - Password
   - Region

2. Create Database
   - Choose server
   - Set database name

---

## 📌 Important Notes:

- SQL Server in Azure = **logical container**
- Not physical server

---

## 💰 Cost Factors:

- Database size
- Performance tier
- Execution time of queries

👉 Faster queries = more resources = higher cost

---

## ⚠️ Limitations (Compared to On-Prem SQL Server)

Azure SQL Database does NOT include:

- Backup/Restore (handled differently)
- SQL Server Agent (Jobs)
- Reporting Services

👉 These are separate Azure services with additional cost

---

## 🔐 Connecting to Azure SQL Database

### Step 1: Allow Access

You must allow your IP:

- Go to Azure Portal
- Open **SQL Server (not database)**
- Configure Firewall

---

### Step 2: Add IP Address

- Add your IP (e.g., 102.x.x.x)
- Or range of IPs

---

### Step 3: Connect Using SSMS

Open:

- SQL Server Management Studio (SSMS)

Enter:

- Server name
- Username
- Password

---

# 🔄 Data Migration to Azure

## 🛠️ Tool:

Microsoft Data Migration Assistant (DMA)

---

## 💡 Purpose:

Move database from local SQL Server to Azure

---

## 📌 Migration Options:

- Schema only
- Data only
- Both schema + data

---

## 🚀 Migration Steps:

1. Connect to source (local SQL Server)
2. Select target (Azure SQL)
3. Select database objects
4. Generate scripts
5. Deploy schema
6. Migrate data

---

# 🧠 Backend Perspective

- Use App Service for hosting APIs
- Use Azure SQL for relational data
- Use Publish Profile for quick deployment
- Use CI/CD (GitHub Actions) for production

---

# 🎯 Key Takeaways

- Visual Studio can deploy directly to Azure
- Publish Profile allows deployment without login
- Azure SQL is managed but has limitations
- Firewall configuration is required for access
- Data migration can be done using DMA tool
