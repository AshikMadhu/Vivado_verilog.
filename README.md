<div align="center">

<!-- HERO ANIMATION -->
<img src="assets/fpga-circuit-banner.gif" width="100%" alt="AMD Vivado FPGA circuit animation" />

<br/>
<br/>

# ⚡ AMD VIVADO 2023.2

### FPGA DEVELOPMENT · VERILOG HDL · WINDOWS INSTALLATION

**From a fresh download to your first FPGA design.**

<br/>

<img src="https://img.shields.io/badge/VIVADO-2023.2-E5243B?style=for-the-badge&logo=amd&logoColor=white" />
<img src="https://img.shields.io/badge/PLATFORM-WINDOWS-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/EDITION-ML_STANDARD-7856D8?style=for-the-badge" />
<img src="https://img.shields.io/badge/FOCUS-FPGA_%7C_VERILOG-00A6A6?style=for-the-badge" />

<br/>
<br/>

<a href="https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html">
  <img src="https://img.shields.io/badge/⬇%20DOWNLOAD%20VIVADO%202023.2-Official%20AMD%20Download-E5243B?style=for-the-badge" alt="Download Vivado 2023.2" />
</a>

<br/>
<br/>

<sub>A beginner-friendly installation guide for students, FPGA enthusiasts and Verilog learners.</sub>

</div>

---

## 🚀 Start here

You don't need to download a 100 GB installation image.

For a regular Windows installation, AMD provides a much smaller **203.13 MB Web Installer** that downloads the tools and FPGA device families you select.

<div align="center">

### THE DOWNLOAD YOU NEED

<img src="https://img.shields.io/badge/FILE-Windows%20Web%20Installer-E5243B?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/SIZE-203.13%20MB-00A6A6?style=flat-square" />
<img src="https://img.shields.io/badge/FORMAT-.EXE-7856D8?style=flat-square" />

<br/>

**AMD Unified Installer for FPGAs & Adaptive SoCs 2023.2**

[**OPEN OFFICIAL AMD DOWNLOAD PAGE ↗**](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html)

</div>

> 💡 **Remember:** Sign in using your own AMD account when the installer asks for it. You do not need to download the entire 103.92 GB SFD image for this installation method.

### ✅ Before you begin

Make sure you have:

- A 64-bit Windows PC.
- A working internet connection.
- An AMD account.
- Enough free disk space for your selected tools and FPGA devices.

<details>
<summary>🖥️ Windows compatibility</summary>

AMD's Vivado 2023.2 documentation lists these supported Windows configurations:

| Operating system | Supported versions |
|---|---|
| Windows 10 Professional / Enterprise | 21H2, 22H2 |
| Windows 11 | 21H2, 22H2 |

Other Windows releases and Home editions are not listed in this release's supported OS table. This does not necessarily mean they cannot run the software.

