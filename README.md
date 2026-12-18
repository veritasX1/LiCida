<p align="center">
  <img src="docs/bilder/symbol.svg" width="112" alt="">
</p>

<h1 align="center">LiCida</h1>

<p align="center">
  <b>Zeichnen mit Kamera und Vorlage – die Idee der Camera Lucida, für Android.</b><br>
  Android · offline · ohne Internetberechtigung · ohne Käufe · GPL-3.0<br>
  <a href="https://lisoftware.de/licida/">lisoftware.de/licida</a>
</p>

<p align="center">
  <a href="https://github.com/veritasX1/LiCida/releases/download/v0.2b/LiCida-0.2b.apk"><b>⬇ APK herunterladen</b></a> · Android · Version 0.2b<br>
  <sub>SHA-256 cc0887d3360b754f5ffe2eef33a830c1727bbf36b6fb5b333af77ab58efd5de9</sub><br>
  <sub><a href="https://github.com/veritasX1/LiCida/releases">alle Versionen</a> · auch auf <a href="https://lisoftware.de/licida/">lisoftware.de/licida</a></sub>
</p>

<p align="center">
  <img src="docs/bilder/01-einrichten.png" width="200" alt="LiCida beim Einrichten: ein Segelboot als Vorlage liegt halb durchsichtig über dem Kamerabild von kariertem Papier">
  <img src="docs/bilder/02-zeichnen.png" width="200" alt="Zeichnen: Vorlage über dem Kamerabild">
  <img src="docs/bilder/03-werkzeuge.png" width="200" alt="Werkzeugkasten mit Filtern wie Tontrennung und Comic">
  <img src="docs/bilder/04-palette.png" width="200" alt="Farbpalette: Farben der Vorlage ersetzen">
</p>

<p align="center">
  <img src="docs/bilder/05-kamera.png" width="200" alt="Kamera wählen: Weitwinkel, Ultraweitwinkel, Front">
  <img src="docs/bilder/06-korrektur.png" width="200" alt="Kamera automatisch ausrichten mit Zielbild">
  <img src="docs/bilder/07-mehr.png" width="200" alt="Werkzeuge beim Zeichnen: Taschenlampe, geteilte Ansicht, Flimmern, Zeitraffer">
</p>

## Was LiCida kann

Die Kamera zeigt dein Papier, darüber liegt deine Vorlage. Du zeichnest mit Blick auf den Bildschirm nach –
gestaltet nach Apples Human Interface Guidelines.

- **Einrichten:** Vorlage aus Fotos, Dateien oder Kamera; mit zwei Fingern verschieben, zoomen, drehen; Deckkraft einstellen.
- **Kamera:** Rück-, Ultraweitwinkel-, Front- (mit Spiegelaufsatz) und USB-Kamera. Korrektur von Hand (Neigung, Höhe, Strecken, Spiegeln, Hilfsraster) oder automatisch mit Zielbild.
- **Werkzeugkasten:** 17 stapelbare Filter mit Vorschau (Graustufen, Tontrennung, Lasurwerte, Comic, Kanten, Raster …), eigene Filterfolgen, Farbpalette mit Farbebenen.
- **Zeichnen:** Kamera und Vorlage gekoppelt (bis 30×), Scharfstellen, Belichtung sperren, Taschenlampe, geteilte Ansicht, Flimmern, Zeitraffer-Video.
- **Sitzungen** sichern und später weiterzeichnen – LiCida findet das Blatt per Bildabgleich wieder.
- **Bedienen** auch mit Bluetooth-Tastatur, Controller oder Selfie-Auslöser; Projektor-Modus.
- **Hilfe:** Rundgang beim ersten Start, Anleitung in der App und als PDF.

## Datenschutz

LiCida hat nicht einmal eine Internetberechtigung. Vorlagen kommen aus deinem eigenen Speicher, nichts verlässt das Gerät,
außer du sicherst selbst etwas in deine Fotos. Nur die Kamera wird erfragt.

## Grundsätze

Alle Li-Apps folgen demselben Kompass:

- **Privatsphäre:** Deine Daten bleiben auf deinem Gerät oder deinem eigenen Server.
- **Kontrolle:** Jede Funktion lässt sich abschalten, nichts geschieht ungefragt.
- **Einfachheit:** Bedienung nach Apples Human Interface Guidelines.
- **Kostenlos für immer:** keine Käufe, keine Abos, keine Werbung, keine Telemetrie.

## Laden

- **F-Droid:** Paketquelle mit QR-Code auf [lisoftware.de/licida](https://lisoftware.de/licida/) hinzufügen.
- **APK:** unter [Releases](https://github.com/veritasX1/LiCida/releases) oder auf der Website.

## Bauen

```sh
cd android && ./gradlew assembleRelease     # Tests: ./gradlew testDebugUnitTest
```

## Lizenz

GNU General Public License, Version 3 ([LICENSE](LICENSE)): Jeder darf LiCida für immer benutzen, untersuchen, verändern
und weitergeben – und jede Weiterentwicklung bleibt ebenso frei. Schrift: Inter (Rasmus Andersson), SIL Open Font License 1.1.

---

LiCida ist ein privates, nichtkommerzielles Projekt von LiSoftware und steht in keiner Verbindung zu Apple Inc. oder Google.
Genannte Namen gehören ihren Inhabern. Es werden keine Grafiken oder Schriften von Apple mitgeliefert.
Alle Bilder zeigen erfundene Beispieldaten.
