🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · **ES** · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# Pasarela ESPHome RS485 para Ambientika ADVANCED+ / ADVANCED B+

Control local de **Ambientika ADVANCED+** y **ADVANCED B+** en Home Assistant a través de la interfaz RS485, con un **M5Stack Atom Lite** y la **M5Stack Atomic RS485 Base**. Sin nube, sin pasarela adicional, unos 20 a 25 euros de hardware.

> ¿Tiene un **Ambientika SMART** (Wi-Fi)? Use en su lugar la [integración para Home Assistant](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Nota de aplicación AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Qué aparece en Home Assistant

- **Modo de funcionamiento:** recuperación de calor, extracción, impulsión, pausa del motor, apagado
- **Velocidad:** noche y niveles 1 a 3; **nivel de humedad** 1 a 3
- **Boost 20 minutos** (también con el botón del Atom) y **reinicio del filtro**
- **Estado del equipo:** crepúsculo, alarma de filtros, alarma de humedad

## Hardware y cableado

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), fuente de alimentación USB-C de 5 V, resistencia de 120 ohmios, cable trenzado y apantallado.

| Atomic RS485 Base | Borne del equipo |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohmios entre los bornes 3 y 4.
- Alimente el Atom Lite por USB-C (5 V). No lleve el bus y los 230 V por el mismo cable.
- Ajuste el equipo como **master con panel de pared (DIP1 ON, DIP2 ON)** y quite y vuelva a dar tensión. Ningún panel de pared en la misma línea, una pasarela por master.

## Instalación

1. En Home Assistant instale **ESPHome Device Builder** y cree un dispositivo nuevo.
2. Sustituya su configuración por [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) y cree `secrets.yaml` a partir de [`secrets.example.yaml`](secrets.example.yaml).
3. La primera vez grabe por USB, después por Wi-Fi.
4. Añada en Home Assistant el dispositivo encontrado «Ambientika Gateway» con la clave API.

**Protección del accionamiento:** el firmware respeta al menos 15 segundos de pausa del motor antes de cada cambio de sentido, antes de apagar y después de cada reinicio. Le rogamos que no cambie `pause_ms`.

## Con o sin nube

La pasarela funciona de forma totalmente local: el equipo está conectado por cable y nada pasa por una nube ni por nuestros servidores.

## Exención de responsabilidad

Esta es una solución de la comunidad, ofrecida sin garantía. Los componentes M5Stack no son accesorios Ambientika y no los suministra SÜDWIND. Los trabajos en la instalación de 230 V debe realizarlos un electricista cualificado. No es necesaria ni está permitida ninguna intervención en el equipo de ventilación.

## Más

- Esta es la guía breve. Todos los ajustes, los valores y la solución de problemas completa están en la [guía en inglés](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Soporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
