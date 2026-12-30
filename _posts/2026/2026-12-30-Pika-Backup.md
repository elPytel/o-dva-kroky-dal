---
layout: post
title:  "Zálohování více počítačů s Pika Backup"
author: "Jarda"
description: Jak nastavit Pika Backup, aby se několik počítačů zálohovalo na domácí server přes SMB
categories: 
    - Homelab
    - Linux
    - Backup
tags: 
    - Pika
    - BorgBackup
    - SMB
thumbnail: /assets/pikabackup-log.webp
---

- [Zálohování osobních počítačů na domácí server](#zálohování-osobních-počítačů-na-domácí-server)
  - [Příprava serveru](#příprava-serveru)
  - [Nastavení Pika](#nastavení-pika)
  - [Co zálohovat a co vyloučit](#co-zálohovat-a-co-vyloučit)
  - [Plán, promazávání a obnova](#plán-promazávání-a-obnova)
  - [Další počítače](#další-počítače)
  - [Na co si dát pozor](#na-co-si-dát-pozor)
  - [Video návod](#video-návod)

# Zálohování osobních počítačů na domácí server

Každý počítač se bude sám každý den zálohovat na domácí server, do vlastní složky. Poslouží k tomu Pika Backup, grafická aplikace nad nástrojem BorgBackup. Po první záloze přenáší jen změny, a přesto se z každé zálohy obnovuje jako z plné.

Budete potřebovat:

- počítače s Linuxem (návod vznikl na Ubuntu 26.04 s GNOME),
- server se sdílenou složkou SMB (v příkladech Debian),
- na serveru místo na data všech počítačů a rezervu na starší verze.

V příkladech má server adresu `192.168.1.100`, nahraď ji svou.

## Příprava serveru

Zálohám dejte vlastní sdílenou složku a vlastního uživatele, který se na server nemůže přihlásit. Pokud už share máte, tuhle část přeskočte.

```bash
sudo apt install samba
sudo adduser --system --group --no-create-home zaloha
sudo install -d -o zaloha -g zaloha -m 700 /srv/zalohy
sudo smbpasswd -a zaloha
```

Na konec souboru `/etc/samba/smb.conf` přidej:

```ini
[zalohy]
    path = /srv/zalohy
    valid users = zaloha
    read only = no
```

Zkontrolujte konfiguraci a restartujte Sambu:

```bash
testparm
sudo systemctl restart smbd
```

## Nastavení Pika

Pika nainstaluješ z Flathubu (v českém prostředí se jmenuje Zálohování Pišťucha):

```bash
flatpak install flathub org.gnome.World.PikaBackup
```

1. Zvolte nastavení nové zálohy a vytvoření nového repozitáře.
2. Jako umístění vyberte vzdálené (síťové) a zadejte `smb://192.168.1.100/zalohy`.
3. Přihlaste se jako `zaloha` a nechte heslo zapamatovat natrvalo.
4. Název složky ponechte. Pika nabídne například `backup-jmenopc-uzivatel` a složku sama vytvoří.
5. Vyberte, jestli chceš šifrovat, a repozitář vytvořte.

{: .tip}
> Bez šifrování si zálohu přečte každý, kdo se dostane na share nebo k diskům serveru. Šifrování nejde zapnout dodatečně. Pokud ho zapnete, uložte si heslo mimo zálohovaný počítač.

## Co zálohovat a co vyloučit

Většinou stačí domovská složka bez věcí, které se dají znovu stáhnout.

| Složka | Doporučení |
| --- | --- |
| Cache a koš | vyloučit |
| `~/snap/steam` a jiné knihovny her | vyloučit, ale pozor na lokálně uložené pozice |
| Ostatní `~/snap` | ponechat, jsou tam profily prohlížečů a pošta |
| Disky virtuálních strojů, ISO | vyloučit |
| `node_modules`, `.venv` | vyloučit |
| `~/.ssh` | u nešifrované zálohy vyloučit a klíče uložit jinam |

Data Dockeru, virtuály v `/var/lib` a ruční úpravy v `/etc` v domovské složce nejsou. Pokud je potřebujete, vyexportujte je do ní.

## Plán, promazávání a obnova

První zálohu spusťte ručně a počítač během ní neuspávejte. Potom:

1. V záložce plánování zapnete denní zálohu na dobu, kdy běží počítač i server.
2. Zapnete promazávání starých záloh, ať repozitář neroste donekonečna.
3. Povolte aplikaci běh na pozadí.
4. Otevřete některou zálohu, obnovte pár souborů a zkontrolujte, že jdou otevřít.

Zálohu, ze které jste nikdy nic neobnovili, nepovažujte za ověřenou.

## Další počítače

Na každém dalším počítači zopakujte nastavení se stejnou adresou. Každý dostane vlastní repozitář:

```text
zalohy/
├── backup-notebook-erika/
└── backup-desktop-jarda/
```

Repozitář mezi počítači nesdílejte. Zálohy by se navzájem blokovaly a každý počítač by musel stále znovu načítat index.

## Na co si dát pozor

- **Vypnutý server:** záloha neproběhne, občas zkontrolujte datum poslední.
- **Jediná kopie:** server doma neochrání před požárem ani krádeží. Důležitá data mějte ještě jinde.
- **RAID není záloha:** přežije selhání disku, ale ne smazání souborů.
- **Integrita:** občas v Pika spusťte kontrolu repozitáře.

## Video návod

<iframe width="1000" height="600" src="https://www.youtube.com/embed/W30wzKVwCHo" title="We finally have a simple solution for backing up files on Linux" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>