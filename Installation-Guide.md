## **1. MakaraSOC Preparation**

---
Version: 1.0

Release Date: 17/02/2025

---

### Minimum Requirements:

**Operating System**: Linux Ubuntu 22.04+

**Processor**: 4Core

**RAM**: 16GB

**Storage**: 100GB of free disk space

**Internet**: Required for Operating System updates

---

### Recommended Requirements:

**Operating System**: Linux Ubuntu 24.04+

**Processor**: 8Core or higher

**RAM**: 32GB or more

**Storage**: 1TB of free disk space

**Internet**: Required for Operating System updates

The script only tested with **Ubuntu 22.04** and **24.04**.

---

## **2. Operating System Update Steps**


* Before installing anything, ensure your system is up to date:. Follow these steps:

* Open a terminal `(Ctrl + Alt + T)` and run:

```bash
sudo apt update && sudo apt -y upgrade
```

* Once everything is updated, restart your system:

```bash
sudo reboot
```

* After system restart, clone the repository to your server.

```bash
git clone https://github.com/socarium/makarasoc.git
```

* Check your clone files, if possible compare it with the repository to make sure all the files copied.

```bash
cd makarasoc
```

* Give execute permission to all bash scripts in the folder.

```bash
chmod +x *.sh
```

* Execute the main script.

```bash
./main.sh
```

* At this stage you need to choose, either you already know what you are doing or new to this system.

![](https://github.com/socarium/images/blob/main/images/menu1.png)

- [I'm New to This](I'm-New-to-This)
- [I Know What I'm Doing](I-Know-What-I'm-Doing)

