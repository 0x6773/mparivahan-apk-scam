# Fake mParivahan APK — Malware Analysis

Static analysis of a malicious Android APK (`Mparivahan.apk`) circulating on WhatsApp that impersonates the official **mParivahan** app published by the Ministry of Road Transport & Highways, Government of India.

> **Verdict: Confirmed Malware — Sophisticated Android Dropper + Spyware**

---

## Background

The legitimate mParivahan app (`in.gov.mparivahan`) is an official government app for accessing vehicle registration details, driving licences, and e-challans. This fake version exploits that trust to trick Indian users into installing malware distributed through WhatsApp forward chains.

The scam begins with a WhatsApp message impersonating the "Traffic Enforcement Department", claiming a traffic violation (overspeeding) has been recorded against the recipient's vehicle and directing them to download `Mparivahan.apk` to view evidence and pay the challan:

![WhatsApp scam message distributing the fake mParivahan APK](./message.png)

---

## What This Repo Contains

```
mparivahan-apk-scam/
├── Mparivahan.apk              # The malicious APK (DO NOT INSTALL)
├── MALWARE_ANALYSIS_REPORT.md  # Full technical analysis report
├── extracted/                  # Raw unzip output (shows Zip-Slip paths)
└── extracted_clean/            # Clean extraction via Python zipfile
    ├── AndroidManifest.xml     # Binary manifest (parsed in report)
    ├── classes.dex             # Compiled Java bytecode (dropper logic)
    ├── resources.arsc          # App resources
    ├── kotlin-tooling-metadata.json
    ├── assets/
    │   ├── header.jpg          # Fake mParivahan branding image
    │   ├── yrtefh.jpg          # Secondary branding image
    │   └── nvcgehin            # AES-encrypted second-stage APK payload (5.52 MB)
    ├── lib/
    │   └── arm64-v8a/
    │       └── libhhcbcu.so    # Native library — core malware logic + string decryption
    └── META-INF/
        ├── KEY.RSA             # Self-signed certificate (CN=editor)
        ├── KEY.SF
        └── MANIFEST.MF
```

---

## Key Findings at a Glance

| Property | Value |
|---|---|
| Fake package name | `com.gura.name.desi` |
| Legitimate package | `in.gov.mparivahan` |
| Certificate | Self-signed — `CN=editor` (NOT a government cert) |
| MD5 | `0b7a0ef1e96fe4ab9d4718537fec6c90` |
| SHA-256 | `b80f301b094ece1b0fbc2d789bba3c02768093b1450f4029db6fb9dcba30c6d5` |
| Hidden payload | `assets/nvcgehin` — 5.52 MB AES-encrypted second-stage APK |

### Critical Permissions Declared
- `BIND_VPN_SERVICE` — routes **all device traffic** through an attacker server
- `REQUEST_INSTALL_PACKAGES` — silently installs additional APKs

### What It Does
1. Shows fake mParivahan UI to gain user trust
2. Establishes a VPN tunnel, intercepting all network traffic (banking, OTPs, passwords)
3. Decrypts the hidden 5.52 MB payload and silently installs it as a second APK
4. The second APK is a full-featured banking trojan targeting 23+ apps including WhatsApp, Signal, Telegram, Instagram, and all major SMS apps
5. Monitors `PACKAGE_ADDED` broadcasts to detect when the victim installs banking apps

### Obfuscation Techniques Used
- **Zip-Slip** attack in the APK archive — crafted paths (`AndroidManifest.xml/..png`, `/classes.dex/\\\\.webp`) break most automated scanners
- All class names randomized (`com.qmvxhkjp.rnbtzwlc.*`)
- Core logic in stripped ARM64 native code (`libhhcbcu.so`)
- AES-ECB + PBKDF2 encrypted payload; decryption key assembled at runtime in native code
- All file timestamps zeroed to `1981-01-01`

---

## Full Report

See [`MALWARE_ANALYSIS_REPORT.md`](./MALWARE_ANALYSIS_REPORT.md) for the complete technical breakdown covering:
- Certificate and signing analysis
- AndroidManifest deep-dive (permissions, services, receivers)
- Zip-Slip anti-analysis technique explained
- DEX string extraction (711 strings analysed)
- Native library (`libhhcbcu.so`) function table and targeted app list
- Encrypted payload analysis
- Full attack flow walkthrough
- Indicators of Compromise (IOC)
- Immediate remediation steps if installed

---

## Targeted Applications (23 apps monitored by native library)

WhatsApp · Signal · Telegram · Instagram · Facebook Messenger · Snapchat · WeChat · KakaoTalk · LINE · IMO · Viber · Skype · Zoom · Hike · Truecaller · Google Messages · Android MMS · Samsung Dialer · Android Phone · Android InCallUI · Telecom Service · Facebook Lite · Chillagram

---

## Reporting

If you encountered this APK, report it to:
- **CERT-In**: https://www.cert-in.org.in
- **National Cybercrime Portal**: https://cybercrime.gov.in

If you installed the APK: factory reset your device, change all passwords from a different device, and contact your bank immediately.

---

## Disclaimer

This repository is for **educational and defensive security research** purposes only. The APK is preserved for analysis. Do not install it on any device.
