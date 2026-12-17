🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · **IT** · [FR](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# Gateway ESPHome RS485 per Ambientika ADVANCED+ / ADVANCED B+

Controllo locale di **Ambientika ADVANCED+** e **ADVANCED B+** in Home Assistant tramite l'interfaccia RS485, con un **M5Stack Atom Lite** e la **M5Stack Atomic RS485 Base**. Senza cloud, senza gateway aggiuntivi, circa 20-25 euro di hardware.

> Avete un **Ambientika SMART** (Wi-Fi)? Usate invece l'[integrazione per Home Assistant](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Nota applicativa AN-2026-04 (PDF):** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Cosa compare in Home Assistant

- **Modalità di funzionamento:** recupero di calore, espulsione, immissione, pausa motore, spento
- **Velocità:** notte e livelli da 1 a 3; **livello di umidità** da 1 a 3
- **Boost 20 minuti** (anche con il pulsante sull'Atom) e **reset filtro**
- **Stato dell'unità:** crepuscolo, allarme filtri, allarme umidità

## Hardware e cablaggio

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), alimentatore USB-C 5 V, resistenza da 120 ohm, cavo intrecciato e schermato.

| Atomic RS485 Base | Morsetto dell'unità |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohm tra i morsetti 3 e 4.
- Alimentate l'Atom Lite tramite USB-C (5 V). Non posate il bus e la 230 V nello stesso cavo.
- Impostate l'unità su **master con pannello a parete (DIP1 ON, DIP2 ON)** e togliete e ridate tensione. Nessun pannello a parete sulla stessa linea, un gateway per ogni master.

## Installazione

1. In Home Assistant installate **ESPHome Device Builder** e create un nuovo dispositivo.
2. Sostituite la sua configurazione con [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) e create `secrets.yaml` da [`secrets.example.yaml`](secrets.example.yaml).
3. La prima volta programmate via USB, poi via Wi-Fi.
4. Aggiungete in Home Assistant il dispositivo trovato «Ambientika Gateway» con la chiave API.

**Protezione dell'azionamento:** il firmware rispetta almeno 15 secondi di pausa motore prima di ogni cambio di direzione, prima dello spegnimento e dopo ogni riavvio. Vi preghiamo di non modificare `pause_ms`.

## Con o senza cloud

Il gateway funziona interamente in locale: l'unità è collegata via cavo e nulla passa da un cloud o dai nostri server.

## Esclusione di responsabilità

Questa è una soluzione della community, fornita senza garanzia. I componenti M5Stack non sono accessori Ambientika e non sono forniti da SÜDWIND. I lavori sull'impianto a 230 V devono essere eseguiti da un elettricista qualificato. Non è necessario né consentito alcun intervento sull'unità di ventilazione.

## Altro

- Questa è la guida breve. Tutte le impostazioni, i valori e la risoluzione dei problemi completa si trovano nella [guida in inglese](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Assistenza: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
