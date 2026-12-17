🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · **CS** · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# Brána ESPHome RS485 pro Ambientika ADVANCED+ / ADVANCED B+

Lokální ovládání **Ambientika ADVANCED+** a **ADVANCED B+** v Home Assistant přes rozhraní RS485, s **M5Stack Atom Lite** a **M5Stack Atomic RS485 Base**. Bez cloudu, bez další brány, přibližně 20 až 25 eur za hardware.

> Máte **Ambientika SMART** (Wi-Fi)? Použijte místo toho [integraci Home Assistant](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Aplikační poznámka AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Co se objeví v Home Assistant

- **Provozní režim:** rekuperace tepla, odtah, přívod, pauza motoru, vypnuto
- **Rychlost:** noc a stupně 1 až 3; **úroveň vlhkosti** 1 až 3
- **Boost 20 minut** (také tlačítkem na Atomu) a **reset filtru**
- **Stav jednotky:** soumrak, alarm filtrů, alarm vlhkosti

## Hardware a zapojení

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), napájecí zdroj USB-C 5 V, rezistor 120 ohmů, kroucený a stíněný kabel.

| Atomic RS485 Base | Svorka jednotky |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohmů mezi svorkami 3 a 4.
- Atom Lite napájejte přes USB-C (5 V). Sběrnici a 230 V neveďte ve stejném kabelu.
- Nastavte jednotku jako **master s nástěnným panelem (DIP1 ON, DIP2 ON)** a vypněte a zapněte její napájení. Žádný nástěnný panel na stejném vedení, jedna brána na master.

## Instalace

1. V Home Assistant nainstalujte **ESPHome Device Builder** a vytvořte nové zařízení.
2. Nahraďte jeho konfiguraci souborem [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) a vytvořte `secrets.yaml` ze [`secrets.example.yaml`](secrets.example.yaml).
3. Poprvé nahrajte firmware přes USB, poté přes Wi-Fi.
4. Přidejte nalezené zařízení „Ambientika Gateway“ do Home Assistant pomocí klíče API.

**Ochrana pohonu:** firmware dodržuje nejméně 15 sekund pauzy motoru před každou změnou směru, před vypnutím a po každém restartu. Hodnotu `pause_ms` prosím neměňte.

## S cloudem nebo bez něj

Brána pracuje zcela lokálně: jednotka je připojena kabelem a nic neprochází přes cloud ani přes naše servery.

## Vyloučení odpovědnosti

Jde o komunitní řešení poskytované bez záruky. Komponenty M5Stack nejsou příslušenstvím Ambientika a SÜDWIND je nedodává. Práce na instalaci 230 V musí provádět kvalifikovaný elektrikář. Zásah do větrací jednotky není nutný ani dovolený.

## Další

- Toto je stručný návod. Všechna nastavení, hodnoty a úplné řešení potíží najdete v [anglickém návodu](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
