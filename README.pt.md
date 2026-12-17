🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · **PT** · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# Gateway ESPHome RS485 para Ambientika ADVANCED+ / ADVANCED B+

Controlo local de **Ambientika ADVANCED+** e **ADVANCED B+** no Home Assistant através da interface RS485, com um **M5Stack Atom Lite** e a **M5Stack Atomic RS485 Base**. Sem cloud, sem gateway adicional, cerca de 20 a 25 euros de hardware.

> Tem um **Ambientika SMART** (Wi-Fi)? Use antes a [integração para Home Assistant](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Nota de aplicação AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## O que aparece no Home Assistant

- **Modo de funcionamento:** recuperação de calor, extração, insuflação, pausa do motor, desligado
- **Velocidade:** noite e níveis 1 a 3; **nível de humidade** 1 a 3
- **Boost 20 minutos** (também com o botão do Atom) e **reposição do filtro**
- **Estado da unidade:** crepúsculo, alarme dos filtros, alarme de humidade

## Hardware e cablagem

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), fonte de alimentação USB-C 5 V, resistência de 120 ohm, cabo entrançado e blindado.

| Atomic RS485 Base | Borne da unidade |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohm entre os bornes 3 e 4.
- Alimente o Atom Lite por USB-C (5 V). Não passe o bus e os 230 V no mesmo cabo.
- Defina a unidade como **master com painel de parede (DIP1 ON, DIP2 ON)** e desligue e volte a ligar a alimentação. Nenhum painel de parede na mesma linha, um gateway por master.

## Instalação

1. No Home Assistant instale o **ESPHome Device Builder** e crie um dispositivo novo.
2. Substitua a sua configuração por [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) e crie `secrets.yaml` a partir de [`secrets.example.yaml`](secrets.example.yaml).
3. Na primeira vez grave por USB, depois por Wi-Fi.
4. Adicione no Home Assistant o dispositivo encontrado «Ambientika Gateway» com a chave API.

**Proteção do acionamento:** o firmware respeita pelo menos 15 segundos de pausa do motor antes de cada mudança de sentido, antes de desligar e depois de cada reinício. Pedimos que não altere `pause_ms`.

## Com ou sem cloud

O gateway funciona de forma totalmente local: a unidade está ligada por cabo e nada passa por uma cloud nem pelos nossos servidores.

## Exclusão de responsabilidade

Esta é uma solução da comunidade, disponibilizada sem garantia. Os componentes M5Stack não são acessórios Ambientika e não são fornecidos pela SÜDWIND. Os trabalhos na instalação de 230 V têm de ser realizados por um eletricista qualificado. Não é necessária nem permitida qualquer intervenção na unidade de ventilação.

## Mais

- Este é o guia resumido. Todas as definições, os valores e a resolução de problemas completa estão no [guia em inglês](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Suporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
