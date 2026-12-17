🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · **SV** · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# ESPHome RS485-gateway för Ambientika ADVANCED+ / ADVANCED B+

Lokal styrning av **Ambientika ADVANCED+** och **ADVANCED B+** i Home Assistant via RS485-gränssnittet, med en **M5Stack Atom Lite** och **M5Stack Atomic RS485 Base**. Utan moln, utan extra gateway, ungefär 20 till 25 euro i hårdvara.

> Har du en **Ambientika SMART** (Wi-Fi)? Använd då [Home Assistant-integrationen](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) i stället.

**Applikationsnot AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Det här visas i Home Assistant

- **Driftläge:** värmeåtervinning, frånluft, tilluft, motorpaus, av
- **Hastighet:** natt och steg 1 till 3; **fuktnivå** 1 till 3
- **Boost 20 minuter** (även med knappen på Atom) och **filteråterställning**
- **Aggregatets status:** skymning, filterlarm, fuktlarm

## Hårdvara och inkoppling

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), USB-C-nätadapter 5 V, motstånd 120 ohm, tvinnad och skärmad kabel.

| Atomic RS485 Base | Plint på aggregatet |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohm mellan plint 3 och 4.
- Mata Atom Lite via USB-C (5 V). Dra inte bussen och 230 V i samma kabel.
- Ställ in aggregatet som **master med väggpanel (DIP1 ON, DIP2 ON)** och bryt och slå på strömmen. Ingen väggpanel på samma ledning, en gateway per master.

## Installation

1. Installera **ESPHome Device Builder** i Home Assistant och skapa en ny enhet.
2. Ersätt dess konfiguration med [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) och skapa `secrets.yaml` från [`secrets.example.yaml`](secrets.example.yaml).
3. Flasha via USB första gången, därefter via Wi-Fi.
4. Lägg till den hittade enheten ”Ambientika Gateway” i Home Assistant med API-nyckeln.

**Skydd av drivningen:** firmwaren håller minst 15 sekunders motorpaus före varje riktningsbyte, före avstängning och efter varje omstart. Ändra inte `pause_ms`.

## Med eller utan moln

Gatewayen arbetar helt lokalt: aggregatet är anslutet med kabel, och ingenting går via ett moln eller via våra servrar.

## Ansvarsfriskrivning

Det här är en community-lösning utan garanti. M5Stack-komponenterna är inga Ambientika-tillbehör och levereras inte av SÜDWIND. Arbeten på 230 V-installationen ska utföras av en behörig elektriker. Inget ingrepp i ventilationsaggregatet behövs eller är tillåtet.

## Mer

- Det här är den korta guiden. Alla inställningar, värden och den fullständiga felsökningen finns i den [engelska guiden](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
