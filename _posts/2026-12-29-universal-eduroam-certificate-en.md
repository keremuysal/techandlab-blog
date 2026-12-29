---
layout: post
title: "Universal eduroam Certificate: Why University Profiles Break and the 802.1X/RADIUS Fix"
date: 2026-12-29 23:40:00 +0300
author: "Kerem Uysal"
categories: [Networking, Open Source]
tags: [eduroam, radius, 802-1x, eap-ttls, peap, mobileconfig, wifi, open-source]
lang: en
ref: evrensel-eduroam-sertifikasi
mermaid: true
description: "Why official university eduroam profiles fail or lock you to one domain, how 802.1X/RADIUS roaming works under the hood, and an open-source universal eduroam profile for iOS, macOS, and Windows."
---

> 🌐 **Language / Dil / Sprache:** [Türkçe](/posts/evrensel-eduroam-sertifikasi/) | **English** | [Deutsch](/posts/universelles-eduroam-zertifikat-de/)
{: .prompt-info }

> ℹ️ The open-source universal eduroam profiles covered in this article are available on **[GitHub: keremuysal/universal-eduroam-certificate](https://github.com/keremuysal/universal-eduroam-certificate)**.
{: .prompt-info }

## The Problem: Campus Wi-Fi Lockouts

Nearly every student or researcher who visits multiple universities has faced the same headache: **eduroam refusing to connect.** Some institutions host outdated certificates that silently break on modern OS releases, while others pin their configuration profile strictly to their own domain, rejecting credentials from any other university.

While troubleshooting broken profiles across Turkish campuses, I noticed something curious: Galatasaray University's `eduroam.mobileconfig` worked on virtually every campus and with every institutional email. Inspecting its raw XML revealed why.

---

## Under the Hood: How eduroam 802.1X / RADIUS Roaming Works

Regardless of which campus you are visiting, your email realm (e.g., `@university.edu`) routes your authentication request through national and international eduroam proxies back to **your home university's RADIUS server**.

```mermaid
flowchart LR
    A["Student Device<br/>(user@uni-a.edu)"] --> B["Visited Campus AP<br/>(University B)"]
    B --> C["National / Global<br/>eduroam RADIUS Proxy"]
    C --> D["Home University<br/>RADIUS Server (Uni A)"]
    D -->|"EAP-TTLS / PAP<br/>or PEAP / MSCHAPv2"| A
```

Official university installers typically fail for three reasons:
1. **Expired or mismatched Root CA:** The university rotates its RADIUS certificate (e.g., migrating from Sectigo to HARICA under GEANT TCS) without updating its downloadable profile.
2. **Strict domain & outer identity pinning:** `TLSTrustedServerNames` and `OuterIdentity` are locked to one university, breaking login with any other institutional email.
3. **Hardcoded legacy TLS 1.0:** Older profiles pin `TLSMaximumVersion = 1.0`, failing against modern TLS 1.2/1.3-only RADIUS servers.

---

## Modernizing the Universal Profile

Galatasaray University's 2018 `.mobileconfig` contained **no X.509 certificate at all**—just a clean 40-line `EAP-TTLS / PAP` Wi-Fi payload with no domain lock. However, it was pinned to TLS 1.0 and lacked **PEAP (25)** support for Microsoft Active Directory / NPS universities.

We modernized this approach into **[keremuysal/universal-eduroam-certificate](https://github.com/keremuysal/universal-eduroam-certificate)**:

| Feature | Typical Legacy Profile | Universal Profile |
| --- | --- | --- |
| **EAP Methods** | Single method (TTLS or PEAP only) | Dual-stack: **EAP-TTLS (21) + PEAP (25)** |
| **TLS Version Range** | Often pinned to `1.0` | **TLS 1.0 – 1.3** (auto-negotiated) |
| **Domain / Email Lock** | Locked to one institution | **Unlocked** (any institutional email) |
| **Platforms** | Usually single OS | **iOS, iPadOS, macOS, Windows 10/11** + Android guide |

---

## Quick Setup

### iPhone / iPad (iOS / iPadOS) & macOS
1. Delete any old `eduroam` profiles (*Settings > General > VPN & Device Management*).
2. Download directly in **Safari**: 👉 **[eduroam-universal.mobileconfig](https://raw.githubusercontent.com/keremuysal/universal-eduroam-certificate/main/profiles/apple/eduroam-universal.mobileconfig)**
3. Install from *Settings > Profile Downloaded*, connect to `eduroam` with your university email & password, and tap **Trust** on first connection.

### Windows 10 / 11
Run `profiles/windows/install-windows.bat` from the repository or import directly via PowerShell:

```powershell
# Most European & Turkish universities (EAP-TTLS / PAP):
netsh wlan add profile filename="eduroam-ttls-pap.xml"

# Microsoft AD / NPS universities (PEAP / MSCHAPv2):
netsh wlan add profile filename="eduroam-peap.xml"
```

---

## Compatibility & Security Note

- **Compatibility (~90–95%):** Works with all universities using username/password authentication (`EAP-TTLS/PAP`, `EAP-TTLS/MSCHAPv2`, `PEAP/MSCHAPv2`) and on **every eduroam campus worldwide** when roaming. The rare exception (~5–10%) is home accounts at institutions that disable passwords completely and require per-user `EAP-TLS` (`.p12`) client certificates.
- **Security:** Because no server hostname is pinned in advance, visually confirm that the RADIUS certificate hostname shown on first connection belongs to your home university before tapping **Trust**.
{: .prompt-tip }
