🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · **DE** · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# ESPHome-RS485-Gateway für Ambientika ADVANCED+ / ADVANCED B+

Lokale Steuerung von **Ambientika ADVANCED+** und **ADVANCED B+** in Home Assistant über die RS485-Schnittstelle, mit einem **M5Stack Atom Lite** und der **M5Stack Atomic RS485 Base**. Ohne Cloud, ohne zusätzliches Gateway, etwa 20 bis 25 Euro Hardware.

> Sie haben ein **Ambientika SMART** (WLAN)? Dann verwenden Sie die [Home-Assistant-Integration](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Anwendungshinweis AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Was in Home Assistant erscheint

- **Betriebsart:** Wärmerückgewinnung, Abluft, Zuluft, Motorpause, Aus
- **Geschwindigkeit:** Nacht und Stufe 1 bis 3; **Feuchtestufe** 1 bis 3
- **Boost 20 Minuten** (auch mit der Taste am Atom) und **Filter-Reset**
- **Status des Geräts:** Dämmerung, Filteralarm, Feuchtealarm

## Hardware und Verdrahtung

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), USB-C-Netzteil 5 V, Widerstand 120 Ohm, verdrilltes und geschirmtes Kabel.

| Atomic RS485 Base | Klemme am Gerät |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 Ohm zwischen den Klemmen 3 und 4.
- Den Atom Lite über USB-C (5 V) versorgen. Bus und 230 V nicht im selben Kabel führen.
- Das Gerät auf **Master mit Wandpanel (DIP1 ON, DIP2 ON)** stellen und einmal stromlos machen. Kein Wandpanel an derselben Leitung, ein Gateway je Master.

## Installation

1. In Home Assistant den **ESPHome Device Builder** installieren und ein neues Gerät anlegen.
2. Dessen Konfiguration durch [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) ersetzen und `secrets.yaml` aus [`secrets.example.yaml`](secrets.example.yaml) anlegen.
3. Beim ersten Mal über USB flashen, danach über WLAN.
4. Das gefundene Gerät „Ambientika Gateway“ in Home Assistant mit dem API-Schlüssel hinzufügen.

**Schutz des Antriebs:** Die Firmware hält vor jedem Richtungswechsel, vor dem Ausschalten und nach jedem Neustart mindestens 15 Sekunden Motorpause ein. Bitte `pause_ms` nicht ändern.

## Mit oder ohne Cloud

Das Gateway arbeitet vollständig lokal: Das Gerät ist per Kabel angeschlossen, nichts läuft über eine Cloud oder über unsere Server.

## Haftungsausschluss

Dies ist eine Community-Lösung ohne Gewährleistung. Die M5Stack-Komponenten sind kein Ambientika-Zubehör und werden nicht von SÜDWIND geliefert. Arbeiten an der 230-V-Installation muss eine Elektrofachkraft ausführen. Ein Eingriff in das Lüftungsgerät ist weder nötig noch zulässig.

## Mehr

- Dies ist die Kurzanleitung. Alle Einstellungen, Werte und die vollständige Fehlersuche stehen in der [englischen Anleitung](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
