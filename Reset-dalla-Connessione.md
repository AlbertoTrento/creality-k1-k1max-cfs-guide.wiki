# 🇮🇹 Reset dalla Connessione  
## 📘 Panoramica  
Questa pagina spiega come eseguire un reset della connessione sulla stampante Creality con firmware CFS, utile per risolvere problemi di rete o blocchi temporanei.

## 📦 Contenuti  
- Quando è necessario il reset  
- Procedura passo passo  
- Verifiche dopo il reset  
- Collegamenti utili  

---

## 🧩 Sezione Tecnica  
*(Il contenuto originale della pagina inizia qui sotto. NON modificarlo.)*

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




🔄 Reset della connessione SSH
🔌 Connessione SSH
Connettiti a SSH (la guida è disponibile qui).

🧹 Reset completo di fabbrica
Inserisci il seguente comando per eseguire un reset completo di fabbrica:

echo "all" | nc -U /var/run/wipe.sock

Una volta eseguito, appare il messaggio e la stampante si riavvia con le impostazioni ripristinate ai valori predefiniti.
ok

🌐 Riconnessione alla rete
È necessario ricollegare la stampante alla rete dall'interfaccia dello schermo in:

Settings → Network tab

---

## 📝 Note  
Il reset della connessione non influisce sui dati utente o sulle configurazioni principali.

## 🔗 Collegamenti  
- [Accesso SSH](./Accesso-SSH)
- [Guida Italiana](./Guida-Italiana)
