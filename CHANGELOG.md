# Changelog

All notable changes to the Board Taxonomies will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added
- Raspberry Pi 5 AI Kit as an SBC + AI/ML Accelerator dual-category edge case
- Worked classification example (Milk-V Duo S) walking the Decision Tree step by step
- FriendlyElec NanoPi Zero2 to eSBC examples and the cracker form factor (45 × 45 mm)
- **260-pin SODIMM ("Jetson-style") as a distinct CM/SoM connector grouping** — 69.6 × 45 mm typical module size, off-the-shelf DDR4 socket carrying a vendor-defined pinout
- Electrical compatibility warning for modules sharing a connector, covering differing supply rails, NVIDIA's MODULE_ID strap, and cross-generation pinout changes

### Changed
- **Split the SODIMM form factor into its three generations** (200-pin DDR2, 204-pin DDR3, 260-pin DDR4) — pin count, pitch and key-notch position differ, so modules are not interchangeable between them
- Corrected NVIDIA Jetson placement: the Nano/TX2 NX/Xavier NX/Orin Nano/Orin NX line uses a standard 260-pin SODIMM socket, not a custom connector. Only AGX Xavier/AGX Orin (699-pin) and TX1/TX2 (400-pin) are custom
- Moved Toradex Apalis from SODIMM to custom connectors (it uses an MXM3 edge connector)
- CM5 connector count now noted as vendor-dependent (2× or 3× 100-pin B2B) rather than fixed at three
- Normalised gumstick and cracker dimensions, which were stated three different ways across the document

### Fixed
- Removed Milk-V Oasis from SBC examples — it has never shipped (development paused indefinitely after TSMC suspended SG2380 fabrication)
- "License" → "Licence" and "toward" → "towards" in README notes and form factor sections

## [1.1.0] - 2026-02-21

### Added
- MIT Licence
- Contributing guidelines (CONTRIBUTING.md)
- Code of Conduct (CODE_OF_CONDUCT.md)
- This changelog
- CLAUDE.md AI assistant guide
- FPGA Development Board category
- AI/ML Accelerator Board category
- Classification decision tree
- Edge cases and overlapping categories section
- GitHub issue templates
- Additional board examples across all categories (based on real-world testing)

### Changed
- **Merged Compute Module (CM) and System-on-Module (SoM)** into single category "CM/SoM"
  - Organised by connector standards (CM4/CM5, SODIMM, Custom) instead of artificial market distinction
  - Acknowledges these terms are used interchangeably in the industry
  - Highlights CM4/CM5 as emerging de facto standard with broad compatibility
- Clarified eSBC display output requirements (no GPU vs. has GPU)
- Fixed form factor dimension inconsistencies (credit card size)
- Improved carrier board classification examples
- Enhanced OS classification criteria (MCU/SOC, MMU, GPU-based)
- Reorganised form factor section to note common associations while maintaining flexibility
- Added reference to 2019 cracker form factor trend origin
- Fixed broken Table of Contents links
- Updated board examples: Raspberry Pi Pico 2, BeagleV-Fire, ESP32-P4-Function-EV-Board, and many others

### Fixed
- Corrected credit card dimensions to standard 85.6 × 53.98 mm
- Corrected typo: "Libre Competer" → "Libre Computer" in SBC examples
- Removed LattePanda Alpha and BeagleBone AI-64 from eSBC examples (both have GPUs, should be classified as SBC)
- Removed conflicting Raspberry Pi Compute Module example from eSBC category
- Localised Australian English throughout all documentation

## [1.0.0] - 2025-01-14

### Added
- Initial taxonomy with five main categories:
  - Single Board Computer (SBC)
  - Compute Module (CM)
  - Embedded Single Board Computer (eSBC)
  - Embedded System Board (ESB)
  - Development/Evaluation Board
- Common form factors section
- Consumer electronics integration section
- Contributing section
- Board examples for each category

[Unreleased]: https://github.com/platima/Board-Taxonomies/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/platima/Board-Taxonomies/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/platima/Board-Taxonomies/releases/tag/v1.0.0
