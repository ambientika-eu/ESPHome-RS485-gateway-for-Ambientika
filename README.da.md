🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · **DA** · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# ESPHome RS485-gateway til Ambientika ADVANCED+ / ADVANCED B+

Lokal styring af **Ambientika ADVANCED+** og **ADVANCED B+** i Home Assistant via RS485-grænsefladen, med en **M5Stack Atom Lite** og **M5Stack Atomic RS485 Base**. Uden cloud, uden ekstra gateway, cirka 20 til 25 euro i hardware.

> Har du en **Ambientika SMART** (Wi-Fi)? Brug i stedet [Home Assistant-integrationen](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Applikationsnote AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Det vises i Home Assistant

- **Driftstilstand:** varmegenvinding, udsugning, indblæsning, motorpause, slukket
- **Hastighed:** nat og trin 1 til 3; **fugtniveau** 1 til 3
- **Boost 20 minutter** (også med knappen på Atom) og **filternulstilling**
- **Enhedens status:** skumring, filteralarm, fugtalarm

## Hardware og ledningsføring

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), USB-C-strømforsyning 5 V, modstand på 120 ohm, snoet og skærmet kabel.

| Atomic RS485 Base | Klemme på enheden |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohm mellem klemme 3 og 4.
- Forsyn Atom Lite via USB-C (5 V). Før ikke bussen og 230 V i samme kabel.
- Indstil enheden som **master med vægpanel (DIP1 ON, DIP2 ON)**, og afbryd og tilslut strømmen igen. Intet vægpanel på samme ledning, én gateway pr. master.

## Installation

1. Installer **ESPHome Device Builder** i Home Assistant, og opret en ny enhed.
2. Erstat dens konfiguration med [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml), og opret `secrets.yaml` ud fra [`secrets.example.yaml`](secrets.example.yaml).
3. Flash via USB første gang, derefter via Wi-Fi.
4. Tilføj den fundne enhed "Ambientika Gateway" i Home Assistant med API-nøglen.

**Beskyttelse af drevet:** firmwaren holder mindst 15 sekunders motorpause før hvert retningsskift, før slukning og efter hver genstart. Undlad venligst at ændre `pause_ms`.

## Med eller uden cloud

Gatewayen arbejder helt lokalt: enheden er tilsluttet med kabel, og intet går via en cloud eller via vores servere.

## Ansvarsfraskrivelse

Dette er en community-løsning uden garanti. M5Stack-komponenterne er ikke Ambientika-tilbehør og leveres ikke af SÜDWIND. Arbejde på 230 V-installationen skal udføres af en autoriseret elektriker. Indgreb i ventilationsenheden er hverken nødvendigt eller tilladt.

## Mere

- Dette er den korte vejledning. Alle indstillinger, værdier og den fulde fejlfinding står i den [engelske vejledning](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
