---
layout: post
title:  "Výběr klece na disky do 5,25\" pozic"
author: "Jarda"
description: Výběr hot-swap klece na 3,5" disky do 5,25" pozic se zadním větrákem a podporou SAS
categories: 
    - Homelab
    - storage
tags: 
    - HDD
    - SAS
    - ZFS
thumbnail: /assets/Proxmox_logo.png
---

Po tom, co mi [začal odcházet jeden disk]({% post_url 2026/2026-12-28-Odchází-disk %}), hledám pro disky lepší místo. V mém serveru se hodně hřejí a skříň Zalman má volné 5,25" pozice.

Chci klec (backplane) pro ideálně 3 až 4 disky 3,5" za rozumnou cenu, se slušným větrákem vzadu. Do budoucna plánuji SAS řadič, takže klec musí zvládnout SATA i SAS.

- [Kolik mám místa](#kolik-mám-místa)
- [Chieftec CBP-3141SAS](#chieftec-cbp-3141sas)
- [Chieftec CBP-2131SAS](#chieftec-cbp-2131sas)
- [Srovnání](#srovnání)
- [Další možnosti](#další-možnosti)
- [SAS řadič](#sas-řadič)
- [Pár slov závěrem](#pár-slov-závěrem)
  - [Zdroje:](#zdroje)

# Kolik mám místa

Než něco objednám, musím skříň přeměřit. Recenze Zalman Z3 Plus uvádí jen **dvě pozice 5,25"** a pod nimi jednu 3,5". Moje skříň ale vypadá uvnitř trochu jinak.

{: .warning}
> Klec 4 disky do 3 pozic potřebuje souvislý otvor alespoň 126 mm na výšku. Hloubka klece je 202 mm a za ní je potřeba místo na kabely. Vadit můžou i plechové výstupky mezi pozicemi.

# Chieftec CBP-3141SAS

Hliníková klec pro čtyři disky se zamykatelnými šuplíky a výměnou za chodu (hot-swap). Má LED pro poruchu větráku a přehřátí.

| Parametr | hodnota |
| --- | --- |
| Cena | 2 588 až 2 991 Kč |
| Disky | 4× 3,5" nebo 2,5" |
| Pozice | 3× 5,25" |
| Rozměry (H×Š×V) | 202 × 146 × 126 mm |
| Větrák | 80 mm |
| Rozhraní | SATA I/II/III, SAS, do 6 Gb/s |
| Konektory | 4× SATA data, 2× SATA napájení |
| V balení | 4× SATA kabel 60 cm, šroubky |
| Záruka | 24 měsíců |

# Chieftec CBP-2131SAS

Menší sourozenec pro tři disky. Vejde se i do skříně, která má jen dvě 5,25" pozice.

| Parametr | hodnota |
| --- | --- |
| Cena | 1 907 až 2 391 Kč |
| Disky | 3× 3,5" nebo 2,5" |
| Pozice | 2× 5,25" |
| Větrák | 70 mm |
| Rozhraní | SATA I/II/III, SAS I/II |

# Srovnání

| Parametr | CBP-3141SAS | CBP-2131SAS |
| --- | --- | --- |
| Disky | 4 | 3 |
| Pozice 5,25" | 3 | 2 |
| Větrák | 80 mm | 70 mm |
| Cena od | 2 588 Kč | 1 907 Kč |
| Cena za disk (od) | 647 Kč | 636 Kč |

Ceny jsou z Heureky z 29. 12. 2026.

Cena na jeden disk je skoro stejná, takže rozhoduje hlavně to, kolik pozic skříň opravdu má. 120mm větrák jsem u žádné nalezené klece neviděl.

# Další možnosti

- **Fantec SNT-SA3141-1:** čtyři disky do tří pozic se SATA i SAS. Českou cenu jsem nedohledal.
- **Icy Dock MB154SP-B:** čtyři disky do tří pozic, ale uváděná je jen se SATA, takže pro můj plán nevyhovuje.

# SAS řadič

Pro ZFS je potřeba řadič v režimu **HBA / IT mode**, ne hardwarový RAID, protože ZFS chce vidět disky přímo. Typická volba z druhé ruky je LSI 9207-8i.

- Klec má vzadu SATA konektory, takže k řadiči potřebuji kabel **SFF-8087 → 4× SATA** (forward breakout).
- Do té doby klec funguje se SATA porty na základní desce.
- Řadiče ze serverů se hodně hřejí a potřebují proud vzduchu.

# Pár slov závěrem

Pokud se do skříně vejdou tři pozice, vezmu **CBP-3141SAS**. Čtvrtý šuplík se hodí při výměně disku v RAIDZ1, protože nový disk můžu zapojit dřív, než ten starý vytáhnu. Jinak zůstane CBP-2131SAS.

Hlučnost ani kvalitu větráků ověřenou nemám, to si ještě musím dohledat.

## Zdroje:
- [Datasheet Chieftec CBP-3141SAS](https://edshop.edsystem.cz/fileshare/products/datasheet/chi/cbp-3141sas_backplanes-datasheet-en(524276).pdf)
- [Heureka: CBP-3141SAS](https://diskova-pole.heureka.cz/chieftec-cbp-3141sas/)
- [Heureka: CBP-2131SAS](https://vymenne-kity-boxy.heureka.cz/chieftec-cbp-2131sas/)
- [Recenze Zalman Z3 Plus na TweakTown](https://www.tweaktown.com/reviews/6311/zalman-z3-plus-white-mid-tower-chassis-review/index.html)
