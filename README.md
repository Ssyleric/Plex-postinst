# 📘 README: Backup and restoration of the corrected Plex `postinst` script

## 📂️ Objective

This file describes:

* ✅ How to **back up** the corrected script (`postinst`) of `plexmediaserver`
* ♻️ How to **restore it automatically** if Plex is broken again after an `apt upgrade`

### ⚠️ Why is Plex broken?

The official `.deb` package of Plex contains a badly designed `postinst` script:

* It makes `-eq`, `-gt`, `=` comparisons on uninitialized variables
* It fails silently with errors such as `[: -eq: unary operator expected]` or `usermod: user '' does not exist`
* It ends with `exit 255` even after a successful installation

This README documents the correction applied to make the installation functional despite these defects.

---

## ✅ 1. Backup of the corrected `postinst` script

After having patched and validated the Plex installation, it is **essential to back up the functional version of the script**:

```bash
cp /var/lib/dpkg/info/plexmediaserver.postinst /root/plexmediaserver.postinst.patched
```

This file serves as a clean reference for all future restorations.

---

## 🛠️ 2. Automatic restoration script

A script is placed in:

```bash
/home/scripts/repatch-plex.sh
```

This script **restores automatically the corrected script** and relaunches the configuration of Plex.

### 📄 Content of the script

```bash
#!/bin/bash

PATCHED="/root/plexmediaserver.postinst.patched"
TARGET="/var/lib/dpkg/info/plexmediaserver.postinst"

echo "🔍 Vérification des fichiers..."
if [ ! -f "$PATCHED" ]; then
  echo "❌ Patch introuvable : $PATCHED"
  exit 1
fi

echo "🩹 Restauration du script postinst corrigé..."
cp "$PATCHED" "$TARGET"
chmod 755 "$TARGET"

echo "🚀 Reconfiguration du paquet plexmediaserver..."
dpkg --configure plexmediaserver

echo "✅ Script postinst restauré et Plex reconfiguré."
```

### ✅ Make the script executable

```bash
chmod +x /home/scripts/repatch-plex.sh
```

---

## ♻️ 3. In case of a future broken update

If `apt upgrade` breaks Plex again (`exit 255`, script errors, etc.):

```bash
bash /home/scripts/repatch-plex.sh
```

This immediately restores a functional `plexmediaserver` without data loss or reinstallation.

---

## 🔒 4. Recommended protection

To prevent APT from breaking Plex again automatically:

```bash
apt-mark hold plexmediaserver
```

---

## 📦 Files involved

| File | Role |
| --------------------------------------------- | ------------------------------------------------------------ |
| `/var/lib/dpkg/info/plexmediaserver.postinst` | Original script used at each installation or update |
| `/root/plexmediaserver.postinst.patched` | Corrected and functional version |
| `/home/scripts/repatch-plex.sh` | Automatic restoration script |

---
