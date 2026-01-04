# 🇬🇧 Connection Reset  
## 📘 Overview  
This page explains how to perform a connection reset on the Creality printer running CFS firmware, useful for resolving network issues or temporary communication problems.

## 📦 Contents  
- When a reset is needed  
- Step-by-step procedure  
- Post-reset checks  
- Useful links  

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

🔄 Network Connection Reset

This procedure resets only the printer's network configuration, useful for resolving connection issues without losing other settings.

---

## 1. Connect via SSH

Access the printer via SSH (the guide is available [here](./English-SSH-Access)).

---

## 2. Reset Network Configuration

To reset only the network configuration, you can:

### Option A: Reset via Interface
Go to:
Settings → Network → Reset Network Settings

### Option B: Reset via SSH (if available)
Some firmware versions allow resetting the network via specific SSH commands.

---

## 3. Reconnect to Network

After the reset, you need to reconnect the printer to the network from the screen interface:

Settings → Network tab

Reconfigure:
- Wi-Fi network SSID
- Network password
- IP settings (if necessary)

---

## ⚠️ Difference with Factory Reset

**Connection Reset**: Resets only network settings  
**Factory Reset**: Resets ALL system settings (more invasive)

If you need a complete reset, see the [Factory Reset](./English-Factory-Reset) page.

---

## 📝 Notes  
A connection reset resets only network settings. It does not affect other configurations, user files, or print settings. For a complete system reset, see [Factory Reset](./English-Factory-Reset).

## 🔗 Links  
- [SSH Access](./English-SSH-Access)
- [English Guide](./English-Guide)
