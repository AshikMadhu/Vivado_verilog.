<div align="center">

<img src="assets/fpga-circuit-banner.gif" alt="Animated FPGA circuit banner" width="100%" />

# AMD Vivado 2023.2

### Windows Installation Guide

A clear, student-friendly walkthrough — from the official download to your first launch.

<p>
  <img src="https://img.shields.io/badge/VERSION-2023.2-E5243B?style=flat-square&logo=amd&logoColor=white" alt="Vivado 2023.2" />
  <img src="https://img.shields.io/badge/PLATFORM-Windows-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/EDITION-ML%20Standard-343A40?style=flat-square" alt="ML Standard" />
  <img src="https://img.shields.io/badge/FOCUS-FPGA%20%2F%20Verilog-315EFB?style=flat-square" alt="FPGA and Verilog" />
</p>

<a href="https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html">
  <img src="https://img.shields.io/badge/↓%20GET%20VIVADO%202023.2-Official%20AMD%20Download-E5243B?style=for-the-badge" alt="Get Vivado 2023.2 from AMD" />
</a>

<sub>Independent student guide · Installer is downloaded directly from AMD</sub>

</div>

---

## Start here

> **The recommended download is the _Windows Self Extracting Web Installer_ (203.13 MB).** Download it from AMD, sign in with your own AMD account, then follow the steps below and select **Vivado ML Standard**.

| Before you begin | What you need |
|---|---|
| **Computer** | 64-bit Windows PC |
| **Account** | Your own AMD account |
| **Connection** | Internet access during the web installation |
| **Storage** | Enough free space for the components and FPGA device families you select |

<details>
<summary><strong>Windows compatibility — check your version</strong></summary>

The Vivado 2023.2 documentation lists these supported Windows versions:

- Windows 10 Professional / Enterprise: 21H2 and 22H2
- Windows 11: 21H2 and 22H2

Newer Windows releases and Windows Home editions are not listed in the 2023.2 support table. This does not establish that they cannot run Vivado; it means they are not listed as supported for this release.

