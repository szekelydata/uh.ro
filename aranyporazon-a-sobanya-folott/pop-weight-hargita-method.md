# Két összehasonlítás · népességarányos imputáció

## Nevező: Erdély-magyarok (nem egész RO)

A BGA „Erdély” sorát **Erdélyen belül** kell szétosztani — így oszt a BGA is.
Nevező ≈ **991 176** (RPL 2021 magyarok a 15 erdélyi/partiumi/bánsági megyében;
Bacau + Bukarest + regát nélkül). Egész RO magyar = 1 001 159 → a különbség ~1%,
a súlyok alig mozdulnak (23,2%→23,4%; 53,0%→53,5%).

| Terület | Magyarok | / Erdély-HU | / egész RO-HU |
|---|---:|---:|---:|
| **Hargita** | 232 157 | **23,4%** | 23,2% |
| Kovászna | 133 444 | 13,5% | 13,3% |
| Maros | 165 014 | 16,6% | 16,5% |
| **HR+CV+MS** | 530 615 | **53,5%** | 53,0% |
| Kolozs | 78 277 | 7,9% | 7,8% |

Forrás: [Marchiș / INS 2021](https://www.cristianmarchis.ro/?g=eth-hu&lang=en&page=recensamant)

\[
\widehat{HU}_{region,t} = HU_{\text{Erdély},t} \times w_{region},\quad
w = \frac{\text{magyarok}_{region}}{\text{magyarok}_{\text{Erdély}}}
\]

## Összehasonlítás A — csak Hargita
- HU*: BGA/PE Erdély × **0,234**
- RO: EU Hargita 2021–27 ~**2,86 md lej** (~580 m €) + PNRR Hargita ~**1,08 md lej** (~220 m €) + Saligny Hargita ~**1,19 md lej** (~240 m €)

## Összehasonlítás B — HR + CV + MS (Székelyföld-proxy)
- HU*: BGA/PE Erdély × **0,535**
- RO: EU (HR 2,86 + CV 1,59 + MS 3,84) = **8,29 md lej** (~1660 m €) + PNRR (1,08 + 0,72 + 2,28) ≈ **4,08 md lej** (~815 m €) + Saligny 3 megye ~**3,67 md lej** (~735 m €)  
  Forrás EU: [Székelyhon](https://szekelyhon.ro/aktualis/mire-koltik-szekelyfoldon-a-sokmilliardos-unios-tamogatasokat); PNRR: BazaDate / MIPE

## ★ Miért felső becslés a székely szelet? (Kolozsvár)

A népességarány azt feltételezi: a BGA Erdély-pénz **ugyanúgy** oszlik, mint a magyarok.
**Nem így oszlik.** Kolozs ~7,8–7,9%-a az erdélyi magyaroknak, de a BGA-ból
**arányánál több** megy oda (egyetem, egyház, politikai–civil hálózat, Sapientia).

Ami Kolozsvárra ráhúzódik, az a többi megye — Hargita, Kovászna, Maros —
**tényleges** részesedését csökkenti. Ezért a `Erdély × w` buborék a székely
megyékre **felső becslés**: a valós megyei BGA kisebb lehet, mint a súly.

**RO/EU oldalon szándékosan nincs Kolozs:** ~**12,9 md lej** uniós állomány
önmagában nagyobb, mint HR+CV+MS együtt — elnyelné az ábrát.
