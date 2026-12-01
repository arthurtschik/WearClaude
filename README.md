# WearClaude

Eine kleine **Wear-OS-App**, die auf der Uhr zeigt, woran Claude-Code-Sessions gerade arbeiten:

- Liste der laufenden Sessions mit Status: *arbeitet*, *wartet auf dich*, *fertig*
- Fortschritt in Prozent, berechnet aus Claudes Aufgabenliste (z. B. 4 von 7 erledigt = 57 %)
- Nachrichtenverlauf zum Durchscrollen, auch mit der Krone
- kurzes Vibrieren, wenn eine Session fertig wird oder auf dich wartet, solange die App offen ist

Privates Hobbyprojekt aus den „Tschik Apps“. Der Quellcode ist nicht öffentlich. Hier liegen nur die fertigen Releases.

## Download

Die neueste Version gibt es immer unter
**[Releases → WearClaude.apk](https://github.com/arthurtschik/WearClaude/releases/latest/download/WearClaude.apk)**.
Daneben liegt eine `.sha256`-Datei, mit der man prüfen kann, ob die Datei unverändert ist.

## Installation auf der Uhr

1. Auf der Uhr: **Einstellungen → System → Info** (je nach Uhr auch „Über die Uhr“) und dort **7× auf die Build-Nummer** tippen. Danach gibt es die **Entwickleroptionen**.
2. In den Entwickleroptionen **ADB-Debugging** und **Debugging über WLAN** einschalten. Uhr und Handy müssen im selben WLAN sein.
3. Die APK installieren:
   - **vom Android-Handy** mit einer App wie *Bugjaeger* oder *Wear Installer 2*, oder
   - **vom PC** mit `adb connect <IP:Port>` und danach `adb install WearClaude.apk`.

## Updates

Ab Version 1.1.0 sucht die App selbst nach neuen Versionen. Gibt es eine, steht oben in der Liste **„Update installieren“**.
Vor der Installation prüft die App Prüfsumme, Paketname, Versionsnummer und Signatur. Beim ersten Update fragt die Uhr
einmalig, ob WearClaude Apps installieren darf.

## Funktionsweise

Claude Code meldet seine Ereignisse über Hooks an einen eigenen, passwortgeschützten Relay-Server (Cloudflare Worker).
Die Uhr wird einmalig über einen sechsstelligen Code mit diesem Server gekoppelt und fragt ihn ab, solange die App geöffnet ist.
Es gibt keine Werbung und kein Tracking. Die Daten liegen ausschließlich auf dem eigenen Relay-Server.
