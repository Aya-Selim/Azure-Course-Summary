---
# 🧭 Accessing Azure

## 💡 You can access Azure using multiple tools:

### 🌐 Azure Portal (GUI)
- Web-based interface
- Easy to use
- Suitable for beginners
---

### 💻 Visual Studio

- Direct integration with Azure
- Publish apps بسهولة
- Manage App Services and resources

---

### 🧑‍💻 Visual Studio Code

- Lightweight editor
- Azure extensions available
- Good for development + deployment

---

### ☁️ Cloud Shell

- Built-in terminal inside Azure Portal
- Supports:
  - PowerShell (Windows style)
  - Bash (Linux style)

---

## ⚡ Why Cloud Shell is Important?

- Faster than GUI (no clicking)
- Scriptable (automation)
- Pre-configured with Azure CLI
- Can manage resources quickly

---

# 🛠️ Development on Azure

## ✏️ App Service Editor

### 💡 Definition:

- Online code editor inside Azure

---

## 📌 Features:

- Edit code directly in browser
- No need to deploy again
- Quick fixes and debugging

---

## ⚠️ Notes:

- Not recommended for production
- Use for quick edits only

---

# 🧠 Backend Perspective

- Use **Portal** for setup and monitoring
- Use **Visual Studio** for publishing APIs
- Use **Cloud Shell** for automation and scripting
- Use **App Service Editor** for quick fixes only

---

# 🎯 Key Takeaways

- Azure can be accessed via multiple tools (GUI + CLI)
- Cloud Shell is faster and more efficient than GUI
- Visual Studio simplifies deployment
- App Service Editor is useful for quick edits but not for production

## ⚙️ App Service Tools (Editor vs Diagnostic Console)

### ✏️ App Service Editor

#### 💡 Definition:

Online code editor inside Azure App Service (similar to VS Code)

#### 🧠 Usage:

- Edit application files directly from browser
- Modify code and configurations

#### ⚡ Behavior:

- Changes are applied immediately at runtime

#### 📌 Use Cases:

- Quick fixes
- Debugging small issues
- Editing configuration files

#### ⚠️ Notes:

- Not recommended for production
- No version control

---

### 🖥️ Diagnostic Console (Kudu)

#### 💡 Definition:

Tool for file system access and command execution

#### 🧠 Usage:

- Browse application files
- Run commands (CMD / PowerShell)
- Access logs and debug issues

#### ⚡ Behavior:

- Changes require manual save
- May require application restart

#### 📌 Use Cases:

- Troubleshooting
- Checking logs
- Managing deployment files

---

### ⚖️ Key Differences

| Feature        | App Service Editor | Diagnostic Console     |
| -------------- | ------------------ | ---------------------- |
| Type           | Code Editor        | File Manager + CLI     |
| Purpose        | Modify code        | Troubleshooting        |
| Runtime Effect | Immediate          | After save / restart   |
| Usage          | Quick edits        | Debugging & operations |

---

### 🔍 Process Explorer (Advanced Tool)

#### 💡 Definition:

Tool inside Kudu to monitor running processes

#### 🧠 Usage:

- View running processes
- Monitor CPU and memory usage
- Detect performance issues

#### 📌 Backend Use Case:

- Check if API is running
- Identify high resource usage
- Debug performance problems

---

### 🧠 Key Takeaways

- App Service Editor is for quick code changes
- Diagnostic Console is for debugging and system access
- Process Explorer helps monitor application performance

---


