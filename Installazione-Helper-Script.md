# 🇮🇹 Installazione Helper Script  
## 📘 Panoramica  
Questa pagina descrive come installare gli Helper Script per firmware CFS sulle stampanti Creality K1 / K1C / K1 Max.  
Gli Helper Script aggiungono funzionalità avanzate, strumenti diagnostici e procedure automatizzate.

## 📦 Contenuti  
- Requisiti  
- Preparazione  
- Procedura di installazione  
- Verifica dell’installazione  
- Aggiornamenti futuri  
- Problemi comuni  

---

## 🧩 Sezione Tecnica  
*(Il contenuto originale della pagina inizia qui sotto. NON modificarlo.)*

# 🧩 Installazione Helper Script

## 🔌 Connessione SSH

Connettiti a SSH.

---

## 📥 Installazione dello script nella cartella `/usr/data`

**📋 Comando da copiare ed eseguire:**

```bash
git clone --depth 1 https://github.com/Guilouz/Creality-Helper-Script.git  /usr/data/helper-script
```

---

## ▶️ Esecuzione dello script

**📋 Comando da copiare ed eseguire:**

```bash
sh /usr/data/helper-script/helper.sh
```

---

## 🛠 Problemi durante il clone del repository

Se incontri un problema per clonare il repository di Helper Script, inserisci questo comando prima di clonare:

**📋 Comando da copiare ed eseguire:**

```bash
git config --global http.sslVerify false
```


Inoltre, assicurati che la data e l'ora del sistema siano corrette.  
Vedi la sezione **Modifica Data e ora**.

> ## 🧭 Navigazione Rapida — Tech Panel
> 
> ### 🛡️ Accesso & Reset
> 🔷 [[Accesso SSH]]  
> 🔸 [[Reset di Fabbrica]]
> 
> ### ⚙️ Firmware & Modifiche
> 🟣 [[Aggiornamento Firmware]]  
> 🟤 [[Entware]]  
> 🟡 [[Installazione Helper Script]]
> 
> ### 📘 Info Finali
> 🔳 [[Note Finali]]
> 
> ### 🧩 Strumenti
> 🔲 [[Template-pagina]]  
> 🔳 [[Header & Footer]]
---

## 📝 Note  
Gli Helper Script non modificano il firmware originale, ma aggiungono funzionalità tramite estensioni.

## 🔗 Collegamenti  
- [Entware](./Entware)
- [Guida Italiana](./Guida-Italiana)

