# 4. Datenpunkte CREATE Windcalm

Quelle: tuya-local Gerätedefinitionen `windcalm_fan.yaml` bzw. `windcalm_fan_with_light.yaml`
und das ESPHome-Projekt esphome-create-wind-calm. **Am echten Gerät noch zu verifizieren**
(z. B. UART mitschneiden oder Statusmeldungen nach `0x08` auslesen).

## Ventilator (Variante ohne Licht)

| DP | Typ | Bedeutung | Werte |
|---|---|---|---|
| 60 | bool | Ein/Aus | true / false |
| 62 | value | Stufe | 1–6 |
| 63 | enum/string | Drehrichtung (Sommer/Winter) | z. B. `forward` / `reverse` – genaue Werte prüfen |
| 64 | value | Timer (Countdown) | 0–540 min |
| 66 | bool | Signalton (Piepser) | optional, nicht bei allen Geräten |

**Hinweis Timer (DP 64):** Laut ESPHome-Projekt schaltet der Timer den Ventilator aus, **ohne Rückmeldung**
an das Modul; danach reagiert das Gerät erst wieder nach Einschalten per Fernbedienung. Empfehlung dort:
Timer im Modul selbst bauen statt DP 64 zu nutzen. → In der KNX-Applikation eigenen Timer vorsehen.

## Licht (Variante mit Licht, ähnliche Tuya-Ventilatoren)

Bei verwandten Geräten (z. B. Eglo-Definition in tuya-local) liegen die Licht-Datenpunkte so – für den
Windcalm mit Licht **prüfen**:

| DP | Typ | Bedeutung | Werte |
|---|---|---|---|
| 20 | bool | Licht Ein/Aus | |
| 22 | value | Helligkeit | 10–1000 |
| 23 | value | Farbtemperatur | 0–1000 (≈ 3000–5000 K) |
| 26 | value | Licht-Timer | Sekunden |
