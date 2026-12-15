# 2. Hardware & Anschluss

## OpenKNX UP1 UART Gateway (UP1-GW-UART)

- Universelle Schnittstelle zu Geräten mit interner UART-Schnittstelle (Ing-Dom, OpenKNX).
- UART **galvanisch vom KNX getrennt**; die Sekundärseite wird vom angeschlossenen Gerät versorgt.
- Formfaktor UP1 (Unterputz-Größe).
- Hardware-Details (KiCad, Schaltplan) im UP1-Repo der OpenKNX-Organisation.
- Forum: <https://knx-user-forum.de/forum/projektforen/openknx/2085279-hardware-openknx-up1-uart-gateway-up1-gw-uart>

## Seite Ventilator (CREATE Windcalm)

Nach dem ESPHome-Umbau-Projekt (christiaanderidder/esphome-create-wind-calm):

- Das WBR3 sitzt auf einer **Tochterplatine**, die an die Motorsteuerung angeschlossen ist.
- Relevante Signale: **VCC (3,3 V), GND, TXD, RXD**.
- Die Motorsteuerung meldet Änderungen per RF-Fernbedienung über UART an das Modul
  → Rückmeldungen auch ohne direkte Verbindung zum RF-Empfänger.
- Hinweis aus dem Projekt: Ein lauter Piepser ist verbaut (ggf. abschaltbar per Datenpunkt 66, siehe Datenpunkte).

## Anschluss (geplant)

| UP1-GW-UART (Sekundärseite) | Ventilator (Pad des WBR3) |
|---|---|
| VCC | 3,3 V |
| GND | GND |
| RX | TXD des Moduls ↔ Leitung zur MCU prüfen (TX/RX ggf. kreuzen) |
| TX | RXD des Moduls |

**Vorher prüfen / messen:**

- [ ] Spannungspegel UART (3,3 V erwartet) und ob die 3,3-V-Versorgung der Motorsteuerung die
      Sekundärseite des Gateways zuverlässig versorgt (WBR3 mit WLAN zieht mehr als das Gateway → sollte reichen).
- [ ] Bezeichnung TX/RX auf der Tochterplatine aus Sicht Modul oder MCU?
- [ ] WBR3 entfernen (auslöten) **oder** Tochterplatine komplett ersetzen – es darf nur ein Teilnehmer
      mit der MCU sprechen.
- [ ] Platz: passt das UP1-Gerät in die Motorabdeckung? Sonst in die Deckendose, 4-adrige Leitung zum Ventilator.
- [ ] Löten: Beim WBR3-Tausch wurden in einem Fall Pads beschädigt → vorsichtig, ggf. Tochterplatine nachbauen.

## Neubau

- An jede Ventilatorposition **KNX-Buskabel und 230 V Dauerstrom**.
- Tiefe Deckendose mit Platz für das UP1-Gerät.
