# Demo: Online-Bestellsystem für Restaurants

Eine einzelne HTML-Datei, die zeigt, wie Gäste am Handy bestellen und wie die Bestellung in der Küche auf dem Tablet und am Bondrucker ankommt. Kein Server, kein Build-Schritt.

## Öffnen

Einfach `index.html` im Browser öffnen (Doppelklick oder Datei → Öffnen). Alternativ lokal servieren:

    cd demos/online-bestellsystem && python3 -m http.server 8080

und dann http://localhost:8080 aufrufen.

## Was man ausprobieren kann

- **Gast (links):** Online bestellen → Abholung oder Lieferung → Zeitfenster → Speisekarte → Warenkorb → Kasse → Bestellung absenden. Alternativ über „QR-Code am Tisch scannen“.
- **Küche (rechts):** Bestellungen annehmen und den Status weiterschalten. Der Status ändert sich sofort auf dem Handy des Gastes.
- **Speisekarte und Zeiten:** Gerichte ausverkaufen oder Online-Bestellungen pausieren, das wirkt sofort auf den Gast.

## Hinweise

- Alle Namen, Speisen, Preise, Adressen und Öffnungszeiten sind Platzhalter.
- Der QR-Code ist eine Grafik zur Veranschaulichung, kein echter Code.
- Es werden keine Daten gespeichert oder übertragen. „Demo zurücksetzen“ startet neu.
