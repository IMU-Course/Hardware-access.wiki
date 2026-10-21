# Installing and Configuring ESP-IDF v5.5.5

After downloading the required repositories, the next step is to install and configure **ESP-IDF v5.5.5**.

ESP-IDF is Espressif's official development framework for ESP32 devices. In this course, it provides the compiler, debugger, Python environment and other tools needed to support MicroPython development for the ESP32-S3.

---

## 1. Move Into the ESP-IDF Directory

Run:

```bash
cd /opt/ucc/micros/esp32/esp-idf-v5.5.5
```

Check the current directory:

```bash
pwd
```

Expected output:

```text
/opt/ucc/micros/esp32/esp-idf-v5.5.5
```

---

## 2. Optional: Store ESP-IDF Tools on Another Drive

ESP-IDF normally stores downloaded tools in:

```text
~/.espressif
```

These tools can take up significant disk space.

If the main drive has limited free space, another drive can be used by setting:

```bash
export IDF_TOOLS_PATH=/mnt/d/UCC/espressif-tools
```

Create the directory first:

```bash
mkdir -p /mnt/d/UCC/espressif-tools
```

Verify:

```bash
echo $IDF_TOOLS_PATH
```

Expected:

```text
/mnt/d/UCC/espressif-tools
```

To make this setting persistent:

```bash
echo 'export IDF_TOOLS_PATH=/mnt/d/UCC/espressif-tools' >> ~/.bashrc
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

---

## 3. Run the ESP-IDF Installation Script

From the ESP-IDF directory, run:

```bash
./install.sh
```

The installation script downloads and prepares the required ESP32 development tools.

These include tools such as:

```text
xtensa-esp-elf
xtensa-esp-elf-gdb
riscv32-esp-elf
riscv32-esp-elf-gdb
openocd-esp32
esp32ulp-elf
```

The tools required for the ESP32-S3 include the Xtensa compiler and debugger.

---

## 4. ESP-IDF Python Environment

During installation, ESP-IDF also creates its own Python virtual environment.

In this setup, the environment was created under:

```text
/mnt/d/UCC/espressif-tools/python_env/
```

An example environment is:

```text
idf5.5_py3.10_env
```

This keeps ESP-IDF's Python packages separate from the normal Ubuntu Python installation.

---

## 5. Activate ESP-IDF

Before using ESP-IDF, its environment must be activated.

Move into:

```bash
cd /opt/ucc/micros/esp32/esp-idf
```

Then run:

```bash
source ./export.sh
```

The shorter equivalent is:

```bash
. ./export.sh
```

The script must be **sourced** rather than simply executed because it modifies environment variables in the current terminal session.

A successful activation produces output similar to:

```text
Activating ESP-IDF 5.5
Checking python dependencies ... OK
Establishing a new ESP-IDF environment ... OK

Done! You can now compile ESP-IDF projects.
```

---

## 6. Verify the ESP-IDF Version

Run:

```bash
idf.py --version
```

Expected output:

```text
ESP-IDF v5.5.5
```

This confirms that the correct ESP-IDF version is active.

---

## 7. Check the ESP-IDF Path

Run:

```bash
echo $IDF_PATH
```

A typical result is:

```text
/mnt/d/UCC/micros/esp32/esp-idf-v5.5.5
```

Although the course may use:

```text
/opt/ucc/micros/esp32/esp-idf
```

the symbolic link resolves to the actual ESP-IDF installation directory.

---

## 8. Check the ESP-IDF Tools Location

Run:

```bash
echo $IDF_TOOLS_PATH
```

For the alternative-drive setup, the output is:

```text
/mnt/d/UCC/espressif-tools
```

This confirms that the compiler and supporting tools are being stored on the selected drive.

---

## 9. Verify the Xtensa Compiler

Run:

```bash
which xtensa-esp-elf-gcc
```

A successful result points to the installed ESP-IDF toolchain.

Example:

```text
/mnt/d/UCC/espressif-tools/tools/xtensa-esp-elf/.../bin/xtensa-esp-elf-gcc
```

Check the compiler version:

```bash
xtensa-esp-elf-gcc --version
```

In the course setup, the compiler reported:

```text
xtensa-esp-elf-gcc 14.2.0
```

This compiler is used to generate machine code for ESP32 devices.

---

## 10. Verify the Debugger

The Xtensa GDB tools can be checked using:

```bash
echo $PATH | tr ':' '\n' | grep gdb
```

The output should include a path similar to:

```text
/mnt/d/UCC/espressif-tools/tools/xtensa-esp-elf-gdb/.../bin
```

The debugger is used for lower-level firmware debugging.

---

## 11. Verify the Python Environment

Run:

```bash
which python
```

After activating ESP-IDF, the Python path should point to the ESP-IDF virtual environment.

Example:

```text
/mnt/d/UCC/espressif-tools/python_env/idf5.5_py3.10_env/bin/python
```

Check the Python version:

```bash
python --version
```

Example:

```text
Python 3.10.12
```

You can also check:

```bash
echo $IDF_PYTHON_ENV_PATH
```

Example:

```text
/mnt/d/UCC/espressif-tools/python_env/idf5.5_py3.10_env
```

---

## 12. Confirm the Installed Tools

The installed ESP-IDF tools can be viewed with:

```bash
ls $IDF_TOOLS_PATH/tools
```

A successful installation may show:

```text
esp-rom-elfs
esp32ulp-elf
openocd-esp32
riscv32-esp-elf
riscv32-esp-elf-gdb
xtensa-esp-elf
xtensa-esp-elf-gdb
```

---

## 13. Important Note About `export.sh`

The ESP-IDF environment is normally activated per terminal session.

If a new Ubuntu terminal is opened, run:

```bash
cd /opt/ucc/micros/esp32/esp-idf
source ./export.sh
```

before using ESP-IDF-related commands.

Without this step, commands such as:

```bash
idf.py
```

or the ESP32 compiler may not be available in the current shell.

---

## 14. What Has Been Achieved

At this stage:

```text
ESP-IDF v5.5.5 installed           ✓
Python environment created         ✓
Xtensa compiler installed          ✓
Debugger installed                 ✓
ESP-IDF environment activated      ✓
idf.py working                     ✓
```

The computer is now prepared to use ESP-IDF and support the MicroPython build environment for the S3 MINI PRO.