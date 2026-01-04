# 🇬🇧 Factory Reset  
## 📘 Overview  
This page explains how to perform a factory reset on the Creality printer running CFS firmware.  
A factory reset is useful when persistent issues occur or when the system needs to be restored to its original state.

## 📦 Contents  
- When to perform a factory reset  
- Detailed procedure  
- What gets restored  
- What does NOT get changed  
- Post‑reset checks  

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

# Factory Reset – Creality K1 / K1 Max

This procedure performs a complete factory reset via SSH, also removing residues that the normal display reset does not remove.  
It is particularly useful before re-enabling root and reinstalling the Helper Script, to avoid errors due to files or configurations left from the previous system.

---

## 1. Connect via SSH

Access the printer via SSH.

---

## 2. Perform Complete Reset

Enter the following command:

```bash
echo "all" | nc -U /var/run/wipe.sock
```

---

## 3. Why Use This Reset

- The display reset works, but may leave some residues in the system.
- These residues can cause problems during:
  - the root procedure
  - Helper Script reinstallation
- The command above performs a more complete cleanup, reducing the risk of errors.

---

## 📝 Notes  
A factory reset restores many system components, but it may not fix issues caused by advanced configurations or manual modifications.

## 🔗 Links  
- [Connection Reset](./English%20Connection%20Reset)
- [English Guide](./English-Guide)
