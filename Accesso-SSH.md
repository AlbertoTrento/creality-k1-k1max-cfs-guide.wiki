> ## 🧭 Navigazione Rapida — Tech Panel
> 
> ### 🛡️ Accesso & Reset
> 🔷 [[Accesso SSH]]  
> 🔶 [[Reset dalla Connessione]]  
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


# Accesso SSH alla Creality K1 / K1C / K1 Max (con MobaXterm)

Questa guida spiega come accedere alla stampante tramite SSH usando MobaXterm, in modo semplice e veloce.

---

## 1. Requisiti

- Stampante collegata alla stessa rete del PC
- Firmware CFS installato
- IP della stampante (lo trovi nel menu di rete della K1/K1 Max)
- Programma MobaXterm installato sul PC

---

## 2. Installare MobaXterm

Scarica MobaXterm dal sito ufficiale:
https://mobaxterm.mobatek.net/

Installa la versione gratuita (Home Edition).

---

## 3. Aprire una sessione SSH

1. Avvia MobaXterm.
2. In alto a sinistra clicca su **Session**.
3. Seleziona **SSH**.

---

## 4. Inserire i dati della stampante

Nella schermata SSH:

- Nel campo **Remote host** inserisci l’IP della stampante  
  (esempio: `192.168.1.120`)
- Spunta **Specify username**
- Nel campo username scrivi:  root


Clicca **OK**.

---

## 5. Inserire la password

Si aprirà una finestra nera (il terminale SSH).

Quando richiesto, inserisci la password: creality_2023


Nota: mentre digiti la password non compare nulla sullo schermo. È normale.

Premi **Invio**.

---

## 6. Confermare la chiave SSH

Se compare una finestra che chiede di accettare la chiave di sicurezza, clicca **Yes**.

---

## 7. Accesso completato

Ora sei collegato alla stampante tramite SSH.  
Puoi eseguire comandi e accedere ai file di sistema.

---

## Comandi utili
ls -la        # mostra file e cartelle
df -h         # spazio disponibile
top           # processi attivi
reboot        # riavvia la stampante



---

---

## 📝 Note  
Assicurati che la stampante sia raggiungibile in rete prima di procedere con l’accesso SSH.

## 🔗 Collegamenti  
- [Guida Italiana](./Guida-Italiana)
- [Installazione Helper Script](./Installazione-Helper-Script)
