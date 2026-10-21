# Installing WSL and Ubuntu

Windows users in the course can use **Windows Subsystem for Linux (WSL)** to run Ubuntu without installing Linux as a separate operating system.

WSL allows Linux tools and commands to run directly alongside normal Windows applications.

---

## 1. Requirements

The simplified WSL installation method requires:

- Windows 11, or
- Windows 10 version 2004 or later

Microsoft recommends using the modern `wsl --install` method where supported.

---

## 2. Open PowerShell as Administrator

On Windows:

1. Open the **Start Menu**
2. Search for **PowerShell**
3. Right-click **Windows PowerShell**
4. Select **Run as administrator**

The WSL installation command should be run from PowerShell or Windows Command Prompt, not from inside Ubuntu.

---

## 3. Install WSL

Run:

```powershell
wsl --install
```

This command normally:

- Enables Windows Subsystem for Linux
- Enables the required virtualization components
- Installs the Linux kernel
- Sets WSL 2 as the default
- Installs Ubuntu by default

A restart may be required after installation.

---

## 4. Install Ubuntu Specifically

If WSL is already installed, available Linux distributions can be checked using:

```powershell
wsl --list --online
```

Ubuntu can then be installed with:

```powershell
wsl --install -d Ubuntu
```

Microsoft also allows a specific distribution to be selected using the `-d` or `--distribution` option.

---

## 5. Restart the Computer

If Windows requests a restart after the installation, restart the computer before continuing.

After restarting, Ubuntu can be launched from:

```text
Start Menu → Ubuntu
```

---

## 6. First Ubuntu Setup

The first time Ubuntu starts, it may take a short time to prepare the Linux filesystem.

You will then be asked to create:

- A Linux username
- A Linux password

Example:

```text
Enter new UNIX username: inkoom
New password:
Retype new password:
```

The password is used whenever administrator privileges are required inside Ubuntu with commands such as:

```bash
sudo apt update
```

When entering a Linux password in the terminal, no characters are normally displayed on the screen. This is expected.

---

## 7. Verify WSL

From Windows PowerShell, the installed distributions can be checked with:

```powershell
wsl --list --verbose
```

A typical result may look like:

```text
NAME      STATE           VERSION
Ubuntu    Running         2
```

The recommended environment for the course is **WSL 2**.

---

## 8. Verify Ubuntu

Inside the Ubuntu terminal, run:

```bash
uname -a
```

and:

```bash
lsb_release -a
```

These commands confirm that the user is working inside the Linux environment.

---

## 9. Updating Ubuntu

Before installing the development tools, update Ubuntu's package information:

```bash
sudo apt update
```

Optionally, installed packages can also be updated using:

```bash
sudo apt upgrade
```

This helps ensure that the system packages are up to date before ESP32 development tools are installed.

---

## 10. Accessing Windows Drives from Ubuntu

Windows drives are automatically accessible from WSL.

For example:

```text
Windows C: drive
```

is available as:

```text
/mnt/c
```

and:

```text
Windows D: drive
```

is available as:

```text
/mnt/d
```

To check available drives:

```bash
ls /mnt
```

A typical result may be:

```text
c  d  wsl  wslg
```

To check disk space:

```bash
df -h /mnt/c /mnt/d
```

This is useful when deciding where to store large development tools and repositories.

---

## 11. Important Note

Once WSL and Ubuntu are installed, most of the remaining course setup is performed from the **Ubuntu terminal**, not PowerShell.

PowerShell is mainly required for installing and managing WSL itself.

The development workflow then becomes:

```text
Windows
   │
   ▼
WSL
   │
   ▼
Ubuntu Terminal
   │
   ├── Git
   ├── ESP-IDF
   ├── MicroPython
   ├── Build Tools
   └── ESP32-S3 Development
```

Windows remains the main operating system while Ubuntu provides the Linux environment required for the course.