# 🇬🇧 SSH Access  
## 📘 Overview  
This page explains how to access the printer via SSH on CFS firmware, providing a clear and professional procedure for technical users.

## 📦 Contents  
- Requirements for SSH access  
- Step-by-step procedure  
- Common issues  
- Diagnostics and verification  

---

## 🧩 Technical Section  
*(The original page content starts below. DO NOT modify it.)*

> ## 🧭 Quick Navigation — Tech Panel
> 
> ### 🛡️ Access & Reset
> 🔷 [[SSH Access]]  
> 🔶 [[Connection Reset]]  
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

# SSH Access to Creality K1 / K1C / K1 Max (with MobaXterm)

This guide explains how to access the printer via SSH using MobaXterm, in a simple and fast way.

---

## 1. Requirements
- Printer connected to the same network as the PC  
- CFS firmware installed  
- Printer IP address (you can find it in the network menu of K1/K1 Max)  
- MobaXterm program installed on the PC  

---

## 2. Install MobaXterm
Download MobaXterm from the official website:  
https://mobaxterm.mobatek.net/

Install the free version (Home Edition).

---

## 3. Open an SSH session
- Launch MobaXterm  
- Click on **Session** in the top left  
- Select **SSH**

---

## 4. Enter printer data
In the SSH screen:

- In the **Remote host** field, enter the printer's IP address  
  (example: `192.168.1.120`)  
- Check **Specify username**  
- In the **username** field, type: `root`  
- Click **OK**

---

## 5. Enter the password
A black window will open (the SSH terminal).

When prompted, enter the password:

```text
creality_2023

Note: while typing the password, nothing appears on the screen. This is normal.

Press Enter.

6. Confirm the SSH key
If a window appears asking to accept the security key, click Yes.

7. Access completed
You are now connected to the printer via SSH.
You can execute commands and access system files.

---

## 📝 Notes  
Ensure the printer is reachable on the network before attempting SSH access.

## 🔗 Links  
- [English Guide](./English-Guide)
- [Helper Script Installation](./English-Helper-Script-Installation)
