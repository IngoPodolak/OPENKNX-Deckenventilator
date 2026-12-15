# 3. Tuya-MCU-Protokoll (Kurzfassung)

Serielles Protokoll zwischen WLAN-Modul („Modul“) und Gerät-MCU („MCU“).
Referenzumsetzung: ESPHome-Komponente `tuya` (Quellcode gut lesbar), offizielle Tuya-Doku „Serial Port Protocol“.

## Leitung

- **9600 Baud, 8N1** (beim Windcalm laut ESPHome-Projekten 9600)

## Rahmenaufbau

| Byte | Inhalt |
|---|---|
| 0–1 | Header `0x55 0xAA` |
| 2 | Version (Modul→MCU meist `0x00`, MCU→Modul `0x03`) |
| 3 | Befehl |
| 4–5 | Datenlänge (Big Endian) |
| 6… | Daten |
| letztes | Prüfsumme = Summe aller vorherigen Bytes mod 256 |

## Wichtige Befehle

| Befehl | Richtung | Bedeutung |
|---|---|---|
| `0x00` | Modul → MCU | Heartbeat (Antwort enthält `0x00` beim ersten Mal, danach `0x01`) |
| `0x01` | Modul → MCU | Produktinfo abfragen (JSON mit Produkt-ID) |
| `0x02` | Modul → MCU | Arbeitsmodus abfragen (wer steuert WLAN-LED/Reset-Taste) |
| `0x03` | Modul → MCU | WLAN-Status melden (→ „verbunden mit Cloud“ = `0x04` melden, damit die MCU normal arbeitet) |
| `0x06` | Modul → MCU | Datenpunkt setzen (Befehl) |
| `0x07` | MCU → Modul | Datenpunkt-Status melden |
| `0x08` | Modul → MCU | Alle Datenpunkte abfragen |
| `0x1C` | MCU → Modul | Lokale Zeit anfordern (optional beantworten) |

## Datenpunkt-Format (in `0x06` / `0x07`)

| Feld | Größe | Inhalt |
|---|---|---|
| DP-ID | 1 | Nummer des Datenpunkts |
| Typ | 1 | `0x00` raw, `0x01` bool, `0x02` value (int32 BE), `0x03` string, `0x04` enum, `0x05` bitmap |
| Länge | 2 | Länge des Werts (BE) |
| Wert | n | |

## Anlauf (Initialisierung) – wie das Original-Modul

1. Heartbeat senden, bis die MCU antwortet
2. Produktinfo `0x01`
3. Arbeitsmodus `0x02`
4. WLAN-Status `0x03` → „verbunden“ melden
5. Alle Datenpunkte abfragen `0x08`
6. Danach Heartbeat ca. alle 10–15 s

**Bekanntes Problem (aus ESPHome):** Werden beim Start nicht alle Statusmeldungen verarbeitet, fehlt z. B.
die Stufe – sauberes Einlesen aller `0x07`-Meldungen nach `0x08` ist wichtig.
