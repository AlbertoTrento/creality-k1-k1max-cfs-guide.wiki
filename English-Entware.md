# 🇬🇧 Entware  
## 📘 Overview  
This page explains how to install and use Entware on Creality printers running CFS firmware.  
Entware allows you to add advanced Linux packages and tools, extending the capabilities of the system.

## 📦 Contents  
- What Entware is  
- Requirements  
- Installation procedure  
- Package management  
- Removal or restoration  
- Common issues  

---

## 🧩 Technical Section  
*(The original page content starts below. DO NOT modify it.)*

> ## 🧭 Quick Navigation — Tech Panel
> 
> ### 🛡️ Access & Reset
> 🔷 [[SSH Access]]  
> 🔸 [[Factory Reset]]
> 
> ### ⚙️ Firmware & Modifications
> 🟣 [[Firmware Update]]  
> 🟤 [[Entware]]  
> 🟡 [[Helper Script Installation]]
> 
> ### 📘 Final Info
> 🔳 [[Final Notes]]
> 
> ### 🧩 Tools
> 🔲 [[Template-page]]  
> 🔳 [[Header & Footer]]

# 📦 Entware

## 🔐 Restore Root Access Rights

First of all, after reset and update, you need to restore root access rights to the printer.

On the screen interface, go to:

Settings → Root account information

Carefully review the disclaimer, check the agreement box, wait 30 seconds, and click the button:

OK

Root access is now enabled, you can click the button:

OK

Now you can connect via SSH (the guide is available here) with:

User: root  
Password: creality_2023

---

## 🛠 Manual Git Installation

Git appears to be broken on the CFS upgrade kit firmware for the K1 series and consequently you will need to install it manually as follows…

### 1. SSH into the machine

Access the printer via SSH.

### 2. Install Entware

**📋 Command to copy and execute:**

```bash
wget http://bin.entware.net/mipselsf-k3.4/installer/generic.sh  -O - | sh
```

### 3. Add Entware to your PATH

**📋 Command to copy and execute:**

```bash
export PATH=/opt/bin:/opt/sbin:$PATH
```

### 4. Update and Install GIT

**📋 Command to copy and execute:**

```bash
opkg update
```

**📋 Command to copy and execute:**

```bash
opkg install git-http
```

**📋 Command to copy and execute (optional):**

```bash
opkg install git  # (Optional, if git is missing)
```

Now Git will be installed and the Helper script can be cloned from Git on your printer according to the Wiki.

---

## 📝 Notes  
Installing Entware modifies the printer’s filesystem. Proceed only if necessary.

## 🔗 Links  
- [Helper Script Installation](./English%20Helper%20Script%20Installation)
- [English Guide](./English-Guide)
