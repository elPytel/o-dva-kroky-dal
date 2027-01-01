---
layout: post
title:  "Streamování her s upscalingem"
author: "Jarda"
description: Render na GTX 1070 Ti, stream na P330 Tiny a upscaling na Radeonu WX 4100
categories: 
    - pc
    - GPU
    - NVIDIA
    - AMD
tags: 
    - Bazzite
    - Sunshine
    - Moonlight
    - FSR
    - Lossless Scaling
---

> Tohle je zatím jen návrh, nic z toho nemám vyzkoušené.

Nápad: GTX 1070 Ti ve virtuálním Bazzitu hru vyrenderuje v nižším rozlišení, obraz se pošle po síti na P330 Tiny a tam ho Radeon Pro WX 4100 zvětší. Mezi počítači tak teče jen komprimované video.

## Sestava

| Role | Hardware | Software |
| --- | --- | --- |
| Server | Zalman, i5-7600K, GTX 1070 Ti (passthrough do VM) | Proxmox, Bazzite, Sunshine |
| Klient | P330 Tiny, i7-8700, WX 4100 | Moonlight, gamescope |

## 1. Základ: obyčejný stream

1. V Bazzitu zprovoznit **Sunshine**.
2. Na P330 nainstalovat **Moonlight** a **gamescope**:

```bash
flatpak install flathub com.moonlight_stream.Moonlight
```

3. Spárovat a zkusit nativní FHD po kabelu. Kodek **HEVC** (1070 Ti ho kóduje, WX 4100 dekóduje, AV1 neumí ani jedna).

Pokud to běží dobře, není co řešit.

## 2. Upscaling na klientovi

Hru i stream nastavit na 720p (nebo 900p) a na P330 zvětšit přes FSR:

```bash
gamescope -w 1280 -h 720 -W 1920 -H 1080 -F fsr -f -- flatpak run com.moonlight_stream.Moonlight
```

## 3. Generování snímků

Lossless Scaling mám koupený, na Linuxu se používá přes [lsfg-vk](https://lsfg-vk.dev/).

**Varianta A (zkusit dřív): na serveru, na 1070 Ti**

- profil 2×, zapnout Performance mode,
- omezit FPS hry na polovinu cílové frekvence,
- klient i televize musí vyšší frekvenci zvládnout.

**Varianta B (experiment): na klientovi, na WX 4100**

- generuje se z komprimovaného obrazu, takže čekat víc artefaktů,
- není ověřené, že se lsfg-vk na Moonlight napojí,
- karta s limitem 35 W na to nemusí stačit.

## Co změřit

| Nastavení | FPS | Odezva | Obraz | Teplota WX 4100 |
| --- | --- | --- | --- | --- |
| FHD nativně | | | | |
| 720p + FSR | | | | |
| 900p + FSR | | | | |
| framegen na serveru | | | | |
| framegen na klientovi | | | | |

FPS a odezvu ukáže statistika v Moonlightu (`Ctrl+Alt+Shift+S`). Teplotu karty příkaz `sensors`.
