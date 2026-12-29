---
layout: post
title: "Evrensel eduroam Sertifikası: Üniversitelerin Profilleri Neden Çalışmıyor ve 802.1X/RADIUS Çözümü"
date: 2026-12-29 23:40:00 +0300
author: "Kerem Uysal"
categories: [Ağ Teknolojileri, Açık Kaynak]
tags: [eduroam, radius, 802-1x, eap-ttls, peap, mobileconfig, wifi, open-source]
lang: tr-TR
ref: evrensel-eduroam-sertifikasi
mermaid: true
description: "Üniversitelerin eduroam sertifikaları neden bozulur veya tek okula kilitlenir? 802.1X/RADIUS protokol analizi ve iOS, macOS, Windows için tüm üniversitelerde çalışan açık kaynaklı evrensel eduroam profili."
---

> 🌐 **Dil / Language / Sprache:** **Türkçe** | [English](/posts/universal-eduroam-certificate-en/) | [Deutsch](/posts/universelles-eduroam-zertifikat-de/)
{: .prompt-info }

> ℹ️ Bu yazıda incelenen ve açık kaynak olarak yayınlanan evrensel eduroam profillerine **[GitHub: keremuysal/universal-eduroam-certificate](https://github.com/keremuysal/universal-eduroam-certificate)** adresinden ulaşabilirsiniz.
{: .prompt-info }

## Problem: Kampüslerde Bitmeyen eduroam Çilesi

Farklı üniversitelerin kampüslerinde çalışan, staj yapan veya akademik etkinliklere katılan neredeyse her öğrencinin ortak bir sorunu vardır: **eduroam'a bağlanamamak.** Kimi üniversitenin resmi sitesinde paylaştığı sertifika dosyası güncel işletim sistemlerinde hiç çalışmaz; kimi üniversitenin profili ise yalnızca kendi e-posta uzantısına kilitlidir ve misafir kampüslerde başka bir üniversite hesabıyla bağlanmaya izin vermez.

Uzun süre farklı kampüslerde (BTÜ, Koç vb.) bu problemle karşılaştıktan sonra ilginç bir durum fark ettim: Galatasaray Üniversitesi'nin yayınladığı `eduroam.mobileconfig` dosyası neredeyse tüm üniversitelerde ve farklı kurumsal maillerle sorunsuz çalışıyordu. Peki ama teknik olarak *neden?*

---

## Perde Arkası: eduroam ve 802.1X / RADIUS Mimarisi

Hangi üniversitenin kampüsünde olursanız olun, `eduroam` ağına bağlanırken girdiğiniz e-posta uzantısı (`@btu.edu.tr`, `@ku.edu.tr` vb.) yerel kablosuz erişim noktası tarafından ULAKBİM ve uluslararası eduroam federasyonu üzerinden **kendi üniversitenizin RADIUS sunucusuna** yönlendirilir.

```mermaid
flowchart LR
    A["Öğrenci Cihazı<br/>(user@uni-a.edu.tr)"] --> B["Misafir Kampüs AP<br/>(Üniversite B)"]
    B --> C["ULAKBİM / eduroam<br/>RADIUS Proxy"]
    C --> D["Kendi Üniversitenizin<br/>RADIUS Sunucusu (Üni A)"]
    D -->|"EAP-TTLS / PAP<br/>veya PEAP / MSCHAPv2"| A
```

Birçok üniversitenin resmi kurulum profilleri şu üç sebepten biri yüzünden bozulur:
1. **Süresi dolmuş veya eski Kök CA sertifikası:** Üniversite RADIUS sunucusunun sertifikasını yeniler (ör. GEANT TCS üzerinden Sectigo'dan HARICA'ya geçiş), ancak indirme sayfasındaki `.mobileconfig` dosyası eski kalır.
2. **Sıkı alan adı ve dış kimlik kilidi:** Profilde `TLSTrustedServerNames` ve `OuterIdentity` yalnızca o üniversiteye (ör. `*.ku.edu.tr`) kilitlenmiştir; başka bir okulun mailiyle giriş yapıldığında cihaz bağlantıyı anında keser.
3. **Eski TLS sürümü sınırı:** Eski profillerde `TLSMaximumVersion = 1.0` sabitlenmiştir; bu da yalnızca TLS 1.2/1.3 kabul eden modern sunucularda veya güncel iOS/macOS sürümlerinde bağlantıyı bozar.

---

## GSÜ Profilinin XML Analizi ve Modernizasyonu

`eduroam.gsu.edu.tr` üzerinden indirilen `.mobileconfig` dosyasını incelediğimizde sürpriz bir gerçekle karşılaştık: Dosyanın içinde **aslında hiçbir X.509 sertifikası yoktu.** Yalnızca alan adı ve dış kimlik kilidi içermeyen 40 satırlık yalın bir `EAP-TTLS / PAP` profiliydi. Ancak 2018'den kalma olduğu için `TLSMaximumVersion = 1.0` ile sınırlıydı ve Microsoft AD/NPS tabanlı üniversitelerin kullandığı **PEAP (25)** protokolünü desteklemiyordu.

Bu eksikleri gidererek **[keremuysal/universal-eduroam-certificate](https://github.com/keremuysal/universal-eduroam-certificate)** reposunu hazırladık:

| Özellik | Klasik Eski Profiller | Evrensel Profil |
| --- | --- | --- |
| **EAP Protokolleri** | Tek protokol (yalnızca TTLS veya PEAP) | Çift protokol: **EAP-TTLS (21) + PEAP (25)** |
| **TLS Sürüm Aralığı** | Çoğunlukla `1.0` sabit | **TLS 1.0 – 1.3** (otomatik müzakere) |
| **Üniversite / Mail Kilidi** | Tek kuruma kilitli | **Kilitsiz** (tüm kurumsal maillerle uyumlu) |
| **Platform Desteği** | Genellikle tek OS | **iOS, iPadOS, macOS, Windows 10/11** + Android rehberi |

---

## Hızlı Kurulum

### iPhone / iPad (iOS / iPadOS) & macOS
1. Varsa eski `eduroam` profillerini silin (*Ayarlar > Genel > VPN ve Aygıt Yönetimi*).
2. **Safari** ile doğrudan indirin: 👉 **[eduroam-universal.mobileconfig](https://raw.githubusercontent.com/keremuysal/universal-eduroam-certificate/main/profiles/apple/eduroam-universal.mobileconfig)**
3. *Ayarlar > Profil İndirildi* bölümünden **Yükle** deyin.
4. Wi-Fi listesinden `eduroam` ağına bağlanıp kendi üniversite e-postanızı ve şifrenizi girin; ilk bağlantıda **Güven (Trust)** deyin.

### Windows 10 / 11
Repodaki `profiles/windows/` klasöründen `install-windows.bat` dosyasını çalıştırabilir veya PowerShell üzerinden ekleyebilirsiniz:

```powershell
# Türkiye ve Avrupa'daki çoğu üniversite (EAP-TTLS / PAP):
netsh wlan add profile filename="eduroam-ttls-pap.xml"

# Microsoft AD / NPS kullanan üniversiteler (PEAP / MSCHAPv2):
netsh wlan add profile filename="eduroam-peap.xml"
```

### Android (Profil Gerekmez)
`eduroam` ağına dokunup **EAP yöntemi:** `TTLS` *(çalışmazsa `PEAP`)*, **Aşama 2:** `PAP` *(PEAP için `MSCHAPV2`)*, **CA sertifikası:** `Sistem sertifikalarını kullan`, **Alan adı:** kendi üniversitenizin alan adı (ör. `btu.edu.tr`), **Kimlik:** tam üniversite e-postanız şeklinde ayarlayın.

---

## Uyumluluk ve Güvenlik Notu

- **Uyumluluk (~%90–95):** Kullanıcı adı + şifre ile giriş kabul eden tüm üniversitelerde (`EAP-TTLS/PAP`, `EAP-TTLS/MSCHAPv2`, `PEAP/MSCHAPv2`) ve **dünyadaki tüm eduroam kampüslerinde** çalışır. Yalnızca şifreyle girişi tamamen kapatıp kişiye özel istemci sertifikası (`EAP-TLS` / `.p12`) isteyen nadir üniversitelerin kendi hesapları istisnadır.
- **Güvenlik:** Profilde sabit bir sunucu alan adı kilidi (`TLSTrustedServerNames`) olmadığı için, ilk bağlantıda karşınıza çıkan sertifika uyarısında sunucu adının kendi üniversitenize ait olduğunu (ör. `radius.universite.edu.tr`) gözle doğrulayıp **Güven** demeniz önerilir.
{: .prompt-tip }
