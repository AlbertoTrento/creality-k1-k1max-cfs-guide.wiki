# 🇮🇹 Note Finali

## 📘 Panoramica
Questa pagina contiene informazioni finali, suggerimenti e collegamenti utili per completare la configurazione e l'utilizzo degli Helper Script su firmware CFS.

---

## ✅ Checklist Post-Installazione

Dopo aver completato l'installazione degli Helper Script, verifica:

- [ ] Accesso SSH funzionante
- [ ] Entware installato correttamente (se necessario)
- [ ] Helper Script installato e funzionante
- [ ] Connessione di rete stabile
- [ ] Data e ora del sistema corrette

---

## 🔗 Collegamenti Utili

### Documentazione
- [Guida Italiana](./Guida-Italiana)
- [Introduzione](./Introduzione)
- [Installazione Helper Script](./Installazione-Helper-Script)

### Repository
- [Creality Helper Script](https://github.com/Guilouz/Creality-Helper-Script) - Repository ufficiale degli Helper Script

### Risorse Creality
- [Creality Cloud Downloads](https://www.crealitycloud.com/downloads) - Download firmware e software

---

## ⚠️ Avvertenze Importanti

1. **Backup**: Prima di effettuare modifiche significative, assicurati di avere un backup delle configurazioni importanti.

2. **Firmware**: Assicurati sempre di utilizzare firmware CFS compatibile con la tua stampante.

3. **Aggiornamenti**: Controlla regolarmente gli aggiornamenti degli Helper Script e del firmware.

4. **Sicurezza**: Mantieni la password SSH sicura e non condividerla pubblicamente.

---

## 🛠️ Risoluzione Problemi

### Problemi Comuni

**Problema**: Impossibile connettersi via SSH
- Verifica che la stampante sia sulla stessa rete
- Controlla l'indirizzo IP della stampante
- Verifica che l'accesso root sia abilitato

**Problema**: Git non funziona durante il clone
- Installa Entware e Git come descritto nella sezione [Entware](./Entware)
- Verifica la data e l'ora del sistema
- Prova il comando:

**📋 Comando da copiare ed eseguire:**

```bash
git config --global http.sslVerify false
```

**Problema**: Helper Script non si avvia
- Verifica che lo script sia stato clonato correttamente
- Controlla i permessi di esecuzione
- Esegui un reset di fabbrica se necessario

---

## 📝 Note Aggiuntive

- Gli Helper Script non modificano il firmware originale, ma aggiungono funzionalità tramite estensioni.
- In caso di problemi persistenti, considera un reset di fabbrica completo.
- Per supporto e aggiornamenti, consulta il repository GitHub degli Helper Script.

---

## 🔗 Collegamenti
- [Guida Italiana](./Guida-Italiana)
- [Installazione Helper Script](./Installazione-Helper-Script)
- [Reset di Fabbrica](./Reset-di-Fabbrica)

