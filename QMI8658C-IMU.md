# QMI8658C 6-Axis IMU

The WEMOS S3 MINI PRO includes an onboard **QMI8658C** 6-axis Inertial Measurement Unit (IMU). It integrates a 3-axis MEMS accelerometer, a 3-axis MEMS gyroscope, and an internal die temperature sensor, enabling the ESP32-S3 to measure linear acceleration, angular rotation, and real-time 3D orientation.

---

## 1. Hardware & I²C Bus Specifications

The QMI8658C communicates with the ESP32-S3 over the internal **I²C(0)** bus—no external wiring is required.

| Parameter | Specification |
| :--- | :--- |
| **Sensor Chip** | QMI8658C (6-DOF MEMS IMU) |
| **Chip ID (`WHO_AM_I`)** | `0x05` |
| **I²C Bus & Address** | `I2C(0)` at `0x6B` |
| **I²C Clock (`SCL`)** | `GPIO11` |
| **I²C Data (`SDA`)** | `GPIO12` |
| **Driver Package** | `Drivers/qmi8658/` (`qmi8658c.py`, `qmi8658c_const.py`) |

---

## 2. Driver Architecture (`Drivers/qmi8658/`)

The MicroPython driver is split into two modules to keep memory overhead low and separate hardware register maps from high-level sensor logic:

* **`qmi8658c_const.py`:** Defines all register addresses (`WHO_AM_I`, `CTRL1`–`CTRL9`, `AX_L`–`GZ_H`, `FIFO_WTM_TH`, `FIFO_CTRL`, etc.), bit masks, and `const()` command values (`CMD_NOP`, self-test triggers) so constants are evaluated at compile time without consuming heap RAM.
* **`qmi8658c.py` (`QMI8658` class):**
  * **Bit-Field Helpers & Safe Scale Switching:** Provides `readBitField()` and automatic `CTRL7` pause/resume when switching accelerometer (`±2g` to `±16g`) or gyroscope (`±16 dps` to `±2048 dps`) ranges at runtime, updating cached sensitivity multipliers (`_accel_sens`, `_gyro_sens`).
  * **`CTRL9` Command Handshake:** Implements the QMI8658C host-command protocol (`CMD_NOP` synchronization) for deterministic register configuration and self-test execution.
  * **Chip & Firmware Identity (`get_usid()`):** Queries the sensor and returns a `(firmware_id, serial_no)` tuple alongside `getDeviceID` and `getRevision`.
  * **Zero-Allocation Atomic Reads (`read_all()`):** Reads all 14 data bytes (`0x33..0x40` covering die temperature, accelerometer, and gyroscope) in a single I²C transaction using pre-allocated buffers.
  * **1536-Byte Hardware FIFO:** Supports `bypass` and `stream` modes with configurable watermark thresholds and burst frame unpacking (`read_fifo()`).
  * **Built-In Complementary Filter (`get_orientation()`):** Combines accelerometer gravity vectors with bias-calibrated gyroscope rates (`calibrate_gyro()`) and a configurable yaw deadband to output smooth `(roll, pitch, yaw)` angles.

---

## 3. Verification & Example Scripts (`IMU/`)

The `IMU/` directory provides five progressive scripts to test each subsystem of the QMI8658C:

| Script | Focus & Concepts Covered |
| :--- | :--- |
| **`01_imu_identity_and_registers.py`** | Verifies `I2C(0)` detection (`0x6B`), `WHO_AM_I` (`0x05`), `get_usid()` tuple (`firmware_id`, `serial_no`), and runtime bit-field read-modify-write checks. |
| **`02_imu_selftest.py`** | Runs the non-destructive electrostatic proof-mass deflection self-test for both accelerometer and gyroscope, confirming automatic `CTRL` register restoration. |
| **`03_imu_burst_read.py`** | Streams synchronized hardware timestamps, die temperature (°C), 3-axis acceleration ($g$), and angular velocity ($\text{dps}$) via atomic 14-byte `read_all()` bursts. |
| **`04_imu_fifo_stream.py`** | Configures the on-chip 1536-byte FIFO in `stream` mode (`size=32`, `watermark=16`) and drains buffered 6-DOF frames in a single burst. |
| **`05_imu_orientation_fusion.py`** | Measures stationary gyroscope drift bias (`calibrate_gyro(samples=100)`) and streams live 3D `Roll`, `Pitch`, and `Yaw` angles alongside die temperature. |

*(Upload both `qmi8658c_const.py` and `qmi8658c.py` to the root `/` or `/lib` directory of your S3 MINI PRO before running the scripts in `IMU/`.)*

---

## 4. Data Flow Overview

```text
QMI8658C MEMS Sensor (Addr: 0x6B)
              │
              ▼
   I2C(0) (SCL=GPIO11, SDA=GPIO12)
              │
              ▼
qmi8658c.py + qmi8658c_const.py
              │
              ├── Atomic 14-Byte Burst / Hardware FIFO
              └── Complementary Filter + Gyro Bias Calibration
                            │
                            ▼
             Roll / Pitch / Yaw & Die Temp