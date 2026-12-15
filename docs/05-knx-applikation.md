# 5. Geplante KNX-Applikation

## Kommunikationsobjekte (Vorschlag)

| KO | Name | DPT | Richtung |
|---|---|---|---|
| 1 | Ventilator Ein/Aus | 1.001 | Eingang |
| 2 | Ventilator Status | 1.001 | Ausgang |
| 3 | Stufe | 5.010 (1–6) | Eingang |
| 4 | Stufe Status | 5.010 | Ausgang |
| 5 | Stufe in % | 5.001 | Eingang (auf 1–6 umgerechnet) |
| 6 | Stufe in % Status | 5.001 | Ausgang |
| 7 | Stufe auf/ab | 1.007 | Eingang |
| 8 | Drehrichtung (0 = Sommer, 1 = Winter) | 1.001 / 1.008 | Eingang |
| 9 | Drehrichtung Status | 1.001 | Ausgang |
| 10 | Timer (Minuten) | 7.006 | Eingang (Timer im Gerät, nicht DP 64) |
| 11 | Restzeit Timer | 7.006 | Ausgang |
| 12 | Sperre | 1.003 | Eingang |
| 13 | Verbindung zur Motorsteuerung OK | 1.002 | Ausgang (Störmeldung) |
| 20–25 | Licht Ein/Aus, Status, Helligkeit, Status, Farbtemperatur, Status | 1.001 / 5.001 / 7.600 | optional |

## Parameter (Vorschlag)

- Geräteprofil: *CREATE Windcalm*, *CREATE Windcalm mit Licht*, *Benutzerdefiniert*
- Benutzerdefiniert: DP-Nummer und Typ je Funktion, Anzahl Stufen, Werte für Drehrichtung
- Verhalten nach Busspannungswiederkehr (letzter Zustand / aus / Stufe x)
- Stufe beim Einschalten (letzte / feste Stufe)
- Signalton aus (falls DP vorhanden)
- Zyklisches Senden der Status-KOs
- Diagnose-KO: Rohdaten-Mitschnitt (für unbekannte Geräte)
