# 6. Offene Punkte & Fahrplan

## Schritt 1 – Klären (ohne Löten)
- [ ] Bei Ing-Dom / im OpenKNX-Forum: Baut die Klima-Applikation des UP1-GW-UART auf einem allgemeinen
      UART-Grundgerüst auf? Gibt es schon ein Tuya-MCU-Modul?
- [ ] Platz in der Motorabdeckung des Windcalm prüfen, Fotos der Tochterplatine (WBR3) machen.

## Schritt 2 – Protokoll am echten Gerät
- [ ] UART zwischen WBR3 und MCU mitschneiden (Logic Analyzer / USB-UART im Lesemodus)
- [ ] Datenpunkte und Werte (insb. Drehrichtung, Licht) bestätigen → `04-datenpunkte-windcalm.md` aktualisieren

## Schritt 3 – Firmware
- [ ] OpenKNX-Modul „Tuya-MCU“: Rahmen senden/empfangen, Anlauf, Heartbeat, DP-Tabelle
- [ ] Abbildung DP ↔ KO, Profile, eigener Timer
- [ ] ETS-Applikation

## Schritt 4 – Test
- [ ] Testaufbau am Bestands-Ventilator (Wohnzimmer)
- [ ] Langzeittest, Verhalten bei Fernbedienung, Busspannungsausfall, Netzausfall

## Später
- [ ] Prüfen, ob Tuya-Klimageräte (Split) mit demselben Modul angebunden werden können
- [ ] Serie für 2–3 Ventilatoren im Neubau
