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

🔄 SSH Connection Reset
🔌 SSH Connection
Connect via SSH (the guide is available here).

🧹 Complete Factory Reset
Enter the following command to perform a complete factory reset:

```bash
echo "all" | nc -U /var/run/wipe.sock
```

Once executed, the message appears and the printer reboots with settings restored to default values.
```
ok
```

🌐 Reconnect to Network
You need to reconnect the printer to the network from the screen interface in:

Settings → Network tab

---

## 📝 Notes  
A connection reset does not affect user data or main configurations.

## 🔗 Links  
- [SSH Access](./English-SSH-Access)
- [English Guide](./English-Guide)
