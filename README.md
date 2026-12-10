# Bosch-VAG-Pops-Bangs-CMD
<div align="center">

# 🔥 Bosch VAG Pops & Bangs CMD

**Signature-based calibration utility for Bosch ME7.5, MED9.1 and MED17.5 ECUs.**

![Version](https://img.shields.io/badge/Version-1.2-2563eb?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-supported-475569?style=flat-square&logo=linux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-supported-475569?style=flat-square)
![Offline](https://img.shields.io/badge/Operation-Offline-16a34a?style=flat-square)

**ME7.5 · 1.8T 20V | MED9.1 / MED17.5 · 2.0 TFSI**

</div>

A command-line application for applying selectable **Pops & Bangs** calibration profiles to supported Bosch petrol ECU firmware. The tool detects the ECU family, searches the BIN for supported calibration signatures, and creates a separate modified file together with a detailed modification log.

The original firmware is never overwritten. No internet connection or third-party Python packages are required.

---

## ✨ Features

- ✅ Automatic ECU family detection and manual ECU selection
- ✅ Signature-based calibration detection
- ✅ Bosch ME7.5, MED9.1 and MED17.5 support for compatible firmware
- ✅ MED9.1 manual and DSG calibration variants
- ✅ MED17.5 Type 1 and Type 2 detection
- ✅ Three intensity profiles: 🟢 LOW, 🟡 MEDIUM and 🔴 HARD
- ✅ A/C-based activation strategy for MED ECUs
- ✅ ECU identification and signature analysis before patching
- ✅ Read-only detection mode and optional strict signature checking
- ✅ Separate output BIN and detailed modification log with original and new bytes
- ✅ Offline operation on Linux and Windows
- ✅ Python standard library only

---

## 🚗 Supported ECUs

| ECU family | Engine | Supported variants | Activation strategy | Reference BIN size |
| :--- | :--- | :--- | :--- | ---: |
| **Bosch ME7.5** | 1.8T 20V | Supported ME7.5 signatures | Standard or clutch-only, depending on detected variant | 1 MB |
| **Bosch MED9.1** | 2.0 TFSI | MANU / DSG | A/C ON only* | 2 MB |
| **Bosch MED17.5** | 2.0 TFSI | Type 1 / Type 2 | A/C ON only* | Firmware-dependent |

> [!IMPORTANT]
> **MED9.1 and MED17.5:** The intended activation strategy is Pops & Bangs with the air conditioning switched **ON**. Switching A/C off is intended to deactivate the effect. The A/C-related calibration has been identified in a reference MED9.1 DSG file; actual activation and deactivation on a vehicle remain unverified. MED17.5 requires further calibration verification.

Support depends on the firmware signatures, not just the engine output or ECU family name. MED9.1 2.5 TFSI is not supported. The listed BIN sizes for ME7.5 and MED9.1 are reference test sizes, not a guarantee of compatibility for every file of that size.

---

## 🔥 Pops & Bangs Profiles

The three profiles set different minimum ignition-angle calibration values. The MED9.1 strategy uses two groups of ignition map cells, each with its own value. Supporting calibration writes are unchanged between profiles on the verified ME7.5 and MED9.1 DSG reference files.

| Profile | ME7.5 | MED9.1 — group 1 | MED9.1 — group 2 | Intended intensity |
| :--- | ---: | ---: | ---: | :--- |
| 🟢 **LOW** | −15.75° | −15.75° | −23.25° | Mild |
| 🟡 **MEDIUM** | −21.75° | −16.50° | −27.00° | Intermediate |
| 🔴 **HARD** | −30.00° | −20.25° | −31.50° | Most aggressive preset |

<p align="center"><img src="assets/profiles.svg" alt="Comparison of minimum ignition-angle calibration values for the three profiles" width="920"></p>

The ME7.5 and MED9.1 ignition values use signed 8-bit data with a factor of **0.75° per unit**. These are calibration limits in degrees of crankshaft angle (°CA), not a measured ignition angle, a fixed retard relative to stock, or a guarantee of exhaust sound intensity.

### MED17.5 profile data

| Profile | Raw HEX | Signed value | Angular value if factor = 0.75° |
| :--- | :---: | ---: | ---: |
| 🟢 LOW | `E8` | −24 | −18.00°* |
| 🟡 MEDIUM | `DE` | −34 | −25.50°* |
| 🔴 HARD | `D0` | −48 | −36.00°* |

\* **Provisional:** MED17.5 raw profile values are confirmed in the application, but map identities, scaling and vehicle behavior have not been independently verified with a matching calibration definition. Do not treat the angular values as confirmed.

---

## 🗺️ Modified Calibration — Bosch ME7.5

The following calibration changes were identified on a reference 1 MB ME7.5 firmware (SW 360128).

| Parameter | Description | Modification |
| :--- | :--- | :--- |
| **CWSAWE** | Overrun fuel-cut strategy coding word | `00` → `01` on the reference file |
| **KFZWMN** | Minimum ignition-angle map | Selected cells set to the chosen profile |

### 📍 KFZWMN — Minimum Ignition Angle

This calibration sets the lower ignition-angle limit. The patch changes selected cells rather than replacing the entire map.

| Profile | Raw HEX | Signed value | Minimum ignition angle |
| :--- | :---: | ---: | ---: |
| 🟢 LOW | `EB` | −21 | −15.75° |
| 🟡 MEDIUM | `E3` | −29 | −21.75° |
| 🔴 HARD | `D8` | −40 | −30.00° |

<p align="center"><img src="assets/me75-kfzwmn.svg" alt="Actual changed cells of ME7.5 KFZWMN for the medium profile" width="920"></p>

Reference map: **16 RPM points × 12 load points**, signed 8-bit. The MEDIUM example changes 16 ignition-map cells. The figure uses load-axis indices rather than unverified physical load values.

### 📍 CWSAWE — Overrun Fuel-Cut Strategy

The coding word is changed from `00` to `01` where the corresponding signature is detected. Some supported ME7.5 variants may use a clutch-dependent strategy without this write. The exact bit-level behavior and in-vehicle activation must be verified for the target software.

The verified ME7.5 reference example changes **17 bytes** in total. KFNWEGM, KFTVSA and KFTVSAKAT are not modified in this reference example.

---

## 🗺️ Modified Calibration — Bosch MED9.1

The following nine calibration objects were identified by comparing stock and modified **D915A_41W200** firmware against its matching A2L definition. All **267 changed bytes** in the reference MEDIUM DSG output are accounted for.

### Modified maps and parameters

| Calibration | Function | Changed bytes* |
| :--- | :--- | ---: |
| **DNWEK** | A/C-dependent RPM delta for fuel resumption | 1 |
| **AZSTLU** | Extension of misfire-detection masking request during engine start | 1 |
| **KFTVSA** | Delay before overrun fuel cut | 25 |
| **KFZWMN** | Minimum ignition angle | 42 |
| **KFZWMNGS_0_A** | Minimum ignition angle during transmission intervention, variant 0 | 42 |
| **KFZWMNGS_1_A** | Minimum ignition angle during transmission intervention, variant 1 | 42 |
| **KFZWMNKH** | Minimum ignition angle during catalyst heating | 42 |
| **KFZWMNLB** | Minimum ignition angle with active charge motion | 30 |
| **KFZWMS** | Latest permissible continuous ignition angle | 42 |
| **Total** | | **267** |

\* Counts refer to actual differences in the reference MEDIUM output, not the total number of bytes written. Different original values can produce different counts. Manual and other firmware variants may use a different set of calibration objects and require independent verification.

### 📍 Ignition-angle maps

The six identified ignition maps share an 18 RPM × 12 relative-cylinder-charge structure with signed 8-bit data and a factor of 0.75°CA per unit. The selected low-load regions receive one of two profile-specific ignition-angle values. The application does not replace the full maps.

| Profile | Group 1 — RAW / angle | Group 2 — RAW / angle |
| :--- | :--- | :--- |
| 🟢 LOW | `EB` / −15.75° | `E1` / −23.25° |
| 🟡 MEDIUM | `EA` / −16.50° | `DC` / −27.00° |
| 🔴 HARD | `E5` / −20.25° | `D6` / −31.50° |

<p align="center"><img src="assets/med91-kfzwmn.svg" alt="Actual changed cells of MED9.1 KFZWMN with RPM and cylinder-charge axes" width="920"></p>

The graphic shows the primary KFZWMN map only; the other five ignition maps have their own modified cell patterns.

### 📍 DNWEK — A/C-Dependent Fuel Resumption

DNWEK defines an engine-speed delta used in the fuel-resumption strategy when A/C is active. The reference calibration changes from **160 RPM to 8000 RPM** (`04` → `C8`, factor 40 RPM). This is an RPM **delta**, not an absolute rev limiter. Its presence provides evidence for the intended A/C-based activation strategy, but does not by itself prove the full activation behavior.

### 📍 KFTVSA — Overrun Fuel-Cut Delay

The reference map contains 5 coolant-temperature points × 8 engine-speed points. With a factor of 0.01 seconds per unit, its original entries are either 0.80 s or 0.00 s. The patch sets all 40 entries to zero; 25 entries differ from the original.

<p align="center"><img src="assets/med91-kftvsa.svg" alt="Stock versus patched KFTVSA map using coolant temperature and RPM axes" width="920"></p>

### 📍 AZSTLU — Start-Phase Diagnostic Masking

AZSTLU extends the masking request for misfire detection during engine start, expressed in ignition events. The reference patch changes its value from **4 to 200 ignition events** (`04` → `C8`). This is a diagnostic-related change; it is not evidence that all misfire monitoring is disabled. Its impact on fault detection requires independent assessment before any vehicle use.

> [!CAUTION]
> The reference MED9.1 changes include ignition limits used during transmission intervention and catalyst heating, as well as a diagnostic masking parameter. These changes are not necessarily confined to an audible overrun event. Review their effect on torque coordination, engine diagnostics, emissions and component protection before considering any use outside offline analysis.

### Reference offsets — D915A_41W200 only

| Calibration | File offset |
| :--- | :--- |
| DNWEK | `0x1C5463` |
| AZSTLU | `0x1C92B1` |
| KFTVSA | `0x1D0AE0` |
| KFZWMN | `0x1D6EFE` |
| KFZWMNGS_0_A | `0x1D6FD6` |
| KFZWMNGS_1_A | `0x1D70AE` |
| KFZWMNKH | `0x1D7186` |
| KFZWMNLB | `0x1D725E` |
| KFZWMS | `0x1D740E` |

These are documentation of one verified firmware, not universal ECU addresses. KFZWMNST, CWSAWE, DNWEOFF and KFNWEGM were not modified in this reference MEDIUM comparison.

---

## 🚀 Usage

### Requirements

- Python 3.9 or newer
- Linux or Windows
- An original BIN with supported calibration signatures

No additional packages or online services are required.

### Interactive mode

```bash
python3 PopsAndBangs_CMD_V1_2.py input.bin
```

On Windows:

```powershell
python PopsAndBangs_CMD_V1_2.py input.bin
```

Select the ECU family (or automatic detection), review the ECU information and signature analysis, and select LOW, MEDIUM or HARD.

### Automatic mode

```bash
python3 PopsAndBangs_CMD_V1_2.py input.bin --ecu auto --profile medium
```

### Read-only detection

```bash
python3 PopsAndBangs_CMD_V1_2.py input.bin --ecu auto --detect --strict-signatures
```

Detection mode checks the supported signatures and profile write ranges without producing a modified BIN. Strict mode rejects ambiguous signatures rather than using the first match. A successful preflight is not a guarantee of safe or correct vehicle operation.

| Option | Description |
| :--- | :--- |
| `--ecu auto` | Automatically identify ECU family |
| `--ecu me75`, `med91`, `med175` | Select ECU family explicitly |
| `--profile low`, `medium`, `hard` | Select intensity (`high` is an alias for `hard`) |
| `--detect` | Analyze without creating a modified BIN |
| `--strict-signatures` | Reject multiple signature matches |
| `--output FILE` | Specify a new output file |
| `--no-color` | Disable terminal colors |
| `--help` | Display all options |

### 📁 Output files

```text
Input:   input.bin
Output:  input_POPS_BANGS_MEDIUM.bin
Log:     input_POPS_BANGS_MEDIUM.bin.log.txt
```

The input is preserved. Existing output files are not overwritten.

---

## 📄 Modification Log

Every completed patch produces a text log containing ECU family and variant, selected profile, SHA-256 hashes, number of write operations, changed-byte count and checksum status. Each write includes the file offset, internal signature label, original bytes and replacement bytes.

Example excerpt from a reference MED9.1 DSG MEDIUM run (format shortened for readability):

```text
ECU: Bosch MED9.1 | 2.0 TFSI
Variant: dsg
Profile: MEDIUM
Write operations: 83
Changed bytes: 267
Checksum: NOT CORRECTED

OFFSET       LABEL      ORI       MOD
0x001C5463   Label3+0   04        C8
0x001C92B1   Label11+0  04        C8
0x001D6F30   Label12+48 EF E5 E4  EA EA EA
...
```

The log uses internal labels rather than guaranteed Bosch map names; the calibration tables above document the independently identified reference mappings.

---

## 🧪 Verification Status

| ECU / variant | Offline profile checks | Calibration identification | Vehicle validation |
| :--- | :--- | :--- | :--- |
| ME7.5 (SW 360128) | LOW / MEDIUM / HARD | CWSAWE, KFZWMN | Pending |
| MED9.1 DSG (D915A_41W200) | LOW / MEDIUM / HARD | All 267 MEDIUM differences identified | Pending |
| MED9.1 DSG (SW 387570) | LOW / MEDIUM / HARD | Exact map mapping not independently confirmed | Pending |
| MED9.1 MANU | Pending | Pending | Pending |
| MED17.5 Type 1 / Type 2 | Pending | Pending | Pending |

The current version reproduced the existing MEDIUM test outputs byte for byte on the three listed reference BINs. The LOW and HARD profiles were also generated offline for these files. These checks do not establish compatibility with every software version or safe operation in a vehicle.

---

## ⚠️ Checksum and Safety

**This application does NOT correct ECU checksums.** A modified BIN must not be flashed as-is. Any further evaluation requires an appropriate checksum utility for the exact ECU family and independent verification of calibration integrity and compatibility.

Pops & Bangs can raise exhaust temperatures and damage catalytic converters, turbochargers, exhaust valves and exhaust components. Calibration changes can also affect emissions, noise compliance, diagnostics and transmission behavior. Use only in a lawful, controlled research environment. Never assume that a preset is safe for a particular engine or drivetrain.

---

## 🛡️ Disclaimer

This software is intended for educational, research and development purposes. It is provided without a guarantee of suitability or error-free operation. Always retain an untouched backup of the original firmware. Users are responsible for independent validation and compliance with applicable laws and regulations.

---

## 🤝 Contributing

Contributions and feedback are welcome:

- 🐞 Report detection or compatibility issues.
- 💡 Suggest usability improvements.
- 🔧 Submit improvements through pull requests.
- 📋 Include ECU family, HW/SW identifiers, BIN size and the modification log when reporting an issue. Only share firmware or definitions you have permission to distribute.

---

## 📜 Credits and Licensing

**CMD application and documentation:** LDRXN (2026)  
**Calibration algorithm credit:** Cedre13

Distribution and modification rights are subject to the applicable copyright notices and licenses. No additional license grant is implied by this README.

---

<h2 align="center">❤️ Want to say thank you?</h2>

<p align="center">
If this project helped you and you would like to show your appreciation,<br>
<strong>there is no need to support me financially.</strong>
</p>

<p align="center">
Instead, if you are willing and able, please consider supporting organizations<br>
that help children and people fighting serious illnesses.
</p>

<table align="center">
<tr>
<td align="center">
<a href="https://www.siepomaga.pl/">
<img src="https://img.shields.io/badge/SUPPORT-SIEPOMAGA.PL-ff4f81?style=for-the-badge" alt="Support Siepomaga.pl">
</a>
</td>
<td align="center">
<a href="https://cancerfighters.pl/">
<img src="https://img.shields.io/badge/SUPPORT-CANCER%20FIGHTERS-e30613?style=for-the-badge" alt="Support Cancer Fighters">
</a>
</td>
</tr>
</table>

<p align="center">
<strong>Thank you for using my project. ❤️</strong><br><br>
If it helped you, consider helping someone who truly needs it.<br>
Even a small contribution can make a meaningful difference.
</p>
