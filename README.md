<p align="center"><img src="https://raw.githubusercontent.com/nathaneltitane/terminal/main/resources/logo/logo-github.svg" alt="terminal"><br><b>Shell scripts, templates, dotfiles and utilities</b><br>LINUX, MADE A BREEZE.</p>

---

[![Donate](https://img.shields.io/badge/Paypal-2f343f.svg?style=for-the-badge&logo=paypal&label=Donate)](https://www.paypal.com/donate?hosted_button_id=ZW3CDCANHJCWJ)<br>
Show your appreciation with a PayPal donation!

---

[![Star](https://img.shields.io/github/stars/nathaneltitane/terminal.svg?style=for-the-badge&logo=github&label=Star&color=2f343f)](https://github.com/nathaneltitane/terminal)<br>
Useful? Star the repository - it helps others find it.

---

### Welcome to [Terminal](https://terminal.me)

Shell scripts, templates, dotfiles and utilities that set up a Linux based system and keep it a breeze to use.
Every script and function is listed on [terminal.me](https://terminal.me).

---

### TL:DR

**Install ↴**

Download the setup script and run it:

```
curl -s -L get.trmnl.me/terminal > terminal && bash terminal
```

**Choose ↴**

List the two setup parts, the terminal and the session:

```
bash terminal -h
```

**Use ↴**

Open a new terminal: every function and alias is ready, in user and root shells.

```
weather
```

**Uninstall ↴**

Remove the shell files, links and passwordless sudo, keeping your files and packages:

```
bash terminal -n
```

---

### What It Does:

**Root shells, fully equipped ↴**

`sudo -i` gets every function, alias and script of the user.
Aliases also work after `sudo`.

**Functions from KRunner ↴**

Type any function in KRunner like a command.
It opens in a terminal when needed and waits before closing.

**Typos fixed on the line ↴**

Alt enter fixes swapped, missing or extra letters and caps lock before the line runs.
Enter alone runs the line as typed; ctrl _ undoes the fix.

**Drives mounted at boot ↴**

Drives labelled `internal` and `external` mount at boot, and a missing drive never blocks it.
The old mount file is kept as a backup.

**A lean Plasma taskbar ↴**

`bash utility-session -w` rebuilds the KDE Plasma taskbar with memory and graphics card readouts that never cut their labels.
Plasma uses less memory from the next login.

**Container images for Dextop ↴**

`utility-filesystem-build` builds Debian, Ubuntu and Fedora images, checked against their official keys.
Dextop downloads them from this repository.

**Books, offline ↴**

`utility-gutenberg` mirrors Project Gutenberg and picks up again after a reboot.

**A local coding agent ↴**

`ada` runs [ADA](https://github.com/nathaneltitane/ada) with web tools on and passes every option through: `ada -a` chats and `ada -c` codes in the current directory.
Panels show the model, its memory split and layers on the graphics card, card memory in use, the processor and the session, with a hint when other programs crowded the card as the model loaded.

**The fastest settings for your machine ↴**

`ada -o` measures thread counts on your own computer and offers the fastest; `ada -o context` adds context windows.
It closes what is in the way first and changes nothing unless you say yes.

---

### Note:

The Termux packages in this repository come straight from the official Termux GitHub repository, renamed only for the scripts that use them.

---

### Credits:

Terminal's scripts are written for [GNU Bash](https://www.gnu.org/software/bash/).

Terminal is related to [Frobulator](https://github.com/nathaneltitane/frobulator), the shell scripting function library behind every Terminal script, [Dextop](https://github.com/nathaneltitane/dextop), a Linux based workstation for Android that downloads its container images from Terminal, and [ADA](https://github.com/nathaneltitane/ada), the local autonomous development agent that keeps your code on your machine, which the `ada` shell function runs with web tools on.

---

### License:

Terminal is free software released under the GNU General Public License version 3 - see 'LICENSE.md'.

Linux is a registered trademark of Linus Torvalds. Android is a trademark of Google LLC. Neither sponsors, authorizes or endorses this project.

---

### Reports:

[Submit bug report or feature request](https://github.com/nathaneltitane/terminal/issues)

---

### Projects:

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/dextop?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=DEXTOP)](https://github.com/nathaneltitane/dextop)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/frobulator?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=FROBULATOR)](https://github.com/nathaneltitane/frobulator)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/l2cu?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=L²CU)](https://github.com/nathaneltitane/l2cu)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/terminal?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=TERMINAL)](https://github.com/nathaneltitane/terminal)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/mechablocks?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=MECHA%20//%20BLOCKS)](https://github.com/nathaneltitane/mechablocks)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/studworx?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=STUDWORX)](https://github.com/nathaneltitane/studworx)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/nathaneltitane?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=NATHANEL%20%2b%20TITANE)](https://github.com/nathaneltitane/nathaneltitane)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/pewpewprints?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=PEW%21%20PEW%21%20PRINTS)](https://github.com/nathaneltitane/pewpewprints)

[![GitHub Repo stars](https://img.shields.io/github/stars/nathaneltitane/ada?style=for-the-badge&logo=gnubash&logoColor=ffffff&label=ADA)](https://github.com/nathaneltitane/ada)

---

[![Donate](https://img.shields.io/badge/Paypal-2f343f.svg?style=for-the-badge&logo=paypal&label=Donate)](https://www.paypal.com/donate?hosted_button_id=ZW3CDCANHJCWJ)<br>
Show your appreciation with a PayPal donation!

---

[![Star](https://img.shields.io/github/stars/nathaneltitane/terminal.svg?style=for-the-badge&logo=github&label=Star&color=2f343f)](https://github.com/nathaneltitane/terminal)<br>
Useful? Star the repository - it helps others find it.
