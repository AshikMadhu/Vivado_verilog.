<div align="center">

<img src="assets/fpga-circuit-banner.gif" alt="Animated FPGA circuit banner — Vivado 2023.2" width="100%" />

# AMD Vivado 2023.2 — Installation Guide

### A first-timer-friendly guide for setting up Vivado on Windows

[![Version](https://img.shields.io/badge/Vivado-2023.2-174ea6?style=for-the-badge&logo=amd&logoColor=white)](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)](#windows-compatibility)
[![Edition](https://img.shields.io/badge/Edition-ML_Standard-0b8f87?style=for-the-badge)](#which-edition-should-i-select)
[![Purpose](https://img.shields.io/badge/Use-Verilog_%26_FPGA-6b4bbd?style=for-the-badge)](#what-this-repository-is-for)

**Official AMD download · Version-specific instructions · No bundled installer**

</div>

---

## ✨ Start here

> **Recommended route:** Download the **Windows Self Extracting Web Installer** from AMD's official Vivado 2023.2 page, sign in with your own AMD account, choose **Download and Install Now**, and install **Vivado ML Standard**.

<div align="center">

### <a href="https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html">⬇️ OPEN THE OFFICIAL VIVADO 2023.2 DOWNLOAD PAGE</a>

<sub>This is AMD's version-specific download page. The download may ask you to sign in.</sub>

</div>

### Quick checklist

- [ ] I am using a **64-bit Windows PC**.
- [ ] I checked the Windows compatibility note below.
- [ ] I have a working internet connection and enough free disk space.
- [ ] I can sign in to my own AMD account.
- [ ] I selected the **203.13 MB Windows Web Installer** — not the 103.92 GB full image.
- [ ] I selected **Vivado ML Standard** and the device family required by my course or FPGA board.

---

## 🗺️ Installation at a glance

```mermaid
flowchart TD
    A[Open AMD Vivado 2023.2 page] --> B[Download Windows Web Installer · 203.13 MB]
    B --> C[Run the EXE]
    C --> D[Sign in with your AMD account]
    D --> E[Choose Download and Install Now]
    E --> F[Select Vivado]
    F --> G[Choose ML Standard + required device family]
    G --> H[Review storage and install path]
    H --> I[Install and launch Vivado 2023.2]
```

---

## 📌 Contents

- [What this repository is for](#what-this-repository-is-for)
- [Before you download](#before-you-download)
- [Windows compatibility](#windows-compatibility)
- [Choose the correct download](#choose-the-correct-download)
- [Step-by-step installation](#step-by-step-installation)
- [Which edition should I select](#which-edition-should-i-select)
- [How to confirm installation](#how-to-confirm-installation)
- [Troubleshooting](#troubleshooting)
- [What is coming next in this repository](#what-is-coming-next-in-this-repository)
- [Official AMD references](#official-amd-references)

---

## 🎯 What this repository is for

This repository is a practical installation companion for students who need **AMD Vivado 2023.2** for digital electronics, Verilog HDL coursework, RTL design, and FPGA-related lab work.

It is written for someone opening Vivado's download page for the first time. Follow the steps in order; the guide points to AMD's own download portal and documentation.

**Important:** This repository does **not** contain Vivado's installer, installation image, license files, or any AMD software. Every user downloads the software directly from AMD and uses their own AMD account. This keeps the download authentic and avoids redistributing software.

## 🧰 Before you download

| Requirement | What to check |
|---|---|
| Computer | A 64-bit Windows PC. AMD states that the full Vivado installer is for 64-bit machines. |
| Operating system | Review the exact 2023.2 support list in [Windows compatibility](#windows-compatibility). |
| Internet | A stable connection. The small web installer downloads the components you select during setup. |
| Storage | Check the installer’s **Installation Summary** before proceeding. The space required depends on selected tools and device families. |
| AMD account | Have your own AMD account ready. The web-installer flow requires AMD account credentials. |
| FPGA board (if applicable) | Know the board name or FPGA part number so you can choose the correct device family. Ask your instructor if unsure. |

### Windows compatibility — read this before installing

AMD's **Vivado 2023.2** documentation lists these supported Windows versions:

- **Windows 10 Professional / Enterprise:** 21H2 and 22H2.
- **Windows 11:** 21H2 and 22H2.

The 2023.2 support table does **not** list later Windows 11 releases (for example, 23H2, 24H2, or 25H2), nor does it list Windows Home editions. That does not prove the installer cannot run on those systems; it means they are **not listed as supported for this release** in AMD's 2023.2 documentation. If you use a newer Windows version, check with your college or AMD support before relying on it for a graded lab setup.

Official reference: [AMD UG973 — Supported Operating Systems](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Operating-Systems).

---

## 📥 Choose the correct download

Open the [official AMD Vivado 2023.2 download page](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html) and find the section titled:

**Vivado™ ML Edition – 2023.2 – Oct 19, 2023**

Choose the entry shown below:

<details open>
<summary><strong>✅ Recommended for Windows — Windows Self Extracting Web Installer</strong></summary>

| Field | AMD's listing |
|---|---|
| Exact download title | AMD Unified Installer for FPGAs & Adaptive SoCs 2023.2: Windows Self Extracting Web Installer |
| File type | `.EXE` |
| Listed file size | **203.13 MB** |
| Download location | [AMD Vivado 2023.2 archive](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html) |

This is the lightweight installer. After you sign in and select the product, edition, and device families, it downloads the components required for those selections and installs them.

</details>

<details>
<summary><strong>⚠️ The very large alternative — Full Single-File Download (SFD)</strong></summary>

AMD also lists **AMD Unified Installer for FPGAs & Adaptive SoCs 2023.2 SFD** as a TAR/GZIP archive of **103.92 GB**. This is not the small Windows web installer described in this guide. It is intended for a separate full-image installation workflow.

For a normal student installation with a working internet connection, use the Windows Web Installer above. Do not choose the 103.92 GB SFD by mistake.

</details>

<details>
<summary><strong>Linux users</strong></summary>

AMD lists a separate Linux Self Extracting Web Installer (`.BIN`). The Windows instructions below do not apply to Linux. Use the Linux installer and the Linux-specific steps in [AMD UG973](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installation-Flow).

</details>

> **Version check:** Select the original **2023.2** Windows web installer in the first Vivado ML Edition section. The same page also lists later 2023.2.1 and 2023.2.2 update downloads further down. Do not select an update package when you are trying to obtain the base 2023.2 installer for a college version match.

---

## 🧭 Step-by-step installation

### 1. Open the official version page

Go to the [AMD Vivado 2023.2 download page](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html). Scroll to **Vivado™ ML Edition – 2023.2 – Oct 19, 2023**.

### 2. Download the Windows Web Installer

Click the entry named:

`AMD Unified Installer for FPGAs & Adaptive SoCs 2023.2: Windows Self Extracting Web Installer`

Confirm that the file type is **EXE** and the listed size is **203.13 MB**. If the page asks you to sign in, continue with your own AMD account. Save the downloaded file somewhere easy to find, such as your Downloads folder.

### 3. Start the installer

1. Open **File Explorer → Downloads** (or the folder where you saved the file).
2. Double-click the downloaded `.exe` file.
3. If Windows displays a User Account Control prompt, check that the publisher is AMD / Advanced Micro Devices, then choose **Yes** to continue.
4. When the Unified Installer opens, choose **Next**.

Windows may hide known file extensions. The installer can therefore appear with a filename ending in `xsetup` or another name without the visible `.exe` extension. Use the file you downloaded from AMD; do not rename it or download an installer from an unofficial site.

### 4. Sign in to AMD

Enter your own AMD account email / username and password when the installer asks for them. The 2023.2 web-installer flow requires AMD account credentials.

If you do not have an account, use the **Create Account / Sign Up** option on AMD's official website, complete the registration flow, and then return to the installer. Do not share your account password with classmates; each person should use their own account.

### 5. Choose the installation method

When the installer asks how you want to install, select:

**Download and Install Now** → **Next**

This method downloads only the components selected on the following screens and then installs them. The alternative **Download Image (Install Separately)** creates an installation image for a separate installation step; it is not needed for the normal procedure in this guide.

### 6. Select the product

On the **Select Product to Install** screen, choose **Vivado**. Continue with **Next**.

Do not select other AMD products unless your course specifically requires them.

### 7. Select the edition

Choose:

**Vivado ML Standard**

This is the Standard edition intended for the general Vivado design workflow covered in this repository. AMD's 2023.2 documentation states that Vivado ML Standard does not require a separate FLEX license. Check the device support matrix below to ensure your target FPGA is included. AMD also notes that certain device-specific bitstream-generation capabilities may be subject to licensing; consult the device table if your target device has special requirements.

### 8. Select the device family

Choose the device family required by your college lab or the exact FPGA on your development board.

- If you have a physical FPGA board, check the board's product page, board manual, or printed FPGA part number.
- If your instructor specifies a device family or part, follow that specification.
- Do not select every device family “just in case”; selecting fewer families reduces download and storage requirements.
- If you are unsure, pause here and ask your instructor before selecting a device family.

AMD's [Vivado ML Standard supported-device table](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices) lists the exact devices available in the Standard edition. For example, the table includes Artix-7 and Spartan-7 device families, subject to the specific part numbers listed there.

### 9. Review the tool components

Keep the **Vivado Design Suite** components needed for your coursework selected. Optional components such as Documentation Navigator (DocNav) can be left selected if you want the integrated documentation. Unneeded products or device families can be deselected to save space.

For a basic Verilog / RTL design and simulation workflow, you do not need to install every product shown in the Unified Installer. Follow your college's software requirements if it has a prescribed component list.

### 10. Accept the license agreements

Read the displayed license agreements. To proceed, accept the agreements presented by the installer, including the AMD/Xilinx and third-party terms when shown. Continue with **Next**.

### 11. Choose the installation folder

A simple recommended location is:

```text
C:\Xilinx
```

**Important:** AMD's 2023.2 installation guide explicitly warns that the installation-directory path must **not contain spaces**. Avoid paths such as `C:\Program Files\Xilinx Vivado`.

You may keep the default shortcut and file-association options unless you have a reason to change them.

### 12. Review the Installation Summary

Before clicking Install, carefully review the summary. AMD says this screen shows the selected devices, design tools, installation options, installation locations, download locations, and disk-space requirements.

Check that:

- The edition is **Vivado ML Standard**.
- The required device family is selected.
- The installation path contains no spaces.
- Your drive has the required available space.

Only continue when the selections and available storage look correct.

### 13. Install Vivado

Click **Install** and allow the installer to download and install the selected components. Keep the computer connected to the internet and power. Do not close the installer while installation is in progress.

The duration depends on your internet speed, storage performance, and selected components. The progress and completion message are displayed by the installer.

### 14. Finish the setup

When the installer reports that installation completed successfully, finish / close the installer. If you selected desktop shortcuts, a Vivado shortcut may be available on the desktop. You can also find it from the Windows Start menu.

---

## 🧩 Which edition should I select?

| Option | Choose it? | Explanation |
|---|---:|---|
| **Vivado ML Standard** | **Yes — recommended for this guide** | The appropriate Standard edition for the general digital-design workflow described here. AMD says no separate FLEX license is required for ML Standard. |
| Vivado ML Enterprise | Usually no | An Enterprise edition with a broader device / feature scope. Use it only if your college or target device requires it. |
| Vivado Lab Edition | No, not for this full design workflow | A compact tool focused on programming and debugging hardware, rather than the full Vivado design environment. |

**Device support matters:** ML Standard does not include every device listed for Enterprise. Verify the exact FPGA part in [AMD's 2023.2 supported-device table](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices) before proceeding.

---

## ✅ How to confirm installation

1. Open the Windows **Start** menu.
2. Search for **Vivado 2023.2**.
3. Launch **Vivado 2023.2** from the AMD / Xilinx design tools group.
4. Wait for the Vivado IDE to open fully.
5. Confirm that the application identifies itself as version **2023.2** (for example, from its About / version information).

A successful launch confirms that the application is installed. It does not by itself confirm that a particular FPGA board or programming cable is configured.

### Do I need cable drivers now?

Not for simply opening the IDE or working with HDL source files and behavioral simulation. Cable drivers are relevant when connecting to and programming supported physical FPGA hardware. Follow AMD's [2023.2 cable-driver instructions](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installing-Cable-Drivers) when you reach the hardware-programming stage, and use the driver instructions for your specific board / cable.

---

## 🛠️ Troubleshooting

<details>
<summary><strong>1. I downloaded a huge file instead of a small installer.</strong></summary>

You likely selected the **103.92 GB SFD full image**. For the Windows web-install procedure in this README, return to AMD's 2023.2 page and select the **203.13 MB Windows Self Extracting Web Installer** under the original **Vivado ML Edition – 2023.2** section.

</details>

<details>
<summary><strong>2. The installer asks me to sign in, but I do not have an AMD account.</strong></summary>

The lightweight web installer requires AMD account credentials. Create your own account through AMD's official website, complete any account verification requested, and then return to the installer. Do not use a friend's password or a shared account.

</details>

<details>
<summary><strong>3. The download fails or the browser shows “Failed – Forbidden” / HTTP 403.</strong></summary>

A 403 response means the download request was refused; it does not tell you by itself whether the cause is the browser session, authentication, network, or a server-side restriction. Try this sequence:

1. Return to the official AMD 2023.2 download page and sign in again if prompted.
2. Start a fresh download of the Windows Web Installer.
3. If the problem continues, try a different browser or a different trusted network.
4. Do not use third-party download mirrors or installers shared from unknown sources.
5. If the browser left an incomplete temporary download, do not run it. Restart the download and use the completed `.exe` file only.

AMD's 2023.2 download page also provides download-verification controls. AMD recommends checking a downloaded file's authenticity and integrity when needed. See [AMD UG973 — Download Verification](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Download-Verification).

</details>

<details>
<summary><strong>4. The installer cannot connect to the internet.</strong></summary>

Confirm that the PC has internet access and that a firewall, proxy, or network policy is not blocking the installer. If you are on a college network, ask the network administrator whether a proxy is required. Do not disable security software permanently to work around a connection problem.

AMD's version-specific guide includes [Resolve Internet Connection Issues](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Resolve-Internet-Connection-Issues).

</details>

<details>
<summary><strong>5. The installation directory is rejected.</strong></summary>

Choose a simple folder such as `C:\Xilinx`. AMD specifically states that the installation-directory path must not contain spaces.

</details>

<details>
<summary><strong>6. The installer says there is not enough disk space.</strong></summary>

Go back to the component and device-family selection screens and select only what your course or board requires. Then review the Installation Summary again. The space requirement changes with the selected products and devices, so use the value shown by your own installer rather than relying on a generic number from an unrelated installation guide.

</details>

<details>
<summary><strong>7. I see Vivado 2026.x / another release instead of 2023.2.</strong></summary>

Go back to AMD's [version-specific 2023.2 page](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html). Make sure the selected download is the **original 2023.2 Windows Web Installer**, not the current release or a later 2023.2 update package.

</details>

<details>
<summary><strong>8. Windows asks for administrator permission.</strong></summary>

This can happen when installing system-level software. Proceed only when the file came from AMD's official download page and the publisher information is consistent with AMD / Advanced Micro Devices. If your PC is managed by your college or employer, contact its administrator if installation is blocked.

</details>

---

## 📚 What is coming next in this repository

The installation instructions are kept separate from the practical programs. Verilog source files and their testbenches will be added later under [`Verilog-Programs/`](Verilog-Programs/README.md).

Planned organization:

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

Each practical can later include its Verilog design, testbench, and any supporting notes or waveform references. **No sample programs are included in this installation guide.**

---

## 🔗 Official AMD references

These are the primary sources used to prepare this guide. Prefer them over third-party download pages or old screenshots.

| AMD source | Why it matters |
|---|---|
| [Vivado 2023.2 Downloads](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2023-2.html) | Official version-specific downloads, installer names, file types, and listed file sizes. |
| [UG973 — Download the Installation File](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Download-the-Installation-File) | The exact 2023.2 installer choices and the 64-bit note. |
| [UG973 — Installation Flow](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installation-Flow) | Web-installer sign-in, Download and Install Now, and Download Image workflows. |
| [UG973 — Run the Installation File](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Run-the-Installation-File) | Installer sequence and the no-spaces installation-path warning. |
| [UG973 — Supported Operating Systems](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Operating-Systems) | Windows versions listed as supported for 2023.2. |
| [UG973 — Supported Devices](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Supported-Devices) | Device support in ML Standard vs ML Enterprise and the Standard-edition license note. |
| [UG973 — Download Verification](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Download-Verification) | How AMD provides authenticity / integrity verification for downloads. |
| [UG973 — Resolve Internet Connection Issues](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Resolve-Internet-Connection-Issues) | Proxy and firewall checks when the installer cannot connect. |
| [UG973 — Cable Drivers](https://docs.amd.com/r/2023.2-English/ug973-vivado-release-notes-install-license/Installing-Cable-Drivers) | Driver setup when moving from simulation to physical FPGA programming. |

---

<div align="center">

**Made for students learning digital design and Verilog.**

Download Vivado only from AMD. Verify your college's required release and FPGA device before installing.

<sub>Vivado and related product names are trademarks of Advanced Micro Devices, Inc. This is an independent student guide and is not an official AMD publication.</sub>

</div>
