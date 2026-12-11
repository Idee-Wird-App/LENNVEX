# LENNVEX

**Deutsch** · [English](README.en.md)

**Android-App für Offline-Transkription und -Übersetzung · In Entwicklung bei IdeeWirdApp**

LENNVEX soll gesprochene Inhalte auf Android direkt auf dem Gerät in Text umwandeln und übersetzen. Persönliche Aufnahmen und Texte sollen für diese Verarbeitung auf dem Gerät bleiben.

## Entwicklungstagebuch

### 10. Dezember 2026 · QA-Builds 0041 bis 0057

- **Videoplayer und Bedienung (0041–0046).** Die Starttaste ist größer, der Fortschritt steht direkt darunter. Erweiterte Einstellungen sind übersichtlicher gruppiert. Kurze Hinweise erklären das Erkennungsprofil und die Optionen für die Übersetzung.
- **Lokale Übersetzung (0047–0048).** Der Videoplayer bietet für die Gesamtübersetzung 150 Index-Zielsprachen und Sprachvarianten an. Auf dem Galaxy A54 haben wir Deutsch, Französisch, Filipino und Afrikaans als Zielsprachen ausprobiert. Index übersetzte in weiteren Gerätetests Text aus einer Datei, erkannten Text aus einem Bild und ein Testdiktat.
- **Glasdesign und Hilfe (0049–0057).** Kamera, Mikrofon und Übersetzen haben ebenso wie die übrige Navigation einheitliche 3D-Glas-Symbole. „Foto“ führt zur Texterkennung. Im Player wechseln Play und Pause auf derselben Taste. Das Dreieck unten rechts lässt sich ziehen, um das Videofenster anzupassen. Vollbild lässt sich über die Mediensteuerung öffnen. In der Projektübersicht und am Player erklären kleine Info-Symbole die Bedienung. Sie lassen sich in den Einstellungen ausblenden.

**Gerätetest mit QA 0057.** Wir haben eine 41 Sekunden lange Filmszene transkribiert und ins Deutsche übersetzt. Nach einem App-Neustart ließen sich Video und beide Texte wieder öffnen. Die exportierte TXT-Datei stimmte bytegenau mit der gespeicherten Übersetzung überein. Bei einem zweiten Video haben wir Original und Übersetzung als Untertitel angezeigt und als zwei SRT-Dateien mit identischen Zeitfenstern exportiert. Bei diesem 32 Sekunden langen Testdialog war der Gesamttext nach rund 65 Sekunden sichtbar, die Untertitel nach rund 71 Sekunden.

### 10. Dezember 2026 · QA-Build 0040

Das neue Menü „Optionen“ im Videoplayer bietet nach der Dateiauswahl drei Wege: Text transkribieren, mit Übersetzung weiterarbeiten oder Video-Untertitel anzeigen. Die passenden Einstellungen erscheinen nach der Auswahl. Eine gemeinsame Starttaste löst die Verarbeitung aus, ein Balken zeigt den Fortschritt.

Im Gerätetest erreichten sowohl die Transkription mit automatischer Spracherkennung als auch die Übersetzung eines gespeicherten englischen Transkripts ins Deutsche 100 Prozent.

### 9. Dezember 2026 · QA-Builds 0038 und 0039

Wir haben ein englisches Video eingelesen, transkribiert und deutsche Untertitel erzeugt. Im Player ließen sich Original und Übersetzung einzeln oder zusammen anzeigen. Die gespeicherte Arbeit ließ sich nach einem App-Neustart wieder öffnen.

Nach einer Überarbeitung des Exportdialogs konnten wir Original und Übersetzung getrennt als SRT speichern. Die Zeitfenster stimmten in beiden Dateien überein.

### 30. November 2026

Wir haben die Lesbarkeit in der Texterkennung (OCR) und der Übersetzungsansicht verbessert. Im Flugmodus wurde eine englische Audioaufnahme auf dem Gerät transkribiert, ins Deutsche übersetzt, gespeichert und als Text exportiert.

### 27. November 2026

Wir haben die öffentliche Projektseite mit der ersten Player-Vorschau veröffentlicht und die überarbeiteten Schaltflächen im Nano-Glass-Stil auf einem Android-Gerät begutachtet.

## Als Nächstes

Als Nächstes prüfen wir, wie sich überflüssige Untertitel in stillen Abschnitten vermeiden lassen. Danach messen wir die Wartezeit erneut mit demselben Dialog. Weitere Dialoge und Sprachrichtungen folgen.

## Erste App-Vorschau vom 27. November 2026

<img src="lennvex-player-vorschau.png" alt="Bearbeitete Vorschau des LENNVEX-Players im Nano-Glass-Design" width="360">
