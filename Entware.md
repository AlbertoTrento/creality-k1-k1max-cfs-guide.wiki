# 🇮🇹 Entware  
## 📘 Panoramica  
Questa pagina descrive come installare e utilizzare Entware sulla stampante Creality con firmware CFS.  
Entware permette di aggiungere pacchetti avanzati e strumenti Linux, ampliando le funzionalità del sistema.

## 📦 Contenuti  
- Cos’è Entware  
- Requisiti  
- Procedura di installazione  
- Gestione dei pacchetti  
- Rimozione o ripristino  
- Problemi comuni  

---

## 🧩 Sezione Tecnica  
*(Il contenuto originale della pagina inizia qui sotto. NON modificarlo.)*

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



# 📦 Entware

## 🔐 Ripristino dei diritti di accesso root

Prima di tutto dopo il reset e l'aggiornamento bisogna ripristinare i diritti di accesso come root della stampante.

Sull'interfaccia dello schermo, vai su:

Settings → Root account information

Esamina attentamente la clausola di non responsabilità, seleziona la casella dell'accordo, aspetta 30 secondi e clicca sul pulsante:

OK

L'accesso root è ora abilitato, puoi cliccare sul pulsante:

OK

Ora puoi connetterti a SSH (la guida è disponibile qui) con:

Utente: root  
Password: creality_2023

---

## 🛠 Installazione manuale di Git

Git sembra essere rotto sul firmware del kit di aggiornamento CFS della serie K1 e di conseguenza dovrai installarlo manualmente come segue…

### 1. SSH nella macchina

Accedi alla stampante tramite SSH.

### 2. Installa Entware

**📋 Comando da copiare ed eseguire:**

```bash
wget http://bin.entware.net/mipselsf-k3.4/installer/generic.sh  -O - | sh
```

### 3. Aggiungi Entware al tuo percorso

**📋 Comando da copiare ed eseguire:**

```bash
export PATH=/opt/bin:/opt/sbin:$PATH
```

### 4. Aggiorna e installa GIT

**📋 Comando da copiare ed eseguire:**

```bash
opkg update
```

**📋 Comando da copiare ed eseguire:**

```bash
opkg install git-http
```

**📋 Comando da copiare ed eseguire (opzionale):**

```bash
opkg install git  # (Optional, if git is missing)
```


Ora Git verrà installato e lo script Helper potrà essere clonato da Git sulla tua stampante secondo la Wiki.
---

## 📝 Note  
L’installazione di Entware modifica il filesystem della stampante: procedere solo se necessario.

## 🔗 Collegamenti  
- [Installazione Helper Script](./Installazione%20Helper%20Script)
- [Guida Italiana](./Guida-Italiana)