[View AMD's official compatibility documentation ↗](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Operating-Systems)

</details>

---

## 📥 01 — Download the installer

<sub>GETTING THE CORRECT VERSION</sub>

**Step 1.** Open the official [AMD Vivado 2023.2 download page](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html).

**Step 2.** Find this section:

`Vivado™ ML Edition – 2023.2 – Oct 19, 2023`

**Step 3.** Locate and download:

`AMD Unified Installer for FPGAs & Adaptive SoCs 2023.2: Windows Self Extracting Web Installer`

### Choose carefully

<div align="center">

| <img src="https://img.shields.io/badge/RECOMMENDED-00A86B?style=flat-square" /> | <img src="https://img.shields.io/badge/NOT_NEEDED_FOR_THIS_GUIDE-CC3545?style=flat-square" /> |
|:---:|:---:|
| **Windows Web Installer** | **Full SFD Image** |
| <img src="https://img.shields.io/badge/203.13_MB-E5243B?style=for-the-badge" /> | <img src="https://img.shields.io/badge/103.92_GB-64748B?style=for-the-badge" /> |
| `.EXE` | `.TAR.GZ` |
| Downloads selected components | Full installation image |

</div>

For the standard online installation, choose the Windows Web Installer.

**Important:** Select the original 2023.2 entry, not the separate 2023.2.1 or 2023.2.2 update packages.

---

## ⚙️ 02 — Run the installer

<sub>LET'S GET VIVADO SET UP</sub>

Once the download finishes:

1. Open your **Downloads** folder.
2. Locate the downloaded `.exe` file.
3. Double-click to launch the AMD Unified Installer.
4. Verify the publisher if Windows displays a security prompt.
5. Click **Next**.

The installer will open and guide you through the configuration process.

---

## 🔐 03 — Sign in to AMD

The Unified Installer requires AMD account credentials for the web-installation flow.

- Enter your AMD account email and password.
- New users can choose the registration option.
- Complete any account verification requested.

<sub>Use your own AMD account rather than sharing credentials.</sub>

---

## 🧩 04 — Select the installation options

This is the most important part of the setup.

Follow these selections:

<div align="center">

<img src="https://img.shields.io/badge/01_INSTALLATION_METHOD-7856D8?style=flat-square" />

### Download and Install Now

Downloads and installs only the components you select.

<br/>

<img src="https://img.shields.io/badge/02_PRODUCT-0078D4?style=flat-square" />

### Vivado

Select Vivado as the product to install.

<br/>

<img src="https://img.shields.io/badge/03_EDITION-00A6A6?style=flat-square" />

### Vivado ML Standard

Recommended for the general FPGA design workflow covered here.

</div>

### 🎯 Choose your FPGA device family

Select the device family required by your college laboratory or physical FPGA board.

Some examples supported by ML Standard include:

- Artix-7
- Spartan-7
- Selected Zynq-7000 devices

⚠️ **Do not select a device family blindly.** ML Standard does not support every device available in ML Enterprise. Verify your exact FPGA part number in [AMD's supported-device list](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices).

<details>
<summary>❔ Why choose Vivado ML Standard?</summary>

Vivado ML Standard is suitable for the general design workflow described in this guide.

AMD states that a separate license is not required for Vivado ML Standard. However, some device-specific capabilities may have additional licensing conditions.

[Explore the official device support matrix ↗](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices)

</details>

---

## 💾 05 — Review and install

Before starting the installation, review the selected tools and devices.

### Installation checklist

- [ ] Product: Vivado
- [ ] Edition: ML Standard
- [ ] Required FPGA device family selected
- [ ] Installation folder selected
- [ ] Sufficient disk space available

### 📁 Recommended installation directory

```text
C:\Xilinx
```

> ⚠️ **Important:** The installation directory path must not contain spaces.

Once everything is correct:

1. Accept the displayed license agreements.
2. Review the Installation Summary.
3. Check the required disk space.
4. Click **Install**.

Now let AMD download and install the selected components.

<div align="center">

<img src="https://img.shields.io/badge/INSTALLATION-IN_PROGRESS-0078D4?style=for-the-badge" />

<sub>Keep your PC connected to the internet and power until installation finishes.</sub>

</div>

---

## 🎉 06 — Launch Vivado

Installation complete? Let's verify it.

1. Open the Windows Start menu.
2. Search for `Vivado 2023.2`.
3. Launch the application.
4. Wait for the IDE to open.
5. Check the version in the About / version information.

<div align="center">

<img src="https://img.shields.io/badge/✓-INSTALLATION_COMPLETE-00A86B?style=for-the-badge" />

### You're ready to build!

**Write Verilog. Design digital circuits. Explore FPGA development.**

</div>

<details>
<summary>🔌 Do I need cable drivers?</summary>

Not for simply opening Vivado, writing HDL source files or running behavioral simulations.

Cable drivers become relevant when connecting to and programming supported physical FPGA hardware.

[AMD 2023.2 Cable Driver Instructions ↗](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installing-Cable-Drivers)

</details>

---

## 🗺️ Your installation journey

A quick visual summary of the entire process:

```mermaid
flowchart TD
    A["📥 Download Vivado 2023.2"] --> B["▶ Run Windows Installer"]
    B --> C["🔐 Sign in to AMD"]
    C --> D["⚙ Download and Install Now"]
    D --> E["🧩 Select Vivado ML Standard"]
    E --> F["🎯 Select FPGA Device Family"]
    F --> G["💾 Review Installation Summary"]
    G --> H["🚀 Install Vivado"]
    H --> I["✅ Launch Vivado 2023.2"]

    style A fill:#263B64,stroke:#398BFF,color:#FFFFFF
    style B fill:#263B64,stroke:#398BFF,color:#FFFFFF
    style C fill:#382A61,stroke:#9875FF,color:#FFFFFF
    style D fill:#382A61,stroke:#9875FF,color:#FFFFFF
    style E fill:#164B53,stroke:#00C6B7,color:#FFFFFF
    style F fill:#164B53,stroke:#00C6B7,color:#FFFFFF
    style G fill:#674019,stroke:#FFAD42,color:#FFFFFF
    style H fill:#674019,stroke:#FFAD42,color:#FFFFFF
    style I fill:#165438,stroke:#34D399,color:#FFFFFF
```

---

## 🛠️ Common problems

<details>
<summary>❌ I downloaded a huge 103.92 GB file.</summary>

You selected the Full Single-File Download (SFD).

Return to the original 2023.2 section and select the 203.13 MB Windows Self Extracting Web Installer.

</details>

<details>
<summary>🔐 The installer is asking for an AMD account.</summary>

Sign in with your own AMD account. If you do not have one, create an account through AMD's official website.

</details>

<details>
<summary>🌐 Download failed or HTTP 403 / Forbidden appeared.</summary>

Try signing in again, restarting the download, or using another browser or trusted network.

Do not run incomplete downloads or use unofficial installer mirrors.

[AMD Download Verification Guide ↗](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Download-Verification)

</details>

<details>
<summary>💽 The installer says there is insufficient disk space.</summary>

Return to the device and component selection screens. Select only what your course or FPGA board requires, then review the Installation Summary again.

</details>

<details>
<summary>📂 The installation directory is rejected.</summary>

Use a simple path without spaces, such as:

`C:\Xilinx`

</details>

<details>
<summary>⚡ The installer cannot connect to the internet.</summary>

Check your internet connection and whether a firewall, proxy, or network policy is blocking the installer.

[AMD Internet Connection Troubleshooting ↗](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Resolve-Internet-Connection-Issues)

</details>

---

## 📚 Official resources

Always prefer AMD's official documentation when checking installation requirements or device compatibility.

| Resource | Documentation |
|---|---|
| ⬇️ Download | [Vivado 2023.2 Downloads](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html) |
| 📖 Installation | [AMD UG973 — Installation Flow](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installation-Flow) |
| 🖥️ Compatibility | [Supported Operating Systems](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Operating-Systems) |
| 🧩 FPGA Devices | [Supported Devices](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices) |
| 🔌 Hardware Setup | [Cable Driver Installation](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installing-Cable-Drivers) |

---

<div align="center">

## ⚡ What's next?

**Learn. Design. Simulate. Build.**

This repository is intended to grow beyond installation instructions, with practical Verilog HDL examples, testbenches and FPGA learning resources.

<br/>

<img src="https://img.shields.io/badge/THINK-DIGITAL-0078D4?style=for-the-badge" />
<img src="https://img.shields.io/badge/DESIGN-WITH_VERILOG-7856D8?style=for-the-badge" />
<img src="https://img.shields.io/badge/BUILD-WITH_FPGA-E5243B?style=for-the-badge" />

<br/>
<br/>

<sub>Made for students exploring digital design and FPGA development.</sub>

<sub>Vivado and related product names are trademarks of Advanced Micro Devices, Inc. This is an independent student-created guide and is not affiliated with or endorsed by AMD.</sub>

</div>
