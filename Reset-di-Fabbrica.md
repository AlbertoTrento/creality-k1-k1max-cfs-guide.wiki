# 🇮🇹 Reset di Fabbrica  
## 📘 Panoramica  
Questa pagina descrive come eseguire un reset di fabbrica sulla stampante Creality con firmware CFS, utile per ripristinare lo stato originale del sistema in caso di problemi persistenti.

## 📦 Contenuti  
- Quando effettuare un reset di fabbrica  
- Procedura dettagliata  
- Cosa viene ripristinato  
- Cosa NON viene toccato  
- Verifiche dopo il reset  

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




# Reset di Fabbrica – Creality K1 / K1 Max

Questa procedura esegue un reset completo di fabbrica tramite SSH, eliminando anche i residui che il normale reset dal display non rimuove.  
È particolarmente utile prima di eseguire nuovamente il root e reinstallare l'Helper Script, per evitare errori dovuti a file o configurazioni rimaste dal sistema precedente.

---

## 1. Connettersi a SSH

Accedere alla stampante tramite SSH.

---

## 2. Eseguire il reset completo

Inserire il seguente comando:  echo "all" | nc -U /var/run/wipe.sock


---

## 3. Perché usare questo reset

- Il reset dal display funziona, ma può lasciare alcuni residui nel sistema.
- Questi residui possono causare problemi durante:
  - la procedura di root
  - la reinstallazione dell’Helper Script
- Il comando sopra esegue una pulizia più completa, riducendo il rischio di errori.

---

## 📝 Note  
Il reset di fabbrica ripristina molte impostazioni, ma non sempre risolve problemi legati a configurazioni avanzate o modifiche manuali.

## 🔗 Collegamenti  
- [Reset dalla Connessione](./Reset%20dalla%20Connessione)
- [Guida Italiana](./Guida-Italiana)


