# Installing and Configuring ESP-IDF v5.5.5

After downloading the required repositories, the next step is to install and configure **ESP-IDF v5.5.5**.

ESP-IDF is Espressif's official development framework for ESP32 devices.

## 1. Move Into the ESP-IDF Directory

```bash
cd /opt/ucc/micros/esp32/esp-idf-v5.5.5
```

## 2. Optional: Store ESP-IDF Tools on Another Drive

ESP-IDF normally stores downloaded tools in:

```text
~/.espressif
```

If the main drive has limited free space:

```bash
mkdir -p /mnt/d/UCC/espressif-tools
export IDF_TOOLS_PATH=/mnt/d/UCC/espressif-tools
```

Verify:

```bash
echo $IDF_TOOLS_PATH
```

To make this setting persistent:

```bash
echo 'export IDF_TOOLS_PATH=/mnt/d/UCC/espressif-tools' >> ~/.bashrc
source ~/.bashrc
```

## 3. Run the ESP-IDF Installation Script

From the ESP-IDF directory, run:

```bash
./install.sh
```

The installation script downloads and prepares tools such as:

```text
xtensa-esp-elf
xtensa-esp-elf-gdb
riscv32-esp-elf
riscv32-esp-elf-gdb
openocd-esp32
esp32ulp-elf
```

## 4. ESP-IDF Python Environment

ESP-IDF creates its own Python virtual environment.

Example:

```text
/mnt/d/UCC/espressif-tools/python_env/idf5.5_py3.10_env
```

## 5. Activate ESP-IDF

```bash
cd /opt/ucc/micros/esp32/esp-idf
source ./export.sh
```

Equivalent:

```bash
. ./export.sh
```

The script must be **sourced** because it modifies environment variables in the current terminal.

## 6. Verify the ESP-IDF Version

```bash
idf.py --version
```

Expected:

```text
ESP-IDF v5.5.5
```

## 7. Check the ESP-IDF Path

```bash
echo $IDF_PATH
```

## 8. Check the ESP-IDF Tools Location

```bash
echo $IDF_TOOLS_PATH
```

## 9. Verify the Xtensa Compiler

```bash
which xtensa-esp-elf-gcc
xtensa-esp-elf-gcc --version
```

## 10. Verify the Debugger

```bash
echo $PATH | tr ':' '\n' | grep gdb
```

## 11. Verify the Python Environment

```bash
which python
python --version
echo $IDF_PYTHON_ENV_PATH
```

## 12. Confirm the Installed Tools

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

## 13. Important Note About `export.sh`

The ESP-IDF environment is normally activated per terminal session.

Whenever a new Ubuntu terminal is opened:

```bash
cd /opt/ucc/micros/esp32/esp-idf
source ./export.sh
```

## 14. What Has Been Achieved

```text
ESP-IDF v5.5.5 installed           ✓
Python environment created         ✓
Xtensa compiler installed          ✓
Debugger installed                 ✓
ESP-IDF environment activated      ✓
idf.py working                     ✓
```