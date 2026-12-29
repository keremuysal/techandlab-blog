---
layout: post
title: "Universelles eduroam-Zertifikat: Warum Uni-Profile scheitern und die 802.1X/RADIUS-Lösung"
date: 2026-12-29 23:40:00 +0300
author: "Kerem Uysal"
categories: [Netzwerktechnik, Open Source]
tags: [eduroam, radius, 802-1x, eap-ttls, peap, mobileconfig, wifi, open-source]
lang: de-DE
ref: evrensel-eduroam-sertifikasi
mermaid: true
description: "Warum offizielle eduroam-Zertifikate vieler Universitäten fehlschlagen, wie 802.1X/RADIUS-Roaming funktioniert und ein quelloffenes universelles eduroam-Profil für iOS, macOS und Windows."
---

> 🌐 **Sprache / Language / Dil:** [Türkçe](/posts/evrensel-eduroam-sertifikasi/) | [English](/posts/universal-eduroam-certificate-en/) | **Deutsch**
{: .prompt-info }

> ℹ️ Die in diesem Artikel vorgestellten quelloffenen eduroam-Profile sind auf **[GitHub: keremuysal/universal-eduroam-certificate](https://github.com/keremuysal/universal-eduroam-certificate)** verfügbar.
{: .prompt-info }

## Das Problem: Kein WLAN auf fremden Campussen

Fast jeder Studierende oder Forschende, der mehrere Universitäten besucht, kennt das Problem: **eduroam verweigert die Verbindung.** Manche Hochschulen stellen veraltete Zertifikatsprofile bereit, die unter aktuellen Betriebssystemen nicht mehr funktionieren, während andere ihre Profile strikt auf eine einzige Domain beschränken.

Bei der Analyse defekter Profile fiel auf, dass das `.mobileconfig`-Profil der Galatasaray-Universität nahezu überall funktionierte. Ein Blick in das XML zeigte sofort den Grund.

---

## Hinter den Kulissen: 802.1X / RADIUS-Roaming bei eduroam

Unabhängig davon, auf welchem Campus man sich befindet, wird die Authentifizierungsanfrage anhand der E-Mail-Domain über nationale und internationale eduroam-Proxys direkt an den **RADIUS-Server der Heimatuniversität** weitergeleitet.

```mermaid
flowchart LR
    A["Endgerät<br/>(user@uni-a.de)"] --> B["Gast-Campus AP<br/>(Universität B)"]
    B --> C["Nationaler / Globaler<br/>eduroam RADIUS-Proxy"]
    C --> D["RADIUS-Server der<br/>Heimatuniversität (Uni A)"]
    D -->|"EAP-TTLS / PAP<br/>oder PEAP / MSCHAPv2"| A
```

Offizielle Profile scheitern meist aus drei Gründen:
1. **Abgelaufene Root-CA:** Der RADIUS-Server wechselt das Zertifikat (z. B. von Sectigo zu HARICA über GEANT TCS), aber das Download-Profil bleibt veraltet.
2. **Strikte Domain-Bindung:** `TLSTrustedServerNames` und `OuterIdentity` sind auf eine Hochschule festgelegt.
3. **Veraltetes TLS 1.0:** Ältere Profile fixieren `TLSMaximumVersion = 1.0` und scheitern an modernen TLS-1.2/1.3-Servern.

---

## Die modernisierte Universallösung

Das analysierte Profil enthielt überhaupt kein eingebettetes X.509-Zertifikat, sondern lediglich eine saubere `EAP-TTLS / PAP`-Konfiguration ohne Domain-Sperre. Mit **[keremuysal/universal-eduroam-certificate](https://github.com/keremuysal/universal-eduroam-certificate)** wurde dieser Ansatz um **PEAP (25)** und **TLS 1.0–1.3** erweitert:

| Merkmal | Klassische Altprofile | Universelles Profil |
| --- | --- | --- |
| **EAP-Methoden** | Nur ein Protokoll | Dual-Stack: **EAP-TTLS (21) + PEAP (25)** |
| **TLS-Bereich** | Oft auf `1.0` fixiert | **TLS 1.0 – 1.3** (automatisch) |
| **Domain-Sperre** | An eine Uni gebunden | **Frei** (für alle Hochschul-Mails) |
| **Plattformen** | Meist einzelnes OS | **iOS, iPadOS, macOS, Windows 10/11** + Android-Anleitung |

---

## Schnellinstallation

### iPhone / iPad (iOS / iPadOS) & macOS
1. Alte `eduroam`-Profile entfernen (*Einstellungen > Allgemein > VPN und Geräteverwaltung*).
2. Direkt in **Safari** laden: 👉 **[eduroam-universal.mobileconfig](https://raw.githubusercontent.com/keremuysal/universal-eduroam-certificate/main/profiles/apple/eduroam-universal.mobileconfig)**
3. Profil installieren, mit der eigenen Uni-E-Mail verbinden und beim ersten Mal **Vertrauen** wählen.

### Windows 10 / 11
`profiles/windows/install-windows.bat` ausführen oder per PowerShell importieren:

```powershell
# Die meisten europäischen & türkischen Universitäten (EAP-TTLS / PAP):
netsh wlan add profile filename="eduroam-ttls-pap.xml"

# Microsoft-AD-/NPS-Universitäten (PEAP / MSCHAPv2):
netsh wlan add profile filename="eduroam-peap.xml"
```

---

## Kompatibilität & Sicherheitshinweis

- **Kompatibilität (~90–95 %):** Funktioniert bei allen Hochschulen mit Benutzername/Passwort (`EAP-TTLS/PAP`, `EAP-TTLS/MSCHAPv2`, `PEAP/MSCHAPv2`) sowie **weltweit auf jedem eduroam-Campus** im Roaming. Ausnahme (~5–10 %) sind Heimatkonten von Universitäten, die zwingend persönliche Client-Zertifikate (`EAP-TLS` / `.p12`) vorschreiben.
- **Sicherheit:** Da kein fester Servername hinterlegt ist, sollte beim erstmaligen Verbinden visuell geprüft werden, ob der angezeigte Zertifikatsname zur eigenen Heimatuniversität gehört, bevor man auf **Vertrauen** tippt.
{: .prompt-tip }
