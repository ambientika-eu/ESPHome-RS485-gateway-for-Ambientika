🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · **PL** · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# Brama ESPHome RS485 dla Ambientika ADVANCED+ / ADVANCED B+

Lokalne sterowanie **Ambientika ADVANCED+** i **ADVANCED B+** w Home Assistant przez interfejs RS485, z **M5Stack Atom Lite** i **M5Stack Atomic RS485 Base**. Bez chmury, bez dodatkowej bramy, około 20 do 25 euro sprzętu.

> Masz **Ambientika SMART** (Wi-Fi)? Użyj zamiast tego [integracji Home Assistant](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Nota aplikacyjna AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Co pojawia się w Home Assistant

- **Tryb pracy:** odzysk ciepła, wywiew, nawiew, pauza silnika, wyłączony
- **Prędkość:** noc i biegi 1 do 3; **poziom wilgotności** 1 do 3
- **Boost 20 minut** (także przyciskiem na Atomie) i **reset filtra**
- **Stan urządzenia:** zmierzch, alarm filtrów, alarm wilgotności

## Sprzęt i okablowanie

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), zasilacz USB-C 5 V, rezystor 120 omów, skręcony i ekranowany przewód.

| Atomic RS485 Base | Zacisk urządzenia |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 omów między zaciskami 3 i 4.
- Zasilaj Atom Lite przez USB-C (5 V). Nie prowadź magistrali i 230 V w tym samym przewodzie.
- Ustaw urządzenie jako **master z panelem ściennym (DIP1 ON, DIP2 ON)** i wyłącz oraz włącz jego zasilanie. Żadnego panelu ściennego na tej samej linii, jedna brama na master.

## Instalacja

1. W Home Assistant zainstaluj **ESPHome Device Builder** i utwórz nowe urządzenie.
2. Zastąp jego konfigurację plikiem [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) i utwórz `secrets.yaml` z [`secrets.example.yaml`](secrets.example.yaml).
3. Za pierwszym razem wgraj przez USB, potem przez Wi-Fi.
4. Dodaj w Home Assistant znalezione urządzenie „Ambientika Gateway” z kluczem API.

**Ochrona napędu:** oprogramowanie zachowuje co najmniej 15 sekund pauzy silnika przed każdą zmianą kierunku, przed wyłączeniem i po każdym ponownym uruchomieniu. Prosimy nie zmieniać `pause_ms`.

## Z chmurą lub bez

Brama działa całkowicie lokalnie: urządzenie jest podłączone przewodem i nic nie przechodzi przez chmurę ani przez nasze serwery.

## Wyłączenie odpowiedzialności

To rozwiązanie społecznościowe, udostępniane bez gwarancji. Komponenty M5Stack nie są akcesoriami Ambientika i nie są dostarczane przez SÜDWIND. Prace przy instalacji 230 V musi wykonać wykwalifikowany elektryk. Ingerencja w urządzenie wentylacyjne nie jest potrzebna ani dozwolona.

## Więcej

- To jest skrócona instrukcja. Wszystkie ustawienia, wartości i pełne rozwiązywanie problemów znajdują się w [instrukcji po angielsku](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Wsparcie: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