See [AMD's supported operating systems](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Operating-Systems).

</details>

## 01 / Get the correct installer

Open the [official AMD Vivado 2023.2 download page](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html) and find:

**Vivado™ ML Edition – 2023.2 – Oct 19, 2023**

Choose the Windows web installer:

| Download | File | Listed size | Use it? |
|---|---:|---:|---|
| **Windows Self Extracting Web Installer** | `.EXE` | **203.13 MB** | **Yes — recommended** |
| Full Single-File Download (SFD) | `.TAR.GZ` | 103.92 GB | No — not for this walkthrough |

The web installer downloads the components you select during setup. The full SFD is a separate, much larger installation image.

<details>
<summary><strong>What if I use Linux?</strong></summary>

AMD provides a separate Linux self-extracting web installer (`.BIN`). The Windows steps in this guide do not apply to Linux. Follow the Linux-specific instructions in [AMD UG973](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installation-Flow).

</details>

## 02 / Install Vivado

Follow this sequence in the AMD Unified Installer.

```mermaid
flowchart TD
    A[Open AMD 2023.2 page] --> B[Download Windows Web Installer]
    B --> C[Run the EXE]
    C --> D[Sign in to AMD]
    D --> E[Download and Install Now]
    E --> F[Select Vivado]
    F --> G[Choose ML Standard + required device]
    G --> H[Review settings and storage]
    H --> I[Install]
    I --> J[Launch Vivado 2023.2]
    style A fill:#202938,stroke:#E5243B,color:#fff
    style J fill:#173D36,stroke:#2EAF83,color:#fff
```

### Step 1 — Run the installer

1. Open your **Downloads** folder.
2. Double-click the downloaded AMD `.exe` file.
3. If Windows shows a User Account Control prompt, verify that the publisher is AMD / Advanced Micro Devices before continuing.
4. Click **Next** in the installer.

### Step 2 — Sign in

Sign in with your own AMD account. If you do not have one, use AMD's account registration option and complete the requested verification.

### Step 3 — Choose the installation method and product

Select these options:

| Installer screen | Select |
|---|---|
| Installation method | **Download and Install Now** |
| Product | **Vivado** |
| Edition | **Vivado ML Standard** |

`Download and Install Now` is the online installation path covered by this guide. `Download Image (Install Separately)` creates an installation image for a separate installation step.

### Step 4 — Select your FPGA device family

Choose the device family required by your college lab or physical FPGA board. Examples in the ML Standard device list include **Artix-7** and **Spartan-7**, subject to the specific supported part numbers.

- Check your board manual, product page, or FPGA part number.
- Follow the device specified by your instructor, if one is provided.
- Select only the device families you need; selecting more increases download and storage requirements.
- If you are unsure, confirm the device with your instructor before continuing.

Check [AMD's Vivado 2023.2 supported-device table](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices) before choosing.

<details>
<summary><strong>Why ML Standard?</strong></summary>

ML Standard is the edition recommended for the general design workflow described in this guide. AMD states that ML Standard does not require a separate FLEX license. Its device and feature support differs from ML Enterprise, and certain device-specific bitstream-generation capabilities may have licensing conditions. Verify your exact device in AMD's support table.

</details>

### Step 5 — Review and install

Keep the components required for your coursework selected. Before clicking **Install**, review the Installation Summary:

- Vivado ML Standard is selected.
- The required FPGA device family is selected.
- The destination folder is valid.
- The available disk space meets the installer's requirement.

**Suggested installation folder:**

```text
C:\Xilinx
```

> **Important:** AMD's 2023.2 installation guide says the installation-directory path must not contain spaces. Avoid paths such as `C:\Program Files\Xilinx Vivado`.

Accept the displayed license agreements, click **Install**, and let the installer finish. Keep your PC connected to the internet and power during installation.

## 03 / Launch and verify

1. Open the Windows **Start** menu.
2. Search for **Vivado 2023.2**.
3. Launch Vivado from the AMD / Xilinx design tools group.
4. Wait for the IDE to open and confirm the version in its About or version information.

<div align="center">

**Installed successfully? You're ready to start working with FPGA design and Verilog HDL.**

</div>

<details>
<summary><strong>Do I need cable drivers now?</strong></summary>

Cable drivers are relevant when connecting to and programming supported physical FPGA hardware. They are not required just to open the IDE or work with HDL files and behavioral simulation. Follow [AMD's 2023.2 cable-driver instructions](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installing-Cable-Drivers) when you reach the hardware-programming stage.

</details>

## Troubleshooting

<details>
<summary><strong>I downloaded a huge file instead of the small installer.</strong></summary>

You likely selected the **103.92 GB SFD**. Return to the original Vivado ML Edition – 2023.2 section and choose the **203.13 MB Windows Self Extracting Web Installer**.

</details>

<details>
<summary><strong>The installer asks me to sign in.</strong></summary>

The web-installer flow requires AMD account credentials. Sign in with your own account or create one through AMD's official website.

</details>

<details>
<summary><strong>The download fails or shows HTTP 403 / Forbidden.</strong></summary>

Sign in again on AMD's download page and restart the download. If it continues, try another browser or trusted network. Do not use unofficial mirrors, and do not run an incomplete download. For file verification, see [AMD's download-verification instructions](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Download-Verification).

</details>

<details>
<summary><strong>The installer cannot connect to the internet.</strong></summary>

Check your connection and whether a firewall, proxy, or college network policy is blocking the installer. Ask your network administrator about proxy settings when applicable. Do not permanently disable security software to work around the issue. See [AMD's connection troubleshooting guide](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Resolve-Internet-Connection-Issues).

</details>

<details>
<summary><strong>There is not enough disk space.</strong></summary>

Return to the component and device-family selection screens. Select only what your course or board requires, then check the Installation Summary again. The required space depends on your selections.

</details>

<details>
<summary><strong>The installation folder is rejected.</strong></summary>

Use a folder path without spaces, such as `C:\Xilinx`.

</details>

---

## What's in this repository?

This guide covers the Vivado installation. Verilog practicals and testbenches are planned to be organized separately:

```text
Verilog-Programs/
├── Combinational/
│   ├── Adders-and-Subtractors/
│   ├── Multiplexers-and-Demultiplexers/
│   ├── Encoders-and-Decoders/
│   └── Comparators/
└── Sequential/
    ├── Flip-Flops/
    ├── Counters/
    └── Shift-Registers/
```

## Official AMD references

- [Vivado 2023.2 downloads](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html)
- [UG973 — Installation flow](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installation-Flow)
- [UG973 — Supported operating systems](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Operating-Systems)
- [UG973 — Supported devices](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices)
- [UG973 — Cable drivers](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installing-Cable-Drivers)

<div align="center">

---

**Learn digital design. Build with Verilog. Explore FPGAs.**

<sub>Vivado and related product names are trademarks of Advanced Micro Devices, Inc. This is an independent student-created guide and is not an official AMD publication.</sub>

</div>
