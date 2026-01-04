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




🔄 Reset della Connessione di Rete

Questa procedura resetta solo la configurazione di rete della stampante, utile per risolvere problemi di connessione senza perdere altre impostazioni.

---

## 1. Connettersi a SSH

Accedi alla stampante tramite SSH (la guida è disponibile [qui](./Accesso-SSH)).

---

## 2. Reset della Configurazione di Rete

Per resettare solo la configurazione di rete, puoi:

### Opzione A: Reset tramite Interfaccia
Vai su:
Settings → Network → Reset Network Settings

### Opzione B: Reset tramite SSH (se disponibile)
Alcune versioni del firmware permettono di resettare la rete tramite comandi SSH specifici.

---

## 3. Riconnessione alla Rete

Dopo il reset, è necessario ricollegare la stampante alla rete dall'interfaccia dello schermo:

Settings → Network tab

Configura nuovamente:
- SSID della rete Wi-Fi
- Password della rete
- Impostazioni IP (se necessario)

---

## ⚠️ Differenza con Reset di Fabbrica

**Reset dalla Connessione**: Resetta solo le impostazioni di rete  
**Reset di Fabbrica**: Resetta TUTTE le impostazioni del sistema (più invasivo)

Se hai bisogno di un reset completo, consulta la pagina [Reset di Fabbrica](./Reset-di-Fabbrica).

---

## 📝 Note  
Il reset della connessione resetta solo le impostazioni di rete. Non influisce su altre configurazioni, file utente o impostazioni di stampa. Per un reset completo del sistema, consulta [Reset di Fabbrica](./Reset-di-Fabbrica).

## 🔗 Collegamenti  
- [Accesso SSH](./Accesso-SSH)
- [Guida Italiana](./Guida-Italiana)
