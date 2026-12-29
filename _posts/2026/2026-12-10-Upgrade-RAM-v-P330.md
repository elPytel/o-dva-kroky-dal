---
layout: post
title:  "Upgrade RAM v P330"
author: "Jarda"
description: Upgrade za 1540 Kč, RAM z druhé ruky na Aukru.
categories: 
    - pc
    - RAM
tags: 
    - P330
thumbnail: /assets/pc/p330/P330.avif
---


Další upgrade do mého pracovníhí počítače P330 Tiny. Vydražil jsem na Aukru 16 GB DDR4 2400 MHz modul od Crucialu. Cena byla 1540 Kč, což je asi poloviční cena proti novému modulu. Posunul jsem se tak z 24 GB RAM (8+16 GB) na 32 GB RAM (16+16 GB). Doufám, že se změna projeví při kompilaci velkých projektů a testování virtuálních strojů.

Až budu z P330 Tiny dělat domácí server, tak se mi bude hodit i více RAM pro virtualizaci a LXC kontejnery.


```bash
sudo dmidecode -t memory | grep -E "Size|Speed|Part Number|Locator"
```

```bash
Locator: ChannelA-DIMM0
    Size: 16 GB
    Bank Locator: BANK 0
    Speed: 2400 MT/s
    Part Number: CT16G4SFD824A.M16FRS
    Configured Memory Speed: 2400 MT/s
Locator: ChannelB-DIMM0
    Size: 16 GB
    Bank Locator: BANK 2
    Speed: 3200 MT/s
    Part Number: CT16G4SFRA32A.M8FF  
    Configured Memory Speed: 2400 MT/s
```

RAMky jsem otestoval pomocí `memtest86+` a všechny testy prošly bez chyb.

Nastaevní bootování do memtestu po restartu:
```bash
sudo grub-reboot memtest86+
sudo reboot
```

## Aktuální cena počítače:

| Komponenta | Cena |
| --- | --- |
| Lenovo P330 Tiny | 4 300 Kč |
| Procesor intel i7-8700 6c/12t | 2 000 Kč |
| AXAGON RVD-HI20N, DisplayPort -> HDMI 2.0 adapter, 4K/60Hz | 300 Kč |
| Intel Optane 32GB | 500 Kč |
| Intel 660P 1TB NVMe (vlastní) | 1 200 Kč |
| Crucial 16 GB DDR4 2400 MHz | 1 540 Kč |
| Crucial 16 GB DDR4 3200 MHz (vlastní) | 1 500 Kč |
| PCIe riser  | 300 Kč |
| Radeon Pro WX 4100 | 700 Kč |

Celková cena počítače: **12 340 Kč**