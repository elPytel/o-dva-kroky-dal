---
layout: post
title:  "Odcházející disk Seagate 3TB a kontrola ZFS poolu"
author: "Jarda"
description: SMART atribut End-to-End_Error s hodnotou FAILING_NOW a kontrola ZFS poolu pomocí zpool scrub
categories: 
    - Homelab
    - Proxmox
    - storage
tags: 
    - ZFS
    - SMART
thumbnail: /assets/Proxmox_logo.png
---

- [Jak disky zkontrolovat](#jak-disky-zkontrolovat)
- [Co se našlo](#co-se-našlo)
- [Kontrola dat v poolu: zpool scrub](#kontrola-dat-v-poolu-zpool-scrub)
  - [Kontrola teploty disků](#kontrola-teploty-disků)
  - [Scrub příkaz](#scrub-příkaz)
- [Co dál](#co-dál)
  - [Přehodil jsem větrák v Šasi](#přehodil-jsem-větrák-v-šasi)
  - [Výsledek manuálního zpuštění scrubu:](#výsledek-manuálního-zpuštění-scrubu)


Jeden ze tří disků v mém ZFS poolu prošel testem SMART, ale jeden jeho atribut hlásí `FAILING_NOW`. Jde o **3TB Seagate ST33000651AS** a asi ho bude potřeba vyměnit.

Server s Proxmoxem má devět disků. Postižený disk je součástí poolu v RAIDZ1 (jeden paritní disk) spolu s dalšími dvěma 3TB disky. Takže jeho selhání by poolu neublížilo, ale je na čase dát si do hledáčku nový 3TB disk na výměnu.

## Jak disky zkontrolovat

V Proxmoxu je základní stav vidět v nabídce uzlu pod **Disks**. Podrobnosti ale ukáže až příkazová řádka:

```bash
for d in /dev/sd? /dev/nvme?n1; do echo "=== $d ==="; smartctl -H -A $d; done
```

Příkaz jen čte. Nestačí se podívat na řádek `PASSED`, je potřeba projít i jednotlivé atributy.

## Co se našlo

Disk zaznamenal jednu chybu při kontrole dat na jejich cestě uvnitř disku:

```text
184 End-to-End_Error  0x0032  099  099  099  Old_age  Always  FAILING_NOW  1
```

Poslední číslo je počet chyb. Skóre kleslo ze *100* na *99*, což je zároveň limit výrobce, takže stačila jediná. Celkový výsledek přesto zůstává `PASSED`, protože atribut je typu `Old_age`, ne `Pre-fail`.

Stejný disk má v `Command_Timeout` několik desítek příkazů, které nestihl včas dokončit. Zatím nemá žádné realokované ani čekající sektory.

Roli mohlo hrát teplo. Nedávno odešel větrák před disky a nejhorší zaznamenaná hodnota u tohoto disku odpovídá až 62 °C. Kdy to bylo a zda to chybu způsobilo, z výpisu poznat nejde.

## Kontrola dat v poolu: zpool scrub

Scrub přečte všechna obsazená místa v poolu, porovná je s kontrolními součty a poškozené bloky opraví z parity. Pool zůstává v provozu, jen může být pomalejší.

{: .warning}
> Disky se při scrubu zahřívají, takže nejdřív patří na místo nový větrák.

### Kontrola teploty disků

Pro zjištění maximální doporučené teploty a limitu jednotlivých disků použijte příkaz:
```bash
for d in /dev/sd? /dev/nvme?n1; do smartctl -x $d | awk -v d="$d" -v m="$(lsblk -dno MODEL $d)" '/Min\/Max recommended Temperature:/{split($4,a,"/"); r=a[2]} /Min\/Max Temperature Limit:/{split($4,b,"/"); l=b[2]} /^Warning +Comp\. Temp\. Threshold:/{r=$5} /^Critical +Comp\. Temp\. Threshold:/{l=$5} END{printf "%-13s %-30s doporučené max: %-3s limit: %s\n", d, m, (r?r:"-"), (l?l:"-")}'; done
```

Výstup na Zalmanovi:
```text
/dev/sda      TOSHIBA MQ04ABF100             doporučené max: 60  limit: 60
/dev/sdb      INTEL SSDSCKKW256G8            doporučené max: 100 limit: 100
/dev/sdc      HUA723030ALA640                doporučené max: 60  limit: 70
/dev/sdd      TOSHIBA MQ01ABD100             doporučené max: 55  limit: 55
/dev/sde      ST3000VX015-3CV10G             doporučené max: 61  limit: 60
/dev/sdf      ST33000651AS                   doporučené max: 55  limit: 60
/dev/nvme0n1  INTEL MEMPEK1W032GA            doporučené max: -   limit: -
/dev/nvme1n1  INTEL SSDPEKNW010T8            doporučené max: 77  limit: 80
/dev/nvme2n1  Samsung SSD 970 EVO Plus 1TB   doporučené max: 85  limit: 85
```

Aktuální teploty disků ukáže příkaz:
```bash
for d in /dev/sd? ; do t=$(smartctl -A $d | awk '$1==190{a=$10} $1==194{b=$10} /^Temperature:/{c=$2} END{print b!=""?b:(a!=""?a:c)}'); printf "%-14s %3s °C  %s\n" $d "$t" "$(lsblk -dno MODEL $d)"; done
```

### Scrub příkaz
```bash
zpool scrub data_pool
```

| Akce | Příkaz |
| --- | --- |
| Spustit | `zpool scrub data_pool` |
| Sledovat průběh a výsledek | `zpool status -v data_pool` |
| Pozastavit | `zpool scrub -p data_pool` |
| Pokračovat po pozastavení | `zpool scrub data_pool` |
| Zastavit úplně | `zpool scrub -s data_pool` |
| Spustit a počkat na dokončení | `zpool scrub -w data_pool` |
| Vymazat chyby | `zpool clear data_pool` |

Novější verze OpenZFS mají i volbu `-e`, která zkontroluje jen bloky s už známou chybou. Dostupné volby ukáže `man zpool-scrub`.

Ve výsledku je ideální `repaired 0B` a `0 errors`. Nenulové hodnoty ve sloupcích `READ`, `WRITE` nebo `CKSUM` ukazují na disk s potížemi. Hlášení `Permanent errors` znamená soubory, které je nutné obnovit ze zálohy.

Proxmox obvykle spouští scrub automaticky jednou měsíčně, druhou neděli. Nastavení je v `/etc/cron.d/zfsutils-linux`.

## Co dál

1. Vyměnit větrák.
2. Spustit scrub.
3. Vyměnit disk za nový, alespoň 3 TB a se zápisem CMR.


### Přehodil jsem větrák v Šasi

Jako provizorní řešení jsem přehodil větrák z pozice pod zdrojem (ven) na pozici před disky (dovnitř). Větrák je 120 mm, 12 V.

```bash
sensors | grep -i fan
fan1:                        0 RPM  (min =    0 RPM)
fan2:                     1488 RPM  (min =    0 RPM)
fan3:                        0 RPM  (min =    0 RPM)
fan4:                      946 RPM  (min =    0 RPM)
fan5:                        0 RPM  (min =    0 RPM)
fan6:                        0 RPM  (min =    0 RPM)
```

Výpis nastavení PWM pro větrák 4 (před disky):
```bash
H=$(dirname $(grep -l nct6793 /sys/class/hwmon/hwmon*/name)); echo $H; cat $H/pwm4 $H/pwm4_enable
/sys/class/hwmon/hwmon5
170
5
```

Zkouším nastavit PWM na maximum, aby se větrák roztočil. Po 10 sekundách kontroluji otáčky:
```bash
echo 255 > $H/pwm4; sleep 10; sensors | grep fan4
fan4:                     1062 RPM  (min =    0 RPM)
```

### Výsledek manuálního zpuštění scrubu:

Spustil jsem scrub ručně:
```bash
zpool scrub data_pool
```

Scrub běžel 1 hodinu a 23 minut.
```bash
zpool status -v data_pool
  pool: data_pool
 state: ONLINE
status: One or more devices has experienced an unrecoverable error.  An
        attempt was made to correct the error.  Applications are unaffected.
action: Determine if the device needs to be replaced, and clear the errors
        using 'zpool clear' or replace the device with 'zpool replace'.
   see: https://openzfs.github.io/openzfs-docs/msg/ZFS-8000-9P
  scan: scrub repaired 128K in 01:23:25 with 0 errors on Tue Dec 29 17:53:11 2026
config:
        NAME                                    STATE     READ WRITE CKSUM
        data_pool                               ONLINE       0     0     0
          raidz1-0                              ONLINE       0     0     0
            ata-HUA723030ALA640_MK0361YHGNP0VD  ONLINE       0     0     1
            ata-ST3000VX015-3CV10G_ZW61AGJ0     ONLINE       0     0     0
            ata-ST33000651AS_Z290M60D           ONLINE       0     0     1

errors: No known data errors
```

Našli se dvě chyby, ale byly opraveny. Disk s hlášením `FAILING_NOW` je stále v poolu a pool je `ONLINE`.