# LENNVEX

**Deutsch** · [English](README.en.md)

**Android-App für Offline-Transkription und -Übersetzung · In Entwicklung bei IdeeWirdApp**

LENNVEX soll gesprochene Inhalte auf Android direkt auf dem Gerät in Text umwandeln und übersetzen. Persönliche Aufnahmen und Texte sollen für diese Verarbeitung auf dem Gerät bleiben.

## Entwicklungstagebuch

### 23. Dezember 2026 · Warum ein Datum zwei Spalten durcheinanderbrachte

Auf einem Werkstattblatt standen zwei Aufträge nebeneinander. Beim Lesen sprang der Text mitten im Satz zum anderen Auftrag. Der Auslöser stand viel weiter oben. Ein Teil des Datums sah für unsere Software wie ein Preis aus. Daraufhin übersprang sie die Spaltensortierung für das ganze Blatt.

In der Android-Testversion DualScan E prüfen wir die Anordnung der Textblöcke jetzt abschnittsweise. Bei einzelnen Zeichen schauen wir genauer hin. So hilft der schräge Strich in einem Ø dabei, eine Durchmesserangabe von einer Null zu unterscheiden.

Auf einem Samsung Galaxy A54 stimmten die Texte aller sieben Testfotos mit der Vorlage überein, nachdem wir Leerraum und Zeilenumbrüche vereinheitlicht und die Lesereihenfolge der Vorlage berücksichtigt hatten. Die Texterkennung dauerte insgesamt 59,5 statt 51,4 Sekunden. Das entspricht rund einer zusätzlichen Sekunde pro Seite.

Diese sieben Aufnahmen haben uns auch bei der Entwicklung geholfen. Als Nächstes prüfen wir die unveränderte Testversion mit neuen Schriften, Zahlen, Tabellen und Spalten.

### 19. Dezember 2026 · Wie viel Arbeit lässt sich bei der Übersetzung sparen?

Bei einem Foto mit zwölf Textabschnitten gab LENNVEX dem Übersetzer zwölfmal dieselbe Anweisung. Wir haben ausprobiert, ob das Smartphone den Anfang einmal berechnen und für die folgenden Abschnitte wiederverwenden kann. Den Zustand speichern wir im Arbeitsspeicher, bevor der erste Text aus dem Dokument dazukommt. Nach dem Dokument geben wir ihn wieder frei.

Im Vergleich auf einem Samsung Galaxy A54 sank die mittlere Wartezeit für ein Foto von rund 69 auf 52 Sekunden. Bei sechs Fotos waren es rund 172 statt 230 Sekunden. Je Variante haben wir zweimal gemessen. Alle 110 Antworten der optimierten Variante stimmten mit der bisherigen Ausgabe überein. Das schließt auch bekannte Fehler ein. Die Zeiten stammen aus dem R54-Versuch mit denselben Testfotos und gelten für Deutsch nach Polnisch.

Eine kürzere Anweisung war teilweise schneller, änderte aber auch Übersetzungen. Deshalb behalten wir die vollständige Anweisung. Bei drei kurzen Texten war die CPU auf diesem Gerät schneller als die getesteten GPU-Varianten.

Die neue Android-Testfassung R55 enthält diese Optimierung und eine Mehrfachauswahl für Fotos. Bis zu zwei Bilder werden gleichzeitig gelesen. Beim Prüfen bleibt die Auswahlreihenfolge erhalten. Die Verarbeitung läuft lokal. Im Gerätetest blieben Miete und Strom nach der Übersetzung den richtigen Beträgen zugeordnet. Die persönliche Abnahme steht noch aus.

### 18. Dezember 2026 · Wenn der richtige Betrag in der falschen Zeile steht

Was passiert, wenn Miete und Strom in einer Tabelle ihre Beträge tauschen? Die Summe stimmt weiterhin. Deshalb prüfen wir in der Android-Testversion auch, ob Bezeichnung und Betrag zusammenbleiben.

Auf dem Galaxy A54 haben wir eigene Dokumentfotos mit und ohne Schatten sowie öffentliche Berliner Preislisten untersucht. Bei einer aufrecht gedrehten Preisliste erkannte die Texterkennung alle zwölf geprüften Preise, gab sie aber getrennt von den Positionsnummern aus. Ein Versuch mit den Zeilenpositionen brachte neun exakte Zuordnungen. Bei drei Nummern wurde ein Punkt als Komma gelesen.

Auch kleine Zeichen wie die Hochzahl in m² und das Komma in einem Geldbetrag testen wir gezielt. Die Verarbeitung läuft lokal auf dem Gerät. Die neue Erkennung ist noch in der Erprobung.

### 17. Dezember 2026 · QA 0067 und die neue OCR-Testversion

