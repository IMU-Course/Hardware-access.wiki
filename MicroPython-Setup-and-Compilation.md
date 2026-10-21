# MicroPython Setup and Compilation

After configuring ESP-IDF, the next step is to prepare and compile MicroPython for the **WEMOS S3 MINI PRO**.

The MicroPython source used in this course comes from the WEMOS fork:

`https://github.com/wemos/micropython`

## 1. Activate ESP-IDF First

```bash
cd /opt/ucc/micros/esp32/esp-idf
source ./export.sh
```

Verify:

```bash
idf.py --version
```

## 2. Move Into the MicroPython Directory

```bash
cd /opt/ucc/micros/esp32/micropython
ls
```

## 3. Build `mpy-cross`

```bash
make -C mpy-cross
```

Verify:

```bash
ls -lh mpy-cross/build/mpy-cross
mpy-cross/build/mpy-cross --version
```

## 4. Identify the Correct S3 MINI PRO Board

```bash
ls ports/esp32/boards | grep LOLIN_S3_MINI_PRO
```

Possible board definitions:

```text
LOLIN_S3_MINI_PRO_GC9A01
LOLIN_S3_MINI_PRO_ST7789
```

For the board used in this course:

```text
LOLIN_S3_MINI_PRO_ST7789
```

## 5. ST7789 Driver Dependency

The ST7789 board requires:

```text
/opt/ucc/micros/esp32/st7789_mpy
```

Verify:

```bash
ls -lh /opt/ucc/micros/esp32/st7789_mpy/st7789/micropython.cmake
```

## 6. Prepare the ESP32 Submodules

```bash
cd /opt/ucc/micros/esp32/micropython/ports/esp32
make BOARD=LOLIN_S3_MINI_PRO_ST7789 submodules
```

## 7. Compile the Firmware

```bash
make BOARD=LOLIN_S3_MINI_PRO_ST7789
```

## 8. Verify the Build Directory

```bash
find . -maxdepth 1 -type d -name "build*"
```

Expected:

```text
./build-LOLIN_S3_MINI_PRO_ST7789
```

## 9. Verify the Firmware

```bash
ls -lh build-LOLIN_S3_MINI_PRO_ST7789/firmware.bin
```

Also:

```bash
find build-LOLIN_S3_MINI_PRO_ST7789 -type f -name "*.bin" -ls
```

## 10. Understanding the Build Process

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

## 11. Common Build Problem

One issue encountered was:

```text
USER_C_MODULES doesn't exist:
.../st7789_mpy/st7789/micropython.cmake
```

Solution:

```bash
cd /opt/ucc/micros/esp32
git clone https://github.com/russhughes/st7789_mpy.git
```

Remove the incomplete build directory:

```bash
cd /opt/ucc/micros/esp32/micropython/ports/esp32
rm -rf build-LOLIN_S3_MINI_PRO_ST7789
```

Then retry:

```bash
make BOARD=LOLIN_S3_MINI_PRO_ST7789 submodules
```

## 12. Important Distinction

`mpy-cross` built:

```text
mpy-cross/build/mpy-cross
```

Actual ESP32-S3 firmware built:

```text
build-LOLIN_S3_MINI_PRO_ST7789/firmware.bin
```

The presence of `mpy-cross` alone does not mean the board firmware has been compiled.
