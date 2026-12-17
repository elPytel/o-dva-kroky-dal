---
layout: post
title:  "HP Z Turbo Drive G2: odemknutí PCIe karty pro NVMe disk"
author: "Jarda"
description: Jedna vypájená součástka a z "HP-only" karty je běžný PCIe adaptér pro M.2 disk. Použil jsem ji pro Optane jako SWAP.
categories: 
    - pc
    - hardware
tags: 
    - pcie
    - nvme
    - optane
    - swap
thumbnail: /assets/pc/pcie/hp-card-finished.webp
---

- [Co je HP Z Turbo Drive G2](#co-je-hp-z-turbo-drive-g2)
- [Proč karta mimo HP nefunguje](#proč-karta-mimo-hp-nefunguje)
- [Úprava: odpájení tranzistoru Q1](#úprava-odpájení-tranzistoru-q1)
- [Chlazení](#chlazení)
- [Zdroje](#zdroje)

Na Aukru jsem koupil PCIe kartu **HP Z Turbo Drive G2** s **16GB diskem Intel Optane**. Optane rád používám jako **SWAP**: má nízkou latenci a výdrž, takže se na swapování hodí víc než běžné levné NVMe. Karta ale po zasunutí do běžného počítače nefungovala a bylo ji potřeba upravit.

Postup není můj vynález. Stejnou úpravu podrobně popsal autor blogu *Zeroth Oughts* v článku [Modding the HP Z Turbo G2 M.2 PCIe Adapter](https://vjarnot.github.io/posts/2023-02-27-hp-zturbog2-modding/). Já jsem ji udělal podle něj, proto z jeho článku přebírám i fotky (viz [Zdroje](#zdroje)).

## Co je HP Z Turbo Drive G2

Je to PCIe karta s M.2 slotem pro NVMe disk. Vznikla pro pracovní stanice HP Z a ve své původní podobě bývala prodávaná i s diskem a velkým žebrovaným chladičem. Na Aukru se dá sehnat za pár stovek, což je důvod, proč za ni stojí s úpravou bojovat.

![Karta s chladičem (foto z článku Zeroth Oughts, CC BY-SA 4.0)]({{ site.baseurl }}/assets/pc/pcie/hp-card-finished.webp)

## Proč karta mimo HP nefunguje

HP kartu zamklo tak, aby fungovala jen v určených modelech Z4xx. Podle diskuze na [ServeTheHome](https://forums.servethehome.com/index.php?threads/need-help-with-hp-z-turbo-drive-g2-512gb.21195/), na kterou odkazuje i zdrojový článek, se karta neustále resetuje, pokud jí počítač neřekne, aby to přestala dělat. To umí jen podporované HP stanice. V jiném počítači tak disk mizí a znovu se objevuje, nebo se vůbec nenajde.

Řešení z diskuze je jednoduché a drsné: **odstranit tranzistor Q1**, který tento reset řídí.

## Úprava: odpájení tranzistoru Q1

Budete potřebovat jen **páječku** a **pinzetu**. Součástka je malá (SMD, tři vývody) a nachází se u konektorů a jumperů v rohu desky, vedle M.2 slotu.

1. Najděte Q1 na desce, na fotce je zakroužkovaný.
2. Zahřívejte jeho vývody pájkou a zároveň za součástku tahejte pinzetou, dokud se neuvolní.
3. Tanzistor vem a zahoď.

![Před úpravou, zakroužkovaný je tranzistor Q1 (foto z článku Zeroth Oughts, CC BY-SA 4.0)]({{ site.baseurl }}/assets/pc/pcie/Inkedhp-card-before_LI.webp)

![Po úpravě, odpájený tranzistor leží vedle desky (foto z článku Zeroth Oughts, CC BY-SA 4.0)]({{ site.baseurl }}/assets/pc/pcie/Inkedhp-card-after_LI.webp)

Po úpravě karta funguje i v běžném počítači.

{: .warning}
> Pozor: úprava je nevratná a nejde o oficiální postup. Dělejte ji na vlastní riziko a nejlépe s kartou odpojenou z počítače.

## Chlazení

Moje karta je **bez chladiče**, takže nevypadá tak profesionálně jako na fotkách výše, ale funguje dobře. Později jsem pro disk dokoupil **malý pasivní chladič na Alze**.

## Zdroje

- *Zeroth Oughts*: [Modding the HP Z Turbo G2 M.2 PCIe Adapter](https://vjarnot.github.io/posts/2023-02-27-hp-zturbog2-modding/), 27. 2. 2023. Postup úpravy a tři fotky v tomto článku (úprava: převedeno do formátu WebP a zmenšeno).
- Licence zdrojového článku: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- ServeTheHome: [Need help with HP Z Turbo Drive G2 512GB](https://forums.servethehome.com/index.php?threads/need-help-with-hp-z-turbo-drive-g2-512gb.21195/), původ tipu s tranzistorem Q1.
