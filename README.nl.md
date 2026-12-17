🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · **NL** · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# ESPHome-RS485-gateway voor Ambientika ADVANCED+ / ADVANCED B+

Lokale besturing van **Ambientika ADVANCED+** en **ADVANCED B+** in Home Assistant via de RS485-interface, met een **M5Stack Atom Lite** en de **M5Stack Atomic RS485 Base**. Zonder cloud, zonder extra gateway, ongeveer 20 tot 25 euro aan hardware.

> Hebt u een **Ambientika SMART** (wifi)? Gebruik dan de [Home Assistant-integratie](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Toepassingsnotitie AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Wat in Home Assistant verschijnt

- **Bedrijfsmodus:** warmteterugwinning, afvoerlucht, toevoerlucht, motorpauze, uit
- **Snelheid:** nacht en stand 1 tot 3; **vochtniveau** 1 tot 3
- **Boost 20 minuten** (ook met de knop op de Atom) en **filterreset**
- **Status van de unit:** schemering, filteralarm, vochtalarm

## Hardware en bedrading

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), USB-C-voeding 5 V, weerstand van 120 ohm, getwiste en afgeschermde kabel.

| Atomic RS485 Base | Klem van de unit |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohm tussen de klemmen 3 en 4.
- Voed de Atom Lite via USB-C (5 V). Leg de bus en 230 V niet in dezelfde kabel.
- Stel de unit in op **master met wandpaneel (DIP1 ON, DIP2 ON)** en schakel de voeding uit en weer in. Geen wandpaneel op dezelfde lijn, één gateway per master.

## Installatie

1. Installeer in Home Assistant de **ESPHome Device Builder** en maak een nieuw apparaat aan.
2. Vervang de configuratie door [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) en maak `secrets.yaml` aan vanuit [`secrets.example.yaml`](secrets.example.yaml).
3. Flash de eerste keer via USB, daarna via wifi.
4. Voeg het gevonden apparaat "Ambientika Gateway" in Home Assistant toe met de API-sleutel.

**Bescherming van de aandrijving:** de firmware houdt vóór elke richtingswissel, vóór het uitschakelen en na elke herstart minstens 15 seconden motorpauze aan. Wijzig `pause_ms` alstublieft niet.

## Met of zonder cloud

De gateway werkt volledig lokaal: de unit is met een kabel aangesloten en niets loopt via een cloud of via onze servers.

## Disclaimer

Dit is een community-oplossing zonder garantie. De M5Stack-componenten zijn geen Ambientika-accessoires en worden niet door SÜDWIND geleverd. Werkzaamheden aan de 230 V-installatie moeten door een erkend elektricien worden uitgevoerd. Een ingreep in de ventilatie-unit is niet nodig en niet toegestaan.

## Meer

- Dit is de korte handleiding. Alle instellingen, waarden en de volledige probleemoplossing staan in de [Engelse handleiding](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Ondersteuning: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
