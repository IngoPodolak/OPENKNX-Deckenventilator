# OpenKNX Deckenventilator

Deckenventilatoren mit Tuya-WLAN-Modul **nativ an KNX** anbinden – ohne WLAN, ohne Cloud.

Viele DC-Deckenventilatoren (z. B. **CREATE Windcalm**) bestehen aus einer Motorsteuerung mit eigenem
Mikrocontroller (MCU) und einem steckbaren bzw. aufgelöteten Tuya-WLAN-Modul. Beide sprechen über eine
serielle Leitung (UART) das **Tuya-MCU-Protokoll**. Dieses Projekt ersetzt das WLAN-Modul durch ein
OpenKNX-Gerät, das dasselbe Protokoll spricht und die Ventilatorfunktionen als KNX-Kommunikationsobjekte
bereitstellt.

> **Status:** Konzept / Sammlung von Wissen. Noch keine Firmware.

## Idee in einem Bild

```
 KNX-Bus ──► OpenKNX UP1-GW-UART ──UART (Tuya-MCU, 9600 8N1)──► Motorsteuerung (MCU) ──► DC-Motor / Licht
                (statt WBR3)                                      ▲
                                                                  └── RF-Fernbedienung bleibt nutzbar
```

## Bausteine

| Baustein | Was | Stand |
|---|---|---|
| Hardware | [OpenKNX UP1 UART Gateway (UP1-GW-UART)](https://knx-user-forum.de/forum/projektforen/openknx/2085279-hardware-openknx-up1-uart-gateway-up1-gw-uart) – vorhandene Hardware, keine Änderung nötig | vorhanden |
| Firmware | OpenKNX-Applikationsmodul „Tuya-MCU“ (Protokoll + Abbildung Datenpunkte ↔ KOs) | offen |
| ETS-Applikation | Parameter je Datenpunkt, Profile für bekannte Ventilatoren | offen |

## Dokumentation

1. [Konzept](docs/01-konzept.md)
2. [Hardware & Anschluss](docs/02-hardware.md)
3. [Tuya-MCU-Protokoll](docs/03-tuya-mcu-protokoll.md)
4. [Datenpunkte CREATE Windcalm](docs/04-datenpunkte-windcalm.md)
5. [Geplante KNX-Applikation](docs/05-knx-applikation.md)
6. [Offene Punkte & Fahrplan](docs/06-fahrplan.md)

## Bezug zu bestehenden OpenKNX-Projekten

Grundsatz: **vorhandene OpenKNX-Hardware und -Module nutzen**, nur das Fehlende ergänzen.

- Hardware: UP1-GW-UART (Ing-Dom) – galvanisch getrennte UART-Schnittstelle, Sekundärseite wird vom
  angeschlossenen Gerät versorgt. Erster Einsatzzweck dort: Klima-Splitgeräte.
- Vor dem Start klären, ob die bestehende Klima-Applikation für das UP1-GW-UART auf einem allgemeinen
  UART-Grundgerüst aufbaut, an das ein Tuya-MCU-Protokoll angehängt werden kann.
- Logik, Zeitschaltuhren usw. kommen aus dem OpenKNX-Logikmodul.

## Quellen

- ESPHome-Umbau Create Wind Calm: <https://github.com/christiaanderidder/esphome-create-wind-calm>
- ESPHome Tuya-MCU-Komponente: <https://esphome.io/components/tuya.html>
- tuya-local Gerätedefinition `windcalm_fan.yaml`: <https://github.com/make-all/tuya-local>
