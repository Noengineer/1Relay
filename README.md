# 1Relay – Ausgangstest mit WLAN-OTA

## Funktion

Ein Testsketch, der GPIO26, GPIO27 und GPIO16 in einer festen Schleife schaltet.
Über WLAN lassen sich anschließend Firmware-Updates mit ArduinoOTA einspielen.
Die konkrete Zuordnung zu Relais hängt von der angeschlossenen Platine ab.

| Phase | GPIO26 | GPIO27 | GPIO16 | Dauer |
|---|---|---|---|---|
| 1 | HIGH | LOW | HIGH | 1 s |
| 2 | LOW | HIGH | LOW | 1 s |
| 3 | LOW | LOW | LOW | 0,1 s |

## Hardware

- ESP32-Board mit zugänglichen GPIO26, GPIO27 und GPIO16.
- Passendes Relaisboard mit Treiberstufen für 3,3-V-Steuersignale oder LEDs
  mit Vorwiderständen zum Beobachten der Ausgänge.
- Zur Relaisplatine passende Stromversorgung, gemeinsame Signalmasse und
  USB-Datenkabel für das erste Aufspielen.
- WLAN für OTA-Updates.

## Einrichtung

1. `sketches/relay_test/relay_test.ino` mit ESP32-Arduino-Core **2.0.17** öffnen.
   WiFi und ArduinoOTA sind im Core enthalten; zusätzliche Bibliotheken sind
   nicht erforderlich.
2. Neben dem Sketch `credentials.example.h` nach `credentials.h` kopieren.
   `mySSID`, `myPASSWORD` und ein separates `myOTAPASSWORD` mit mindestens
   zwölf Zeichen eintragen.
3. Das Board zunächst über USB programmieren. Im seriellen Monitor mit
   **9600 Baud** erscheinen Netzwerkstatus und die Testphasen line1/line2.
4. Die Ausgangsfolge startet nach dem WLAN-Verbindungsaufbau. Bei leerer SSID
   bleibt OTA deaktiviert, der Ausgangstest läuft trotzdem; mit falschen
   WLAN-Daten wartet die Verbindung und der Sketch startet erneut.
5. Für spätere Updates den Netzwerkport `Relay1-<Suffix>` in der Arduino-IDE
   wählen und das OTA-Passwort verwenden. Der Suffix wird aus der Gerätekennung
   gebildet. HIGH/LOW vor dem Anschluss einer Last mit der Relaislogik abgleichen.

## Datenschutz und Änderungen

Persönliche Geräteadressen, alte Zugangsdaten und Fotohintergründe gehören nicht ins Repository. Der TFT-Sender verwendet neutrale Statusanzeigen. Lokale Konfiguration wird durch `.gitignore` ausgeschlossen. Vor einem Commit `python tools/check_privacy.py` ausführen. Die Prüfung deckt häufige Muster ab und ersetzt keine vollständige Sicherheitsprüfung.

Neue Commits trennen Konfigurationsschutz (`fix`), Ordnerstruktur (`refactor`) und Dokumentation (`docs`). Historische Bereinigung ändert Commit-IDs; vorhandene Arbeitskopien erst nach Abstimmung neu klonen oder gezielt umstellen. Private Sicherungen gehören niemals auf GitHub.
