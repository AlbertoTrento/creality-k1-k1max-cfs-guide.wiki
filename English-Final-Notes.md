# 🇬🇧 Final Notes

## 📘 Overview
This page contains final information, tips, and useful links to complete the setup and usage of Helper Scripts on CFS firmware.

---

## ✅ Post-Installation Checklist

After completing the Helper Script installation, verify:

- [ ] SSH access is working
- [ ] Entware installed correctly (if needed)
- [ ] Helper Script installed and working
- [ ] Stable network connection
- [ ] System date and time are correct

---

## 🔗 Useful Links

### Documentation
- [English Guide](./English-Guide)
- [Introduction](./English-Introduction)
- [Helper Script Installation](./English-Helper-Script-Installation)

### Repositories
- [Creality Helper Script](https://github.com/Guilouz/Creality-Helper-Script) - Official Helper Script repository

### Creality Resources
- [Creality Cloud Downloads](https://www.crealitycloud.com/downloads) - Firmware and software downloads

---

## ⚠️ Important Warnings

1. **Backup**: Before making significant changes, ensure you have a backup of important configurations.

2. **Firmware**: Always ensure you are using CFS firmware compatible with your printer.

3. **Updates**: Regularly check for updates to Helper Scripts and firmware.

4. **Security**: Keep your SSH password secure and do not share it publicly.

---

## 🛠️ Troubleshooting

### Common Issues

**Issue**: Cannot connect via SSH
- Verify the printer is on the same network
- Check the printer's IP address
- Verify that root access is enabled

**Issue**: Git doesn't work during clone
- Install Entware and Git as described in the [Entware](./English-Entware) section
- Verify system date and time
- Try the command:

**📋 Command to copy and execute:**

```bash
git config --global http.sslVerify false
```

**Issue**: Helper Script doesn't start
- Verify the script was cloned correctly
- Check execution permissions
- Perform a factory reset if necessary

---

## 📝 Additional Notes

- Helper Scripts do not modify the original firmware; they add functionality through extensions.
- If persistent issues occur, consider a complete factory reset.
- For support and updates, consult the Helper Script GitHub repository.

---

## 🔗 Links
- [English Guide](./English-Guide)
- [Helper Script Installation](./English-Helper-Script-Installation)
- [Factory Reset](./English-Factory-Reset)

