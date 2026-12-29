
# 🐳 Part 2 — Installing Docker on Windows
<img width="1400" height="600" alt="Docker-for-Hackers-Part 2 — Installing Docker on Windows-cybersecplayground" src="https://github.com/user-attachments/assets/f237c093-8465-4d90-855a-5422f5776d90" />

**Hook:** Docker on Windows used to be a nightmare — not anymore. Here's the exact path that works without tearing your hair out.

**By the end of this post, you'll be able to:** install Docker Desktop on Windows, enable WSL 2 (the Linux layer Docker needs), and verify everything works with a test container.

---

## 🧠 First, the thing nobody tells you

Docker containers are **Linux technology**. Windows can't run them natively. So Docker Desktop on Windows quietly spins up a tiny Linux VM (via **WSL 2** — Windows Subsystem for Linux) and runs your containers inside it.

That means: **you need WSL 2 before Docker Desktop.** Skip this and Docker will fail or nag you endlessly.


## 🐧 Understanding Windows Subsystem for Linux (WSL)

**[Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/about) (WSL)** is **a Microsoft feature that lets you run a Linux environment directly on Windows**—without dual-booting or managing a separate, heavy virtual machine.

You can read more in the [Microsoft Learn WSL Overview](https://learn.microsoft.com/en-us/windows/wsl/about) and the [**Windows Subsystem for Linux Wikipedia Article**](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux).

### 🔧 What You Can Do With WSL

- **Run Linux distros side by side:** Install distributions like Ubuntu, Debian, or Kali Linux (via the CLI or Microsoft Store) and use their package managers.
- **Use CLI tools & dev stacks:** Run Bash, `grep`, `sed`, `awk`, Git workflows, and languages like Python, Node.js, Go, Rust, or C/C++.
- **Run services & containers:** Host local databases (PostgreSQL, MySQL, MongoDB) and back Docker Desktop's Linux containers on WSL 2.
- **Mix Windows and Linux:** Access Windows drives (typically under `/mnt/c`), open Linux files in Windows tools like VS Code, and run Linux GUI apps on your Windows desktop.
- **GPU acceleration:** Pass GPU compute to Linux workloads (such as machine learning/CUDA pipelines) on supported setups.

### ⚖️ WSL 1 vs. WSL 2 — Quick Difference

- **WSL 1:** Translates Linux system calls into Windows calls with no VM overhead, which can help with cross-filesystem access.
- **WSL 2:** Runs a lightweight managed VM with a real Linux kernel and `systemd` support—giving much better compatibility for Docker and Linux apps, though crossing between Windows and Linux filesystems can be slower.


## ✅ What You Need

- Windows 10 (version 2004+) or Windows 11 — 64-bit
- Virtualization enabled in BIOS/UEFI (Intel VT-x or AMD-V)
- Admin rights on your machine

## 🔧 Step 1 — Enable WSL 2

Open **PowerShell as Administrator** and run:

```powershell
wsl --install
```

> Installs WSL 2 and the default Ubuntu distro in one shot. Reboot when it asks.

After reboot, Ubuntu launches and asks for a username/password — set them.

Then verify:

```powershell
wsl --status
```

> Should say "Default Version: 2". If it says 1, run:

```powershell
wsl --set-default-version 2
```

## 🔧 Step 2 — Install Docker Desktop

Download from the official page:

[**Docker Desktop for Windows**](https://www.docker.com/products/docker-desktop/)

Run the installer. On the setup screen, **keep "Use WSL 2 instead of Hyper-V" checked** — that's the whole point.

Reboot if prompted, then launch Docker Desktop. Wait for the whale icon in the system tray to stop animating.

## 🔧 Step 3 — Verify It Works

Open PowerShell (normal, not admin) and run:

```powershell
docker --version
```

> Should print something like `Docker version 27.x.x`. If it says "command not found", Docker Desktop isn't running — start it and wait a minute.

Now the real test:

```powershell
docker run hello-world
```

> Pulls a tiny test image and prints a success message. If you see "Hello from Docker!" — you're done. 🎉

## ⚠️ Watch Out

The #1 Windows Docker failure is **virtualization disabled in BIOS**.

If `docker run hello-world` hangs or errors with "WSL 2 installation is incomplete", reboot into BIOS and enable **Intel VT-x** or **AMD-V** (sometimes called SVM).

Also: don't run Docker Desktop and a third-party VM (VirtualBox/VMware) at the same time on older Windows 10 — they can fight over virtualization.

## 🧠 Try It Yourself

Run:

```powershell
docker run hello-world
```

Paste the output in the comments.

Then run:

```powershell
wsl --list --verbose
```

What version is your Ubuntu distro on?

## ⏭️ Next Up

**Part 3 — Installing Docker on Kali Linux (the native way, no Desktop bloat).**

---

*Safety note: only run containers and tools against systems you own or have explicit permission to test.*

---

Follow [Cybersecplayground](https://t.me/cybersecplayground) so you don't miss Part 3, and share this with someone still fighting Docker on Windows.

#Docker #Windows #WSL2 #Cybersecurity #Pentesting #KaliLinux #InfoSec #DockerForHackers #CybersecPlayground #LearnSecurity
