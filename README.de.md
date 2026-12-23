[English](README.md) | **Deutsch**

# PDF Direkt Basis

PDF-Seiten zusammenstellen, scannen, drucken und Passbilder machen, direkt auf dem eigenen PC mit Windows 10 oder 11 (64 Bit). Kostenlos und ohne Konto. Ihre Dateien werden nicht ins Internet geschickt.

**[Neueste Version herunterladen](https://github.com/Peyman0117/PDF-Direkt-Basis/releases/latest)**

![Bereich Seiten: fünf Seiten aus vier PDF-Dateien in einer Übersicht, Seite 3 ist markiert](screenshots/seiten-uebersicht.png)

## Neu in 2.3.0

### Hintergrund entfernen

Die Person oder der Gegenstand bleibt. Dahinter kommt Weiß, Hellgrau, Hellblau, eine eigene Farbe oder nichts. Reste nimmt ein Pinsel weg, fehlende Stellen holt er zurück. Das geht für Passbilder, ganze Fotos, Seiten und Ebenen.

![Porträt vor einer Wand mit Regal und Fenster, daneben dasselbe Porträt vor hellblauem Hintergrund](screenshots/hintergrund-entfernen.png)

Beim ersten Mal lädt die App dafür nach Rückfrage einen Zusatz (42 MB) von GitHub. Danach geht es ohne Internet.

### Ebenen

Bilder und Seiten frei auf ein Blatt legen, zuschneiden und in jedem Winkel drehen. Praktisch für Vorder- und Rückseite eines Ausweises auf einer Seite.

![Vorder- und Rückseite eines Musterausweises liegen als zwei Ebenen auf einem A4-Blatt](screenshots/ebenen.png)

### Scan aufhellen

Graues Papier wird weiß, Schatten und dunkle Ränder verschwinden, Stempel und Fotos bleiben farbig. Vorher und nachher vergleichen Sie, bevor Sie es übernehmen.

![Fenster Scan aufhellen: links der graue Scan, rechts das Ergebnis mit weißem Papier](screenshots/scan-aufhellen.png)

### Außerdem

- Foto: frei zuschneiden, Farben automatisch verbessern, Wärme einstellen
- Aufteilen mit Scheren zwischen den Seiten, Ausgabe als ZIP
- Scannen: leere Seiten werden erkannt, nach einem Papierstau bleiben die eingelesenen Seiten erhalten
- Fotos vom Handy über einen QR-Code holen
- Sprachen: Deutsch, Englisch, Türkisch und Russisch
- Leisten und Fenster passen jetzt auch auf kleine Laptop-Bildschirme

Alle Änderungen stehen bei den [Releases](https://github.com/Peyman0117/PDF-Direkt-Basis/releases).

## Passbilder drucken

Format wählen, Gesicht an der Schablone ausrichten, Druckbogen drucken. Auf ein Fotopapier 10 × 15 cm passen sechs Passbilder mit Schnittmarken.

![Druckbogen mit sechs gleichen Passbildern auf Fotopapier 10 × 15 cm](screenshots/druckbogen.png)

## Rechtsklick im Explorer

PDFs oder Bilder markieren, Rechtsklick, „PDF Direkt Basis“: zusammenführen, verkleinern oder umwandeln, ohne die App zu öffnen. Unter Windows 11 steht das Menü unter „Weitere Optionen anzeigen“.

![Rechtsklick-Menü im Explorer mit dem Untermenü PDF Direkt Basis](screenshots/rechtsklick-menue.png)

Beim Verkleinern wählen Sie Auflösung und Bildqualität. Die kleinere Kopie liegt im selben Ordner, das Original bleibt erhalten.

<img src="screenshots/verkleinern.png" alt="Fenster Verkleinern mit Auflösung und Bildqualität" width="420">

## Installieren

1. Unter **[Releases](https://github.com/Peyman0117/PDF-Direkt-Basis/releases/latest)** die Datei `PDF-Direkt-Basis-Setup-….exe` herunterladen.
2. Meldet der Browser „wird selten heruntergeladen“: **… → Beibehalten**.
3. Setup starten. Erscheint „Der Computer wurde durch Windows geschützt“: **Weitere Informationen → Trotzdem ausführen**. Die Meldung kommt, weil das Setup nicht digital signiert ist.
4. Im Installations-Assistenten „Nur für mich“ übernehmen. Dann sind keine Administratorrechte nötig, auch nicht für Updates.

## Updates

Die installierte App sucht kurz nach dem Start und danach alle sechs Stunden nach neuen Versionen und lädt sie im Hintergrund. Installiert wird nach „Jetzt neu starten“ oder beim nächsten Schließen.

## Quellcode und freie Software

Hier liegen die Beschreibung und die Downloads. Der Quellcode der App ist nicht veröffentlicht.

Die App benutzt freie Software, zum Beispiel [PDFium](https://pdfium.googlesource.com/pdfium/) für die Seitenvorschau und [ONNX Runtime](https://onnxruntime.ai) für „Hintergrund entfernen“. Die Hinweise zu den Lizenzen werden mit der App installiert, im Ordner `resources\licenses`.

Die Dokumente, Ausweise und Personen in den Bildern sind erfunden und gezeichnet.
