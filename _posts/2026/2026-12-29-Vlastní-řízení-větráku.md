---
layout: post
title:  "Vlastní řízení větráku"
author: "Jarda"
description: Vlastní řízení větráku podle teploty disků
categories: 
    - Homelab
    - Proxmox
    - storage
tags: 
    - HDD
    - Noctua
thumbnail: /assets/pc/Noctua/Noctua NF-A12x25-PWM-větrák.webp
---

- [Přepastování cpu](#přepastování-cpu)
- [Nový větrák](#nový-větrák)
  - [Řídící script](#řídící-script)
  - [Systemd služba](#systemd-služba)
  - [Čím se script řídí?](#čím-se-script-řídí)

## Přepastování cpu

Rovnou při rozebírání počítače jsem se rozhodl že také přepastuji CPU. Bůhví, kdy to Podávka naposledy dělal a já mám počítač asi 3 roky. Pasta nebyla uplně suchá, ale na co jsem narazil byla ochraná folie na heatspreaderu. Podávka asi zapomněl sundat. Po přepastováním a lehkém vyčištěním chladiče klesla teplota CPU o 15-20 °C podle zátěže.

## Nový větrák
Na Alze jsem objednal nový větrák: **Noctua NF-A12x25-PWM**.

![]({{ site.baseurl }}/assets/pc/Noctua/Noctua NF-A12x25-PWM-balení.webp)
*Obsah balení*
![]({{ site.baseurl }}/assets/pc/Noctua/Noctua NF-A12x25-PWM-větrák.webp)
*Větrák Noctua NF-A12x25-PWM*
![]({{ site.baseurl }}/assets/pc/Noctua/noctua_logo.webp)

| Parametr | Hodnota |
| --- | --- |
| Rozměr | 120 × 25 mm |
| Rychlost | 450 RPM - 2000 RPM |
| Napětí | 12 V |
| Maximální hlučnost | 22,6 dB |
| Konektor | 4pin |
| Řízení | PWM |

O proti původním větrákům od Zalmana má skoro dvojnásobné otáčky. Staré větráky jsou slyšet při 1100 RPM zhruba stejně jako nový při 1700 RPM. Takže pokud se disky zahřejí, bude se větrák točit rychleji, ale měl by generovat menší hluk. Při plných otáčkách je sice hlučnější, ale výrazně vyžší otáčky za to stojí.

### Řídící script
Vytvořte skript (jako `root`):

`micro /usr/local/bin/disk-fan.sh`:

```bash
#!/bin/bash
FAN=${FAN:-3}     # číslo konektoru (pwmN) větráku před disky
HYST=${HYST:-2}   # o kolik musí teplota klesnout navíc, než se ubere

H=$(dirname "$(grep -l nct6793 /sys/class/hwmon/hwmon*/name)")
PWM="$H/pwm$FAN"
ORIG=$(cat "${PWM}_enable")

drives="/dev/sd?"
val=0

trap 'echo "$ORIG" > "${PWM}_enable"' EXIT
trap 'exit 0' TERM INT
echo 1 > "${PWM}_enable"

function get_max_temp() { # drives
    local drives=${1:-/dev/sd? /dev/nvme?n1}
    for d in $drives; do
        smartctl -A $d | awk -v d=$d '$1==190{a=$10} $1==194{b=$10} /^Temperature:/{c=$2} END{t=b!=""?b:(a!=""?a:c); if(t!="") print t, d}'; 
    done | sort -n | tail -1
}

function get_speed() { # temp
    local t=$1
    if   [ "$t" -ge 45 ]; then echo 240
    elif [ "$t" -ge 43 ]; then echo 210
    elif [ "$t" -ge 40 ]; then echo 180
    elif [ "$t" -ge 36 ]; then echo 150
    else echo 100
    fi
}

while true; do
    max=$(get_max_temp "$drives" | awk '{print $1}')
    if [ -z "$max" ]; then
        val=255
    else
        up=$(get_speed "$max")
        down=$(get_speed $((max + HYST)))
        if   [ "$up" -gt "$val" ];   then val=$up
        elif [ "$down" -lt "$val" ]; then val=$down
        fi
    fi
    echo "$val" > "$PWM"
    sleep 60 & wait $!
done

exit 1 # failed
#END
```

```bash
chmod +x /usr/local/bin/disk-fan.sh
```

### Systemd služba
Vytvoř službu `/etc/systemd/system/disk-fan.service` a spusť ji:

```bash
[Unit]
Description=Fan control for disks

[Service]
ExecStart=/usr/local/bin/disk-fan.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload && systemctl enable --now disk-fan
```

Ověření:

```bash
systemctl status disk-fan; cat /sys/class/hwmon/hwmon5/pwm4; sensors | grep fan4
```

- Skript jsem u tebe **nezkoušel**, po spuštění ověř, že se `pwm4` mění podle teploty.
- Když teploty nezjistí, pustí větrák naplno. Při zastavení služby vrátí automatiku z BIOSu.
- Vypneš ho příkazem `systemctl disable --now disk-fan`.

Při současných 44 °C poběží naplno. Jestli chceš tišší chod, posuň hranici `43` na `46`.

### Čím se script řídí?

```bash
for d in /dev/sd?; do 
    smartctl -A $d | awk -v d=$d '$1==190{a=$10} $1==194{b=$10} /^Temperature:/{c=$2} END{t=b!=""?b:(a!=""?a:c); if(t!="") print t, d}'; 
done
```