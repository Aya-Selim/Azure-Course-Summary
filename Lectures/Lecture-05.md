# 🔐 Azure Active Directory (Identity & Access)

## 📌 Overview

Azure Active Directory (Azure AD) is a cloud-based identity and access management service used to manage users, groups, and authentication.

---

## 🧠 What is Azure Active Directory?

- Logical directory (like a database)
- Contains:
  - Users
  - Groups
  - Devices
  - Applications

---

## 🌐 Key Concept

👉 Azure AD = Identity Database  
👉 Access Control (IAM) = Permission System

---

## 🔗 Relationship Between IAM and Azure AD

- Azure AD stores identities (users, groups)
- IAM assigns roles (permissions) to those identities

📌 Example:

- User stored in Azure AD
- IAM gives user "Contributor" role on a resource

---

## 👥 Users & Groups

### 👤 Users

- Individual accounts (developers, admins, etc.)

### 👥 Groups

- Collection of users (and sometimes devices)

📌 Benefits:

- Assign role to group instead of each user
- Easier management

---

## 🏢 Tenant & Domain

### 💡 Tenant:

- Instance of Azure AD
- Created automatically when you create Azure account

---

### 🌐 Domain:

- Default domain is created automatically  
  Example:
  yourname.onmicrosoft.com

---

## 🔄 Role Management (IAM)

### 💡 Purpose:

Control access to Azure resources

---

### 🔐 Common Roles:

- **Reader** → view only
- **Contributor** → create & edit
- **Owner** → full access

---

### 📌 Important:

IAM roles are assigned to:

- Users
- Groups
- Service Principals

---

## 🔗 Identity Providers (Social Login)

### 💡 Concept:

Allow users to log in using external accounts

---

### 📌 Examples:

- Facebook
- Google
- Microsoft Account

---

## 🔐 Authentication Flow Example

👉 "Login with Facebook"

1. User clicks login with Facebook
2. Azure redirects to Facebook
3. User logs in
4. Facebook sends identity info back to Azure
5. Azure grants access

---

## 📊 Access Scope

### 💡 Definition:

Defines what data the app can access from identity provider

---

### 📌 Examples:

- public profile
- email
- name
- profile picture

---

### ⚠️ Important:

- User must approve requested scope
- More scope = more permissions

---

## 🧠 Backend Perspective

- Azure AD manages authentication (who you are)
- IAM manages authorization (what you can do)
- Groups simplify permission management
- External identity providers enable social login

---

## 🎯 Key Takeaways

- Azure AD = identity store (users, groups)
- IAM = role-based access control
- Tenant = your organization in Azure
- Groups help manage permissions efficiently
- Identity providers enable login via external platforms
