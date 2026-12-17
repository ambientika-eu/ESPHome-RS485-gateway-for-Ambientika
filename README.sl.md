🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · **SL**

# Prehod ESPHome RS485 za Ambientika ADVANCED+ / ADVANCED B+

Lokalno upravljanje naprav **Ambientika ADVANCED+** in **ADVANCED B+** v Home Assistantu prek vmesnika RS485, z **M5Stack Atom Lite** in **M5Stack Atomic RS485 Base**. Brez oblaka, brez dodatnega prehoda, približno 20 do 25 evrov strojne opreme.

> Imate **Ambientika SMART** (Wi-Fi)? Uporabite raje [integracijo za Home Assistant](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Aplikacijska opomba AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Kaj se prikaže v Home Assistantu

- **Način delovanja:** rekuperacija toplote, odvod zraka, dovod zraka, premor motorja, izklop
- **Hitrost:** noč in stopnje 1 do 3; **raven vlažnosti** 1 do 3
- **Boost 20 minut** (tudi z gumbom na Atomu) in **ponastavitev filtra**
- **Stanje naprave:** mrak, alarm filtrov, alarm vlažnosti

## Strojna oprema in ožičenje

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), napajalnik USB-C 5 V, upor 120 ohmov, sukan in oklopljen kabel.

| Atomic RS485 Base | Sponka naprave |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohmov med sponkama 3 in 4.
- Atom Lite napajajte prek USB-C (5 V). Vodila in 230 V ne polagajte v istem kablu.
- Napravo nastavite kot **master s stenskim panelom (DIP1 ON, DIP2 ON)** ter izklopite in znova vklopite njeno napajanje. Na istem vodu ne sme biti stenskega panela, en prehod na master.

## Namestitev

1. V Home Assistant namestite **ESPHome Device Builder** in ustvarite novo napravo.
2. Njeno konfiguracijo zamenjajte z [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) in ustvarite `secrets.yaml` iz [`secrets.example.yaml`](secrets.example.yaml).
3. Prvič programirajte prek USB, nato prek Wi-Fi.
4. Najdeno napravo »Ambientika Gateway« dodajte v Home Assistant s ključem API.

**Zaščita pogona:** strojna programska oprema pred vsako menjavo smeri, pred izklopom in po vsakem ponovnem zagonu upošteva najmanj 15 sekund premora motorja. Prosimo, ne spreminjajte `pause_ms`.

## Z oblakom ali brez njega

Prehod deluje povsem lokalno: naprava je priključena s kablom in nič ne poteka prek oblaka ali naših strežnikov.

## Izjava o omejitvi odgovornosti

To je rešitev skupnosti brez jamstva. Komponente M5Stack niso dodatna oprema Ambientika in jih SÜDWIND ne dobavlja. Dela na inštalaciji 230 V mora izvesti usposobljen električar. Poseg v prezračevalno napravo ni potreben in ni dovoljen.

## Več

- To so kratka navodila. Vse nastavitve, vrednosti in celotno odpravljanje težav so v [angleških navodilih](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
