# CO2 světlo na cesty (Apollo MSR-1)

Když senzor není na domácí Wi-Fi, RGB LED ukazuje barvou úroveň CO2. Doma LED ovládá Home Assistant jako dřív.

| CO2 (ppm) | LED |
|---|---|
| pod 800 | zelená |
| 800–899 | žlutá |
| 900–999 | oranžová |
| 1000–1299 | červená |
| 1300–1499 | fialová |
| 1500 a víc | fialová, bliká (1 s svítí, 1 s nesvítí) |
| zatím bez měření | modrá |

LED začne ukazovat CO2 po 30 s mimo domácí Wi-Fi. Po připojení k ní do 1 s zhasne.

V zařízení jsou dvě nastavení: **CO2 Travel Light** (zapnuto/vypnuto) a **CO2 Travel Light Brightness** (20–100 %, výchozí 50 %).

## Soubory

- `CO2_Travel_Light.yaml`: samotné CO2 světlo. Barvy a hranice jsou v tabulce `SCALE`.
- `MSR-1_Travel.yaml`: firmware Apolla s CO2 světlem a bez aktualizací od Apolla.

Soubory od Apolla tento fork nemění.

## Použití v ESPHome

```yaml
substitutions:
  co2_light_home_ssid: !secret wifi_ssid

packages:
  msr1: github://sidlos/MSR-1/Integrations/ESPHome/MSR-1_Travel.yaml@main

esphome:
  name: apollo-msr-1-xxxxxx
  name_add_mac_suffix: false

wifi:
  networks:
    - ssid: !secret wifi_ssid
      password: !secret wifi_password
      priority: 10
    - ssid: !secret travel_ssid
      password: !secret travel_password
      priority: 0
```

| Volba (`substitutions`) | Výchozí | Význam |
|---|---|---|
| `co2_light_home_ssid` | povinné | název domácí Wi-Fi |
| `co2_light_alert_ppm` | `1500` | od kolika ppm LED bliká, `0` = nikdy |
| `co2_light_away_delay_s` | `30` | za kolik sekund mimo domov LED začne ukazovat CO2 |
| `co2_light_home_reboot_min` | `15` | restart, když se doma nepřipojí Home Assistant, `0` = nikdy |

Mimo domov se senzor sám nerestartuje.

## Aktualizace

Tlačítko a entita „Firmware Update“ od Apolla tu nejsou, firmware se z nich tedy nedá přepsat. Nová verze se instaluje takto:

1. Na GitHubu ve forku **Sync fork** stáhne změny od Apolla.
2. V ESPHome **INSTALL** → **Wirelessly** nahraje novou verzi i s CO2 světlem.