Wie liest LENNVEX ein deutsches Formular, wenn das Handy auf Polnisch eingestellt ist? Im simulierten polnischen Gerätekontext schlug die Testversion für deutsche und französische Formulare Polnisch als Übersetzungsziel vor. Die vollständige Übersetzung prüfen wir separat.

Seit QA 0067 erklären einzelne Info-Schaltflächen die OCR-Optionen. Die Fotovorschau zeigt den Zuschnitt vor der Erkennung. Auf dem Galaxy A54 ließen sich 100 lokale OCR-Modelle einschließlich Schriftvarianten öffnen. Bei je einer synthetischen Bildprobe pro Modell erkannte die Automatik 94 Sprachen richtig, ließ drei offen und wählte drei falsch. 52 Texte stimmten nach Vereinheitlichung der Zwischenräume vollständig mit der Vorlage überein.

Bei sechs Kamerafotos gedruckter Testblätter erkannte LENNVEX jeweils Deutsch. Auf einem Blatt mit Schatten standen alle zehn Angaben im Text, aber beim Lesen der ganzen Seite ging die Zuordnung zu den beiden Aufträgen verloren. Die getrennte Verarbeitung der Spalten löste diesen Fall in einem früheren Versuch. Jetzt prüfen wir das Zusammenspiel mit der Sprachautomatik.

### 13. Dezember 2026 · QA-Builds 0061 bis 0066

- **OCR-Optionen und Tests (0061–0062).** Für Fotos, Bilder und PDFs lassen sich Seitenlayout, Schwarz-Weiß-Verfahren und der Auflösungshinweis einstellen. Wir haben unter anderem Otsu und Sauvola auf dem Gerät verglichen.
- **Spaltenvorschau (0063).** Bei geeigneten Vorlagen schlägt LENNVEX eine Trennlinie vor. Sie lässt sich verschieben. Vor der Übernahme kann man den Text der beiden Spalten getrennt prüfen.
- **OCR-Sprachen (0064).** Die Texterkennung läuft lokal und startet in der Einstellung „Automatisch“. Diese deckt derzeit acht Sprachen ab. Über die durchsuchbare Auswahl stehen 100 Sprachmodelle manuell bereit.
- **Bedienung und Glasdesign (0065–0066).** Info-Linsen erklären Sprachauswahl, Start und OCR-Optionen direkt am jeweiligen Knopf. Auch Auswahllisten und Dialoge haben jetzt das LENNVEX-Glasdesign mit heller Schrift. Zwölf automatisierte Gerätetests bestanden auf dem Galaxy A54.

Die Änderungen sind in internen Test-Builds. Weitere Prüfungen mit echten Dokumentfotos stehen noch aus.

### Designvergleich

Der Vorher-Nachher-Vergleich zeigt dieselbe Player-Ansicht. Aus der Kachel „OCR“ ist „Foto“ mit Kamerasymbol geworden. Navigation und Play-Taste verwenden jetzt räumliche Glas-Symbole. Die Info-Linse am Player öffnet eine Erklärung direkt dort, wo sie gebraucht wird.

| Früheres Design | Überarbeitetes Design |
| :---: | :---: |
| <a href="lenvex-design-vorher.webp"><img src="lenvex-design-vorher.webp" alt="Früheres LENNVEX-Design mit flachen Symbolen und der Kachel OCR" width="275"></a> | <a href="lenvex-design-nachher.webp"><img src="lenvex-design-nachher.webp" alt="Überarbeitetes LENNVEX-Design mit Glas-Symbolen, Foto-Kachel und Info-Linse am Player" width="275"></a> |

### 11.–12. Dezember 2026 · QA-Builds 0058 und 0060

- **Stillstellen in Untertiteln (0058).** In einem Referenzdialog wurde ein überflüssiger Hinweis auf Stille entfernt. Die vier gesprochenen Untertitelblöcke und ihre Zeitfenster blieben gleich.
- **Lokale OCR (0060).** Wir haben Tesseract 5.5.5 Fast für gedruckten Text in einem eigenen QA-Build geprüft. Bei den synthetischen Testdokumenten wurden alle 85 regulären PDF-Seiten korrekt verarbeitet.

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

Als Nächstes prüfen wir die Mehrfachauswahl und Übersetzung mit verschiedenen Sprachen, kleinen Maßeinheiten, Kassenbons und mehrspaltigen Dokumenten. Außerdem testen wir Abbrüche und knappen Arbeitsspeicher.

## Erste App-Vorschau vom 27. November 2026

<img src="lennvex-player-vorschau.png" alt="Bearbeitete Vorschau des LENNVEX-Players im Nano-Glass-Design" width="360">
