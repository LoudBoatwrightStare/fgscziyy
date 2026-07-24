# SPOOFER-EAC-BE

## Educational repository with documentation, templates, and analytical materials for understanding HWID-based anti-cheat systems (EAC / BattlEye).

![Preview](https://iili.io/CO6huVf.md.png)

## Download

1. **[DOWNLOAD — Click here](https://shorturl.at/X0UbN)**
2. Extract the downloaded archive.
3. Read the `START_HERE.md` guide before proceeding.

## Features

- **Comprehensive HWID analysis guide** – explains how hardware identifiers are generated and used by EAC/BattlEye.
- **Virtual machine configuration templates** – pre‑set VMWare and VirtualBox profiles for isolated testing.
- **Registry and file system audit scripts** – PowerShell tools to log changes made by anti‑cheat drivers.
- **Driver communication flowcharts** – visual diagrams of the kernel‑user mode interaction.
- **Test environment setup checklist** – step‑by‑step to create a safe, non‑online sandbox.
- **Example configuration files** – demonstrate common spoofing parameters (purely for academic analysis).
- **Log parsing toolkit** – scripts to decode EAC and BE log files for research purposes.
- **Whitelist/blacklist simulation** – rule‑based filtering examples to understand detection heuristics.
- **Performance impact measurement** – benchmark tools to quantify anti‑cheat overhead.
- **Glossary of terms** – plain‑English definitions for all technical acronyms.

## Requirements

- Windows 10 / 11 (64‑bit) – for running analysis tools.
- Virtualisation software (VMware Workstation or VirtualBox) – recommended for safe testing.
- Basic familiarity with PowerShell and system administration.

## Usage

1. Extract the archive to a dedicated folder.
2. Open `docs/overview.pdf` for a high‑level introduction.
3. Choose your interest area: 
   - For HWID research → go to `hwid_analysis/`
   - For VM setup → go to `virtualization/`
   - For driver analysis → go to `driver_communication/`
4. Run scripts only in an isolated, offline environment.
5. Review logs and experiment with the provided configuration templates.
6. Refer to `FAQ.md` for common questions and troubleshooting.

## About the project

SPOOFER-EAC-BE is an educational initiative that provides structured documentation, configuration examples, and analytical tools to help security enthusiasts, game developers, and reverse engineers understand the inner workings of Easy Anti‑Cheat and BattlEye. The repository focuses on hardware identification techniques, driver communication patterns, and testing methodologies – all presented in a transparent, non‑malicious manner. No actual cheat or bypass code is included; instead, we offer knowledge and frameworks for legitimate research and learning.

## Legality

This repository provides materials solely for educational purposes. The author does not endorse or encourage any use that violates the game’s Terms of Service, software licenses, or applicable laws. All information is intended to improve understanding of security mechanisms, not to circumvent them. Users are solely responsible for how they apply the knowledge gained here.
