# 🇬🇧 Helper Script Installation  
## 📘 Overview  
This page explains how to install the Helper Scripts for CFS firmware on Creality K1 / K1C / K1 Max printers.  
Helper Scripts add advanced features, diagnostic tools, and automated procedures.

## 📦 Contents  
- Requirements  
- Preparation  
- Installation procedure  
- Installation verification  
- Future updates  
- Common issues  

---

## 🧩 Technical Section  
*(The original page content starts below. DO NOT modify it.)*

# 🧩 Helper Script Installation

## 🔌 SSH Connection

Connect via SSH.

---

## 📥 Install the Script in the `/usr/data` Folder

Enter the following command to install the script in the `usr/data` folder:

```bash
git clone --depth 1 https://github.com/Guilouz/Creality-Helper-Script.git  /usr/data/helper-script
```

---

## ▶️ Execute the Script

Enter this command to execute the script:

```bash
sh /usr/data/helper-script/helper.sh
```

---

## 🛠 Problems During Repository Clone

If you encounter a problem cloning the Helper Script repository, enter this command before cloning:

```bash
git config --global http.sslVerify false
```

Also, make sure the system date and time are correct.  
See the **Modify Date and Time** section.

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

---

## 📝 Notes  
Helper Scripts do not modify the original firmware; they extend functionality through additional components.

## 🔗 Links  
- [Entware](./English%20Entware)
- [English Guide](./English-Guide)
