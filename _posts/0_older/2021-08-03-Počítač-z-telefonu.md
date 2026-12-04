---
layout: post
title:  "Počítač z telefonu"
author: "Jarda"
description: "Desktopové Ubuntu běžící na telefonu s Androidem, zobrazené přes VNC na externím monitoru pomocí Raspberry Pi Zero W."
categories:
    - mobily
tags:
    - Ubuntu
    - Termux
    - VNC
    - Raspberry Pi
thumbnail: /assets/Ubuntu_logo.png
---

Tenhle projekt je o tom, jak rozběhnout desktopový operační systém na mobilním zařízení a připojit k němu dostatečně velký monitor, myš a klávesnici.

**Závěr předem:** No jasně, že to jde! Pokud se tomu ale můžete vyhnout, vyhněte se. Zpoždění VNC spojení je opravdu znát a Ubuntu navíc běží nad Androidem, což všechno zpomaluje.

- [Příběh](#příběh)
- [Lenovo S5 Pro: odkaz](#lenovo-s5-pro-odkaz)
- [Externí monitor:](#externí-monitor)
  - [1. pokus](#1-pokus)
  - [2. pokus](#2-pokus)
  - [3. pokus](#3-pokus)
- [Software:](#software)
  - [Můj telefon](#můj-telefon)
  - [RPi](#rpi)
  - [Ubuntu](#ubuntu)
- [Závěr](#závěr)
- [Co budete potřebovat](#co-budete-potřebovat)
- [Návod](#návod)
  - [Začínáme s Raspberry Pi](#začínáme-s-raspberry-pi)
  - [Instalace Ubuntu do telefonu](#instalace-ubuntu-do-telefonu)
  - [Spuštění Ubuntu a VNC serveru](#spuštění-ubuntu-a-vnc-serveru)
  - [Nastavení VNC prohlížeče na RPi](#nastavení-vnc-prohlížeče-na-rpi)
  - [Vypnutí](#vypnutí)
  - [Odinstalování Ubuntu](#odinstalování-ubuntu)


# Příběh
Vždycky jsem chtěl mít v kapse plnohodnotný počítač – a popravdě ho tam i mám, ostatně jako v dnešní době my všichni. Minulé léto jsem si koupil nový smartphone, protože ten starý (který byl dárkem od jednoho z mých kamarádů a současně pytlem elektroodpadu) definitivně odešel. Tentokrát se mi ho už nepodařilo přivést zpět ze všesvatého křemíkového nebe.

Jako svůj nový hlavní telefon (daily driver) jsem zvolil model Lenovo S5 Pro ve 128GB verzi, který rozhodně není nejvýkonnějším telefonem pod sluncem, ale slibuje skvělý poměr cena/výkon. Popravdě je – alespoň na papíře (já vím, já vím, ARM vs. x86...) – výkonnější než můj první notebook eMachines E525 s HD displejem, dvoujádrovým Celeronem a 3 GB RAM.

# Lenovo S5 Pro: [odkaz](https://www.alza.cz/lenovo-s5-pro?dq=5788313)
- CPU: 8jádrový Snapdragon 636
- RAM: 6 GB
- Displej: 6,2" IPS 2246 × 1080
- Baterie: 3500 mAh
- Úložiště (ROM): 128 GB
- Porty: USB-C, Jack

A to mě přivedlo na myšlenku: Co kdybych mohl telefon používat jako počítač? Však víte, něco jako třeba Samsung DeX. Běžné PC má monitor – tím myslím VELKOU obrazovku –, myš a klávesnici. Připojit ty poslední dvě věci není žádný velký problém, ale co s monitorem?

# Externí monitor:
## 1. pokus
(Mylně) jsem se domníval, že když má zařízení USB-C a v názvu slovo „Smart“, zvládne všechno, co po něm chcete. Jenže to není pravda. O jeden zbrusu nový USB-C hub později jsem zjistil, že můj telefon má přes USB-C vyvedené pouze USB 2.0, takže žádný jednoduchý obrazový výstup se nekoná.

## 2. pokus
Zoufale jsem hledal jiné řešení. Nechtěl jsem to vzdát tak snadno. Pak jsem narazil na aplikaci [scrcpy](https://github.com/Genymobile/scrcpy) pro sdílení obrazovky přes USB. Opravdu povedená aplikace, ale v režimu na šířku (landscape) má kolem obrazu velké černé pruhy a pro to, co jsem hledal, se moc nehodila.

## 3. pokus
Mým dalším pokusem bylo použít VNC server/klienta a připojit se k telefonu přes Wi-Fi. Jo, já vím, není to zrovna nejelegantnější řešení, ale zase nepotřebuju kabely! Drobným zádrhelem byla nutnost dalšího zařízení v roli klienta, které bude snad méně výkonné než můj telefon – jinak by to celé nedávalo smysl. Rozhodl jsem se pro RPi Zero W (jednojádrový procesor, 512 MB RAM, Wi-Fi), protože se mi jedno válelo doma a jako tenký klient s USB myší a klávesnicí by mělo bohatě stačit. A hádejte co! Ono to vážně fungovalo! Jen musí být obě zařízení na stejné Wi-Fi (tím myslím hotspot vytvořený na telefonu), ale to už mi v téhle chvíli bylo jedno – hlavně žádné další neúspěšné pokusy.

# Software:
Měl jsem na výběr z několika možností: Sentio, [Debian noroot](https://play.google.com/store/apps/details?id=com.cuntubuntu), [Andronix](https://play.google.com/store/apps/details?id=studio.com.techriz.andronix) + [Termux](https://play.google.com/store/apps/details?id=com.termux), jelikož rootování telefonu pro mě nepřipadalo v úvahu. Sentio je desktopové prostředí / launcher. Je to fajn aplikace například pro použití na tabletu s klávesnicí, ale ne úplně to, co jsem hledal. Debian noroot je poměrně snadné řešení, ale potřeboval jsem nějak poslat obraz na externí monitor a věděl jsem, že přes USB 2.0 to nepůjde. Zvolil jsem tedy poslední variantu.

## Můj telefon
Stáhl jsem Termux a spustil příkaz z Andronixu pro instalaci nejnovějšího Ubuntu s desktopovým prostředím XFCE. Potom jsem přepnul z Wi-Fi na hotspot. V Termuxu jsem přes shell skript spustil Ubuntu, zjistil svoji IP adresu a nastartoval VNC server.

## RPi
Nastavení bylo poměrně přímočaré: čistá instalace, aktualizace a stažení VNC prohlížeče (*viewera*) přes balíčkovací systém. Přepnutí z Wi-Fi na hotspot, připojení k telefonu přes VNC, přihlášení a přepnutí na celou obrazovku. Bác! ARMový Ubuntu desktop běžící přímo z telefonu.

## Ubuntu
Poslední věc, kterou bylo potřeba udělat, byla změna rozlišení obrazovky podle poměru stran externího monitoru. Taky jsem si doinstaloval pár aplikací.

# Závěr
Cíle jsem sice dosáhl, ale k dokonalosti to má daleko. Je to funkční koncept (*proof of concept*), ale ne stoprocentně použitelný prototyp.

Nevýhody:
- nutnost dvou zařízení
- běh přes hotspot
- odezva / zpoždění při vzdáleném přístupu

Výhody:
+ je to proveditelné
+ bezdrátový přenos obrazu

Neměli bychom se spokojit s ničím menším než perfektním řešením, což tohle rozhodně není – ale pokud nemáte nic lepšího po ruce, dovedu si představit, že se s tím dá ledacos vykouzlit.

# Co budete potřebovat
- 1× telefon s Androidem
- 1× externí monitor s HDMI
- 1× myš a klávesnice
- 1× Raspberry Pi Zero W
- 5V napájecí zdroj a microSD karta

# Návod
## Začínáme s Raspberry Pi
1. Připravte si microSD kartu.
2. Stáhněte a nainstalujte [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
3. Stáhněte si [systém pro RPi](https://www.raspberrypi.com/software/operating-systems/) dle výběru (já použil *Raspberry Pi OS with desktop*).
4. Pomocí Raspberry Pi Imageru zapište obraz na kartu.
5. Vložte kartu do RPi a poprvé ho spusťte.
6. Projděte úvodním nastavením.

## Instalace Ubuntu do telefonu
Do telefonu nainstalujte [Termux](https://play.google.com/store/apps/details?id=com.termux). Aplikaci [Andronix](https://play.google.com/store/apps/details?id=studio.com.techriz.andronix) vlastně nepotřebujete, všechny její příkazy pro Termux najdete níže.

V Termuxu si v domovském adresáři vytvořte novou složku a přesuňte se do ní:

```bash
mkdir ubuntu
cd ubuntu
```

Nainstalujte systém dle výběru podle průvodce v Andronixu, nebo pokračujte tímto příkazem, který nainstaluje Ubuntu 20.04 s prostředím XFCE:

```bash
pkg update -y && pkg install curl proot tar -y && curl https://raw.githubusercontent.com/AndronixApp/AndronixOrigin/master/Installer/Ubuntu20/ubuntu20-xfce.sh | bash
```

Co ten příkaz dělá?
- `&&` je logický operátor AND: další příkaz se spustí, jen když ten předchozí neselže.
- `|` je roura (*pipe*), která propojí výstup jednoho příkazu se vstupem druhého.
- `pkg update -y` aktualizuje seznamy balíčků.
- `pkg install curl proot tar -y` nainstaluje potřebné nástroje.
- Poslední část stáhne skript `ubuntu20-xfce.sh` a spustí ho v bashi.

Počkejte, až vše doběhne. Může to chvíli trvat, protože se stahuje a instaluje Ubuntu i XFCE.

## Spuštění Ubuntu a VNC serveru
Otevřete Termux (velikost písma se dá měnit roztažením prstů) a přesuňte se do složky `ubuntu`:

```bash
cd ubuntu
```

Příkazem `ls` si můžete vypsat, co ve složce je. Potom spusťte Ubuntu:

```bash
./start-ubuntu20.sh
```

Na telefonu zapněte hotspot a zjistěte IP adresu:

```bash
hostname -I
```

Nakonec spusťte VNC server, vyberte rozlišení a potvrďte ho:

```bash
vncserver-start
```

## Nastavení VNC prohlížeče na RPi
1. Aktualizujte systém a přes balíčkovací systém nainstalujte VNC prohlížeč.
2. Přepněte Wi-Fi na hotspot telefonu.
3. V prohlížeči se připojte na IP adresu telefonu a přihlaste se.
4. Přepněte na celou obrazovku.

## Vypnutí
V Termuxu zastavte VNC server:

```bash
vncserver-stop
```

Zadejte číslo spojení, které chcete ukončit (pokud jste nevolili jinak, je to `1`). Potom opusťte Ubuntu i Termux:

```bash
exit
exit
```

## Odinstalování Ubuntu
Kdybyste se Ubuntu potřebovali zbavit, zadejte v Termuxu:

```bash
cd ubuntu
curl https://raw.githubusercontent.com/AndronixApp/AndronixOrigin/master/Uninstall/Ubuntu20/UNI-ubuntu20.sh | bash
```

Hotovo!
