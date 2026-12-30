---
layout: post
title:  "Výmena disku RAIDZ1"
author: "Jarda"
description: A description
categories: 
    - category
tags: 
    - tag
---

U ZFS RAIDZ1 se disk vymění za provozu pomocí `zpool replace`. Všechno spouštěj jako `root`.

**Před výměnou**

1. Vyměň větrák, obnova disky hodně zahřívá.
2. Zazálohuj důležitá data mimo `data_pool`.
3. Nový disk (aspoň 3 TB, CMR) otestuj pomocí `smartctl -t long` a zkontroluj výsledek.

**A) Máš volný SATA port (bezpečnější)**

Vypni server, připoj nový disk vedle starého, zapni a zjisti jeho stabilní název:

```bash
ls -l /dev/disk/by-id/ | grep ata- | grep -v part
```

Spusť výměnu (`ata-NOVY_DISK` nahraď názvem z výpisu):

```bash
zpool replace data_pool ata-ST33000651AS_Z290M60D /dev/disk/by-id/ata-NOVY_DISK
```

Starý disk během obnovy zůstává zapojený, takže o redundanci nepřijdeš.

**B) Volný port nemáš**

```bash
zpool offline data_pool ata-ST33000651AS_Z290M60D
```

Vypni server, **podle sériového čísla** vytáhni starý disk, zapoj nový, zapni, zjisti název a spusť stejný `zpool replace` jako výše. Od této chvíle do konce obnovy **nesmí selhat žádný další disk**.

**Sleduj průběh**

```bash
zpool status -v data_pool
```

Obnova (`resilver`) potrvá nejspíš hodiny. Hotovo je, až bude pool `ONLINE`, bez chyb a starý disk z výpisu zmizí. Během ní server nevypínej a hlídej teploty.

**Po dokončení**

Pokud `zpool replace` odmítne nový disk kvůli starým datům na něm, smaž ho nejdřív v GUI (**Disks → Wipe Disk**), ale dvakrát ověř, že mažeš ten nový.

Starý disk před použitím na filmy zbav zbytků ZFS. Spusť to **až po dokončené obnově**:

```bash
zpool labelclear -f /dev/disk/by-id/ata-ST33000651AS_Z290M60D-part1
```