<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Development Environment</span></h1><p><span>The S3 MINI PRO course uses a </span><strong><span>Linux-based development environment</span></strong><span>.</span></p><p><span>This is because many of the tools used for ESP32-S3 and MicroPython development, including ESP-IDF, compilers, build tools and supporting utilities, work naturally in Linux.</span></p><p><span>However, students using Windows did </span><strong><span>not</span></strong><span> need to install Linux as a separate operating system or replace Windows.</span></p><p><span>Instead, Windows users used </span><strong><span>Windows Subsystem for Linux (WSL)</span></strong><span>.</span></p><div><hr></div><h2><span>1. Using Linux on Windows with WSL</span></h2><p><span>WSL allows a Linux distribution such as Ubuntu to run directly inside Windows.</span></p><p><span>This means a Windows user can work in a Linux terminal while still keeping and using Windows normally.</span></p><p><span>The setup is therefore:</span></p><pre><code><span>Windows
   │
   └── WSL
        │
        └── Ubuntu Linux
             │
             ├── Git
             ├── Python
             ├── MicroPython
             ├── ESP-IDF
             ├── Build Tools
             └── ESP32 Toolchain</span></code></pre><p><span>This avoided the need to:</span></p><ul><li><p><span>Remove Windows</span></p></li><li><p><span>Dual-boot Windows and Linux</span></p></li><li><p><span>Install Linux on a separate computer</span></p></li><li><p><span>Reconfigure the laptop specifically for Linux</span></p></li></ul><div><hr></div><h2><span>2. Main Development Tools</span></h2><p><span>The main tools used during the course include:</span></p>
Tool | Purpose
-- | --
WSL / Ubuntu | Provides the Linux development environment on Windows
Git | Downloads and manages source-code repositories
GitHub | Stores course code and documentation
Python | Required by ESP-IDF and related tools
MicroPython | Main programming environment used for the S3 MINI PRO
ESP-IDF | Espressif's official framework for ESP32 development
CMake | Configures software builds
Ninja | Executes the build process
Xtensa GCC | Compiles code for the ESP32-S3
GDB | Used for low-level debugging
ST7789 Driver | Provides access to the onboard display

<div><hr></div><h2><span>3. Linux Commands</span></h2><p><span>Since the development environment is Linux-based, most commands used during the course follow Linux syntax.</span></p><p><span>Examples include:</span></p><pre><code><span>cd /opt/ucc/micros/esp32</span></code></pre><pre><code><span>ls</span></code></pre><pre><code><span>mkdir</span></code></pre><pre><code><span>git clone</span></code></pre><pre><code><span>make</span></code></pre><pre><code><span>source ./export.sh</span></code></pre><p><span>Linux commands and paths are case-sensitive.</span></p><p><span>For example:</span></p><pre><code><span>ls</span></code></pre><p><span>is valid, while:</span></p><pre><code><span>LS</span></code></pre><p><span>is treated as a different command.</span></p><div><hr></div><h2><span>4. Windows and WSL Paths</span></h2><p><span>Windows and Linux use different path formats.</span></p><p><span>For example, the Windows folder:</span></p><pre><code><span>D:\UCC\micros\esp32</span></code></pre><p><span>is accessed from WSL as:</span></p><pre><code><span>/mnt/d/UCC/micros/esp32</span></code></pre><p><span>Similarly:</span></p><pre><code><span>C:\</span></code></pre><p><span>is available in WSL as:</span></p><pre><code><span>/mnt/c/</span></code></pre><p><span>This means files can be stored on a Windows drive and still be accessed from the Ubuntu terminal.</span></p><div><hr></div><h2><span>5. Course Working Directory</span></h2><p><span>The main working directory used during the course is:</span></p><pre><code><span>/opt/ucc/micros/esp32</span></code></pre><p><span>The main repositories are organized under this directory.</span></p><p><span>The structure is similar to:</span></p><pre><code><span>/opt/ucc/micros/esp32/
├── esp-idf
├── esp-idf-v5.5.5
├── micropython
├── micropython-lib
└── st7789_mpy</span></code></pre><div><hr></div><h2><span>6. Using Another Drive for Development Files</span></h2><p><span>If the Windows system drive does not have enough free space, another Windows partition can be used.</span></p><p><span>For example:</span></p><pre><code><span>D:\UCC\micros\esp32</span></code></pre><p><span>can be accessed in WSL as:</span></p><pre><code><span>/mnt/d/UCC/micros/esp32</span></code></pre><p><span>A symbolic link can then be created so that the course still uses:</span></p><pre><code><span>/opt/ucc/micros/esp32</span></code></pre><p><span>Example:</span></p><pre><code><span>sudo mkdir -p /opt/ucc/micros
sudo ln -s /mnt/d/UCC/micros/esp32 /opt/ucc/micros/esp32</span></code></pre><p><span>This allows the files to physically remain on the larger drive while keeping the expected Linux directory structure.</span></p><div><hr></div><h2><span>7. Development Workflow</span></h2><p><span>The general software environment can be represented as:</span></p><pre><code><span>Windows
   │
   ▼
WSL Ubuntu
   │
   ├── Git / GitHub
   ├── Python
   ├── MicroPython
   ├── ESP-IDF
   └── Xtensa Toolchain
          │
          ▼
     ESP32-S3
          │
          ▼
    S3 MINI PRO</span></code></pre><p><span>MicroPython is mainly used for programming the onboard devices, while ESP-IDF and the compiler toolchain provide the lower-level support required for ESP32-S3 development.</span></p><div><hr></div><h2><span>Key Point</span></h2><p><span>The course is </span><strong><span>Linux-based</span></strong><span>, but Windows users do not need to install Linux as a separate operating system.</span></p><p><span>Using </span><strong><span>WSL with Ubuntu</span></strong><span> provides the Linux environment needed for ESP32-S3 and MicroPython development while allowing Windows to remain the main operating system.</span></p></body></html><!--EndFragment-->
</body>
</html>