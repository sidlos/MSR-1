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
| venku, čeká na kalibraci | tyrkysová |
| právě zkalibrováno | bílá (1 minutu) |

LED začne ukazovat CO2 po 30 s mimo domácí Wi-Fi. Po připojení k ní do 1 s zhasne.

Nad 1100 ppm senzor mimo domov i krátce pípne (dva tóny). Pípá nejvýš jednou za 5 minut, dokud je CO2 nad hranicí.

V zařízení jsou čtyři nastavení:

- **CO2 Travel Light**: LED zapnutá/vypnutá.
- **CO2 Travel Light Brightness**: jas LED 20–100 %, výchozí 50 %.
- **CO2 Travel Buzzer**: pípání zapnuté/vypnuté, třeba na noc. Na LED nemá vliv.
- **CO2 Travel Auto Calibration**: automatická kalibrace venku zapnutá/vypnutá.

## Kalibrace venku

Mimo domov se senzor sám zkalibruje na 420 ppm, když ho vyneseš ven:

1. Nech ho aspoň 10 minut zapnutý uvnitř, kde je CO2 aspoň o 200 ppm vyšší než venku.
2. Bez odpojení od napájení (powerbanka) ho dej rovnou ven, dál od lidí.
3. Asi po 5 minutách senzor pozná, že je venku, a LED začne svítit tyrkysově. Nech ho venku, dokud se nevychladí nebo neohřeje na venkovní teplotu. V zimě to trvá 20–30 minut.
4. Po kalibraci zahraje tři stoupající tóny a LED minutu svítí bíle.

Když ho dřív vrátíš dovnitř, kalibrace se nespustí. Vzdá to i tehdy, když se hodnoty do 40 minut neustálí.

Kalibrace se spustí, jen když platí všechno:

- CO2 bylo předtím 5 minut ustálené a vysoké (dýchnutí na senzor nestačí),
- spadlo nejvýš za 5 minut (větrání je pomalejší),
- potom 5 minut drží v rozmezí 30 ppm a nejvýš 80 ppm od 420 ppm,
- ke kalibraci se navíc za posledních 8 minut CO2 nemění víc než o 1 ppm za minutu a teplota víc než o 0,1 °C za minutu. Teplý senzor totiž venku při chladnutí ještě dlouho ukazuje čím dál méně.

Velmi rychlé větrání průvanem to výjimečně splnit může. Při odchylce nad 80 ppm použij tlačítko **Calibrate SCD40 To 420ppm** na stránce senzoru. Doma se automatická kalibrace nespouští, tu zajišťuje Home Assistant.

## Soubory

- `CO2_Travel_Light.yaml`: samotné CO2 světlo, pípání a kalibrace venku. Barvy a hranice jsou v tabulce `SCALE`.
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
| `co2_buzzer_ppm` | `1100` | nad kolik ppm pípá, `0` = nikdy |
| `co2_buzzer_interval_min` | `5` | nejkratší doba mezi pípnutími v minutách |
| `co2_buzzer_song` | dva tóny | melodie ve formátu RTTTL |
| `co2_autocal_max_offset` | `80` | největší odchylka v ppm, kterou kalibrace venku opraví |
| `co2_autocal_song` | tři tóny | melodie po kalibraci ve formátu RTTTL |
| `co2_light_away_delay_s` | `30` | za kolik sekund mimo domov LED začne ukazovat CO2 |
| `co2_light_home_reboot_min` | `15` | restart, když se doma nepřipojí Home Assistant, `0` = nikdy |

Mimo domov se senzor sám nerestartuje.

## Aktualizace

Tlačítko a entita „Firmware Update“ od Apolla tu nejsou, firmware se z nich tedy nedá přepsat. Nová verze se instaluje takto:

1. Na GitHubu ve forku **Sync fork** stáhne změny od Apolla.
2. V ESPHome **INSTALL** → **Wirelessly** nahraje novou verzi i s CO2 světlem.
