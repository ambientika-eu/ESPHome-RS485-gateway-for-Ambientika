🌐 [EN](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.it.md) · **FR** · [ES](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.sl.md)

# Passerelle ESPHome RS485 pour Ambientika ADVANCED+ / ADVANCED B+

Commande locale d'**Ambientika ADVANCED+** et **ADVANCED B+** dans Home Assistant via l'interface RS485, avec un **M5Stack Atom Lite** et la **M5Stack Atomic RS485 Base**. Sans cloud, sans passerelle supplémentaire, environ 20 à 25 euros de matériel.

> Vous avez un **Ambientika SMART** (Wi-Fi) ? Utilisez plutôt l'[intégration Home Assistant](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

**Note d'application AN-2026-04 (PDF) :** [Deutsch](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_DE.pdf) · [Italiano](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_IT.pdf) · [English](docs/Ambientika_AN-2026-04_HomeAssistant_ESPHome_AtomLite_EN.pdf)

## Ce qui apparaît dans Home Assistant

- **Mode de fonctionnement :** récupération de chaleur, extraction, insufflation, pause moteur, arrêt
- **Vitesse :** nuit et niveaux 1 à 3 ; **niveau d'humidité** 1 à 3
- **Boost 20 minutes** (aussi avec le bouton de l'Atom) et **réinitialisation du filtre**
- **État de l'unité :** crépuscule, alarme filtres, alarme d'humidité

## Matériel et câblage

M5Stack Atom Lite (ESP32), M5Stack Atomic RS485 Base (A131), alimentation USB-C 5 V, résistance de 120 ohms, câble torsadé et blindé.

| Atomic RS485 Base | Borne de l'unité |
|---|---|
| A | 4 (A) |
| B | 3 (B) |
| GND | 5 (GND) |

- 120 ohms entre les bornes 3 et 4.
- Alimentez l'Atom Lite par USB-C (5 V). Ne faites pas passer le bus et le 230 V dans le même câble.
- Réglez l'unité sur **master avec panneau mural (DIP1 ON, DIP2 ON)** et coupez puis rétablissez son alimentation. Pas de panneau mural sur la même ligne, une passerelle par master.

## Installation

1. Dans Home Assistant, installez **ESPHome Device Builder** et créez un nouvel appareil.
2. Remplacez sa configuration par [`ambientika-atom-lite.yaml`](ambientika-atom-lite.yaml) et créez `secrets.yaml` à partir de [`secrets.example.yaml`](secrets.example.yaml).
3. Flashez par USB la première fois, ensuite par Wi-Fi.
4. Ajoutez dans Home Assistant l'appareil trouvé « Ambientika Gateway » avec la clé API.

**Protection de l'entraînement :** le firmware respecte au moins 15 secondes de pause moteur avant chaque changement de sens, avant l'arrêt et après chaque redémarrage. Merci de ne pas modifier `pause_ms`.

## Avec ou sans cloud

La passerelle fonctionne entièrement en local : l'unité est raccordée par câble, et rien ne passe par un cloud ni par nos serveurs.

## Clause de non-responsabilité

Il s'agit d'une solution communautaire fournie sans garantie. Les composants M5Stack ne sont pas des accessoires Ambientika et ne sont pas fournis par SÜDWIND. Les travaux sur l'installation 230 V doivent être réalisés par un électricien qualifié. Aucune intervention dans l'unité de ventilation n'est nécessaire ni autorisée.

## En savoir plus

- Ceci est le guide abrégé. Tous les réglages, toutes les valeurs et le dépannage complet se trouvent dans le [guide en anglais](https://github.com/ambientika-eu/ESPHome-RS485-gateway-for-Ambientika/blob/main/README.md).
- Assistance : info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)
