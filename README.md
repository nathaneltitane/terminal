<p align="center"><img src="https://raw.githubusercontent.com/nathaneltitane/terminal/main/resources/logo/logo-github.svg" alt="terminal"><br><b>Shell scripts, templates, dotfiles and utilities</b><br>LINUX, MADE A BREEZE.</p>

---

[![Donate](https://img.shields.io/badge/Paypal-2f343f.svg?style=for-the-badge&logo=paypal&label=Donate)](https://www.paypal.com/donate?hosted_button_id=ZW3CDCANHJCWJ)<br>
Show your appreciation with a PayPal donation!

---

[![Star](https://img.shields.io/github/stars/nathaneltitane/terminal.svg?style=for-the-badge&logo=github&label=Star&color=2f343f)](https://github.com/nathaneltitane/terminal)<br>
Useful? Star the repository - it helps others find it.

---

### Welcome to [Terminal](https://terminal.me)

The Terminal repository is a collection of shell scripts, templates, dotfiles and utilities to make your Linux based system experience a breeze!

---

### Note:

All packages available in this repository for Termux are directly sourced and uploaded from the official Termux GitHub repository.

Regular updates are applied, and their names are modified exclusively for ease of reference in the scripts and projects that utilize them.

---

### Uses:

The following projects incorporate Terminal files in their usage:

[[ Dextop // Project Page ]](https://github.com/nathaneltitane/dextop)

---

### Superuser:

The shell setup links the superuser's dotfiles (`.bashrc`, `.bash_aliases`, `.bash_functions` ...) to the user's files in `~/.local/bin`. Each file loads frobulator and the function files from the folder behind its link, so a root shell gets every function, alias and script of the user:

```
sudo -i
```

Aliases also work after `sudo` (`sudo <alias>`). Functions need a root shell - `sudo` only runs programs.

Passwordless sudo is set in its own file, `/etc/sudoers.d/<user>`, rewritten on each run so it never repeats. Lines appended to `/etc/sudoers` by earlier versions are removed once the result passes the sudoers check.

---

### KRunner:

KRunner only runs executables on the `PATH`. The shell setup links every function name in `~/.local/bin` to `run`, so a function is typed in KRunner like any command:

```
weather
```

`run` takes the function from the name it was called by, or from its first argument (`run weather`). Launched without a terminal, it reopens itself in Konsole (or the default terminal), loads the user's functions, runs the function and waits for enter before closing. In a terminal it runs in place. Names that are already real commands (`ssh`, `who` ...) get no link. Uninstall removes every link to `run`.

---

### Typos:

Alt enter checks the line before it runs. A misspelled command, option or name is fixed on the line - swapped letters, a missing or extra letter, or caps lock left on:

```
gti stauts | gerp main
```

becomes `git status | grep main`, with the fixed words in yellow. Press enter to run it. To run what was typed instead, undo the fix with ctrl _ and press enter. A line with nothing to fix runs right away. Enter alone runs the line as typed. Folder names in `cd` and tab completion also ignore small typos and upper or lower case. Works in user and root shells.

---

### Mounts:

Drives labelled `internal` and `external` are mounted at boot through `/etc/fstab`, by UUID:

```
bash terminal -m
```

`internal` mounts at `/media/internal`, `external` at `/media/<user>/external`. Missing mount points are created and the previous entry for each drive is replaced. Every entry is `users` and `nofail`, so drives stay user unmountable and a missing drive never blocks the boot. Windows filesystems (exFAT, FAT, NTFS) are owned by the user. The new file must pass `findmnt --verify` first, columns are aligned to the longest entry and the old file is kept as `/etc/fstab.backup`.

---

### Images:

Dextop container images are built with `utility-filesystem-build` - Debian (10 to 13), Ubuntu (18.04 to 24.04) and Fedora (41 to 44). Debian 13 is the default:

```
./utility-filesystem-build -s
./utility-filesystem-build -i fedora 44
```

Debian and Ubuntu are bootstrapped with `debootstrap`, both stages, so every package is installed and configured - images of another architecture (the default is arm64) need `qemu-user-static` for the second stage. Archived Debian releases come from `archive.debian.org` with their retired release keys, and Ubuntu is verified against the official Ubuntu keyring, fetched over https. Fedora is taken from the official Base-Generic container image, checked against its published checksum. Fedora needs no codename. The finished `archive-<name>-<version>.tar.xz` is copied next to the script, so a build run from the repository lands in the repository, where Dextop downloads it.

---

### Gutenberg:

`utility-gutenberg -r` runs the download as a resume service: it continues after a reboot and removes itself once done. Nothing carries over to later runs. Add `-d` and a directory to use another books directory:

```
./utility-gutenberg -m -p -r
```

---

### ADA:

`ada` opens [ADA](https://github.com/nathaneltitane/ada), the local coding agent, for chatting, and `ada -c` for coding in the current folder:

```
ada
ada -c
```

Panels above the conversation show the model, its context, how its memory splits between processor and graphics card, the processor's load and temperature, system memory, the server and the session. The session line shows what ADA is doing right now, with a running time, and the panels are drawn again when the window is resized. Tab completes the options, installed models and folders. `-e` sets the model's processor threads, `-u` unloads every model and `ada -h` lists the rest.

`ada -o`, the same as `ada -o model`, measures your machine and offers the fastest thread count. It tries the physical cores, all logical threads and half the cores, two rounds in alternating order so heat falls on each, and shows the model setup, reading and writing speed, and the time to the first and the whole answer, best marked. `ada -o context` also tries context windows of 32768, 16384 and 8192 tokens at the best thread count: a smaller one fits more of the model on the graphics card, but the model keeps less in mind. Then yes opens a chat with the best settings, always saves them, and no keeps yours and loads your model again. When an ADA session, a model download, the login preload or a loaded model is in the way, it lists them and asks once to close and unload them all, forcing any that hang. A progress line under each trial shows its time and the whole run's against their estimates, with a gauge on the right, drawn every 10 seconds so it takes nothing measurable from the trials. A setting too slow to finish a trial within 10 minutes is marked over the limit in the table and left out of later rounds. A real error shows ADA's own message and offers to restart; Ctrl+C stops the trials. Either way no setting changes, and the trial folder, kept under the cache folder, goes to the Trash. Each trial runs one short request in a throwaway folder, about 10 minutes for the thread trials. On the 4-core test computer, 4 threads gave the whole answer in 88 seconds, 2 threads in 92 and 8 threads in 537: the processor also feeds the graphics card, so threads beyond the core count wait on each other, and too few leave cores idle. [ADA's README](https://github.com/nathaneltitane/ada#tested-hardware) explains that computer's settings in full.

---

### Uninstall:

To remove what the terminal setup installed, run:

```
bash terminal -n
```

After a confirmation, it removes the shell files and functions in `~/.local/bin`, the dotfile links it made (`.bashrc`, `.bash_aliases`, `.gitconfig` ...), the storage links in `/media` and passwordless sudo - its `/etc/sudoers.d` file and any lines earlier versions added to `/etc/sudoers`. A default `.bashrc` is put back in place of the removed link.

Kept: home directories, themes, the boot theme, drive mounts and every package.

---

### Credits:

Terminal's scripts are written for [GNU Bash](https://www.gnu.org/software/bash/).

Terminal is related to [Frobulator](https://github.com/nathaneltitane/frobulator), the shell scripting function library behind every Terminal script, [Dextop](https://github.com/nathaneltitane/dextop), a Linux based workstation for Android that downloads its container images from Terminal, and [ADA](https://github.com/nathaneltitane/ada), the local autonomous development agent that keeps your code on your machine, which the `ada` shell function opens for chatting and `ada --code` for coding.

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
