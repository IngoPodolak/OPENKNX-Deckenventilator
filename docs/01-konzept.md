# 1. Konzept

## Ausgangslage

- DC-Deckenventilatoren wie der CREATE Windcalm sind leise, stufenlos bzw. 6-stufig und günstig,
  werden aber nur über Tuya-WLAN (Cloud/App) und eine RF-Fernbedienung gesteuert.
- WLAN an der Decke ist oft schwach → Verbindungsabbrüche. In einer KNX-Installation ist WLAN
  zudem unerwünscht.
- Bisherige KNX-Lösungen laufen meist **nicht nativ**, sondern über Home Assistant / LocalTuya als Brücke.

## Lösung

Das Tuya-WLAN-Modul (beim Windcalm ein **WBR3**, Realtek RTL8720CF) wird durch ein OpenKNX-Gerät ersetzt:

1. Das OpenKNX-Gerät meldet sich bei der Motorsteuerung wie das Original-Modul an
   (Heartbeat, Produktinfo, Arbeitsmodus, „WLAN verbunden“).
2. Es liest die Statusmeldungen der Motorsteuerung (auch nach Bedienung per Fernbedienung)
   und sendet sie als KNX-Telegramme.
3. KNX-Telegramme werden in Tuya-Datenpunkt-Befehle übersetzt.

## Ziele

- Ein/Aus, 6 Stufen, Drehrichtung (Sommer/Winter), Timer, ggf. Licht (Ein/Aus, Helligkeit, Farbtemperatur)
- Saubere Rückmeldungen (Status-KOs), auch bei Bedienung über die Fernbedienung
- Universell: Datenpunkt-Nummern und -Typen per ETS-Parameter einstellbar, Profile für bekannte Modelle
- Optional: Piepser abschaltbar (falls Datenpunkt vorhanden)

## Nicht-Ziele (vorerst)

- Kein WLAN, keine Cloud, kein Tuya-Pairing
- Kein Ersatz der Motorsteuerung selbst
