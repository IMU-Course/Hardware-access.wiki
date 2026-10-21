# MicroPython Setup and Compilation

After configuring ESP-IDF, the next step is to prepare and compile MicroPython for the **WEMOS S3 MINI PRO**.

The MicroPython source used in this course comes from the WEMOS fork:

```text
https://github.com/wemos/micropython
```

The source code is stored under:

```text
/opt/ucc/micros/esp32/micropython
```

---

## 1. Activate ESP-IDF First

Before compiling MicroPython, activate the ESP-IDF environment:

```bash
cd /opt/ucc/micros/esp32/esp-idf
source ./export.sh
```

Verify:

```bash
idf.py --version
```

Expected:

```text
ESP-IDF v5.5.5
```

---

## 2. Move Into the MicroPython Directory

Run:

```bash
cd /opt/ucc/micros/esp32/micropython
```

Check the contents:

```bash
ls
```

The repository contains directories such as:

```text
boards
drivers
extmod
lib
mpy-cross
ports
py
shared
tools
```

---

## 3. Build `mpy-cross`

MicroPython uses a tool called **mpy-cross**.

`mpy-cross` converts Python source files into MicroPython bytecode files that can be used by MicroPython.

Build it using:

```bash
make -C mpy-cross
```

After compilation, verify that it exists:

```bash
ls -lh mpy-cross/build/mpy-cross
```

A successful build should show the executable file.

Example:

```text
-rwxrwxrwx ... mpy-cross/build/mpy-cross
```

Check the version:

```bash
mpy-cross/build/mpy-cross --version
```

---

## 4. Identify the Correct S3 MINI PRO Board

The WEMOS MicroPython repository contains board definitions for the S3 MINI PRO.

Check them using:

```bash
ls ports/esp32/boards | grep LOLIN_S3_MINI_PRO
```

The repository may contain:

```text
LOLIN_S3_MINI_PRO_GC9A01
LOLIN_S3_MINI_PRO_ST7789
```

For the board used in this course, the ST7789 version is:

```text
LOLIN_S3_MINI_PRO_ST7789
```

---

## 5. ST7789 Driver Dependency

The ST7789 version of the board requires the ST7789 MicroPython driver.

The driver repository is:

```text
https://github.com/russhughes/st7789_mpy
```

It should be located at:

```text
/opt/ucc/micros/esp32/st7789_mpy
```

Verify the driver file required by the board:

```bash
ls -lh /opt/ucc/micros/esp32/st7789_mpy/st7789/micropython.cmake
```

If this file is missing, the firmware build will fail.

---

## 6. Prepare the ESP32 Submodules

Move into the ESP32 port:

```bash
cd /opt/ucc/micros/esp32/micropython/ports/esp32
```

Run:

```bash
make BOARD=LOLIN_S3_MINI_PRO_ST7789 submodules
```

This prepares the dependencies required for the board build.

During this process, CMake detects:

- ESP32-S3 target
- ESP-IDF v5.5.5
- Xtensa compiler
- Python environment
- Board-specific configuration
- ST7789 user module

---

## 7. Compile the Firmware

After the submodules are prepared successfully, compile the MicroPython firmware:

```bash
make BOARD=LOLIN_S3_MINI_PRO_ST7789
```

This compiles:

- MicroPython core
- ESP32-S3 support
- Board configuration
- Drivers
- ST7789 display module
- Supporting libraries

The build output is stored under:

```text
build-LOLIN_S3_MINI_PRO_ST7789
```

---

## 8. Verify the Build Directory

Check for the build folder:

```bash
find . -maxdepth 1 -type d -name "build*"
```

A successful build should show:

```text
./build-LOLIN_S3_MINI_PRO_ST7789
```

---

## 9. Verify the Firmware

Check for the final firmware file:

```bash
ls -lh build-LOLIN_S3_MINI_PRO_ST7789/firmware.bin
```

You can also list all generated binary files:

```bash
find build-LOLIN_S3_MINI_PRO_ST7789 -type f -name "*.bin" -ls
```

The output may include files such as:

```text
bootloader.bin
partition-table.bin
micropython.bin
firmware.bin
```

The main combined firmware file is:

```text
firmware.bin
```

If this file exists, the MicroPython firmware has been successfully compiled.

---

## 10. Understanding the Build Process

The compilation process can be represented as:

```text
MicroPython Source
        │
        ▼
     mpy-cross
        │
        ▼
ESP32-S3 Board Configuration
        │
        ├── ESP-IDF
        ├── ST7789 Driver
        └── MicroPython Libraries
                │
                ▼
         Xtensa Compiler
                │
                ▼
          firmware.bin
```

---

## 11. Common Build Problem

One issue encountered during setup was:

```text
USER_C_MODULES doesn't exist:
.../st7789_mpy/st7789/micropython.cmake
```

This happened because the ST7789 driver repository had not yet been cloned.

The solution was:

```bash
cd /opt/ucc/micros/esp32
git clone https://github.com/russhughes/st7789_mpy.git
```

After cloning the driver, the required file became available:

```text
st7789_mpy/st7789/micropython.cmake
```

The incomplete build directory was then removed before retrying:

```bash
cd /opt/ucc/micros/esp32/micropython/ports/esp32

rm -rf build-LOLIN_S3_MINI_PRO_ST7789
```

The submodule preparation command was then run again:

```bash
make BOARD=LOLIN_S3_MINI_PRO_ST7789 submodules
```

---

## 12. Important Distinction

There are two different compilation stages involved:

### `mpy-cross`

```text
mpy-cross/build/mpy-cross
```

This means the MicroPython cross-compiler has been built.

### ESP32-S3 Firmware

```text
build-LOLIN_S3_MINI_PRO_ST7789/firmware.bin
```

This confirms that the actual MicroPython firmware for the board has been compiled.

The presence of `mpy-cross` alone does not mean the ESP32-S3 firmware has been built.

---

## Final Verification

At the end of this stage, the following should be true:

```text
ESP-IDF v5.5.5 active                   ✓
mpy-cross compiled                      ✓
LOLIN_S3_MINI_PRO_ST7789 identified     ✓
ST7789 driver available                 ✓
Board submodules prepared               ✓
MicroPython firmware compiled           ✓
firmware.bin generated                  ✓
```

The environment is then ready for flashing and running MicroPython on the S3 MINI PRO.