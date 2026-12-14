# ACREVION – Spieltest

![ACREVION](bilder/titel.jpg)

**ACREVION** ist ein physikbasiertes Weltraum-Spiel für Windows. Du fliegst mit Newton-Physik, handelst in einer vollständig simulierten Wirtschaft, birgst Wracks, kaperst Schiffe und baust dir eine eigene Flotte auf. Stationen produzieren und verbrauchen echte Waren, Werften bauen sichtbar Schiffe, und Sprungtore verbinden die Sektoren rund um das Schwarze Loch Erebos.

Das Spiel ist in Entwicklung. Dieses Repository enthält nur die **aktuelle Testversion** zum Herunterladen, keinen Quellcode.

**Aktuelle Version: 0.4.3** · [Was ist neu?](https://github.com/JackONeill199/acrevion-playtest/releases/latest)

## Herunterladen und starten
1. Auf der Seite [**Neueste Version**](https://github.com/JackONeill199/acrevion-playtest/releases/latest) unter *Assets* die Datei **`ACREVION-0.4.3-windows.zip`** herunterladen (etwa 1,2 GB).
2. Die Zip an einen beliebigen Ort entpacken.
3. **`Acrevion.exe`** starten. Eine Installation ist nicht nötig, Godot oder .NET braucht es nicht.
4. Windows SmartScreen kann warnen, weil die EXE nicht signiert ist. Dann *Weitere Informationen → Trotzdem ausführen* wählen.

**Systemvoraussetzungen:**
- Windows 10 oder 11, 64 Bit
- Grafikkarte mit Vulkan oder Direct3D 12
- 16 GB Arbeitsspeicher empfohlen
- etwa 3,2 GB freier Speicherplatz für das entpackte Spiel (dazu die Zip)

### macOS (Versuchsversion)
1. Unter *Assets* die Datei **`ACREVION-0.4.3-macos.zip`** herunterladen (etwa 1,3 GB). Safari entpackt sie meist selbst, sonst die Zip doppelklicken.
2. **`ACREVION.app`** in den Ordner *Programme* ziehen.
3. Die App ist nicht von Apple beglaubigt. Beim ersten Start deshalb **Rechtsklick → Öffnen → Öffnen** wählen. Ab macOS 15 erst normal öffnen, dann unter *Systemeinstellungen → Datenschutz & Sicherheit* auf **Dennoch öffnen** klicken.
4. Nur als Rückfall, falls sie trotzdem nicht startet („Launchd job spawn failed“ oder sie schließt sich sofort), im Terminal:
   ```sh
   xattr -cr /Applications/ACREVION.app
   codesign --force --deep -s - /Applications/ACREVION.app
   ```

Voraussetzungen: macOS 12 oder neuer, Mac mit Apple-Chip (M1 oder neuer), 16 GB Arbeitsspeicher empfohlen. Intel-Macs starten die App auch, sind aber ungetestet und vermutlich zu langsam.
Spielstände und Protokoll liegen unter `~/Library/Application Support/Godot/app_userdata/ACREVION`.

Der erste Start eines Spiels kann auf dem Mac einige Minuten dauern, weil die Grafik-Shader übersetzt werden. Hängt das Laden länger als etwa 10 Minuten, bitte **vor** dem Beenden im Terminal eine Stichprobe nehmen und mit `logs/laden.log` und `logs/godot.log` mitschicken:
```sh
sample ACREVION 10 -file ~/Desktop/acrevion-sample.txt
```

## Steuerung (Auszug)
Alle Tasten lassen sich unter *Einstellungen → Steuerung* ändern.

| Bereich | Tasten |
|---|---|
| Flug | **W/S** vor/zurück · **A/D** seitwärts · **Linke Maustaste halten** zur Maus drehen · **Shift** Nachbrenner · **V** Flugassistenz an/aus · **Mausrad** Zoom |
| Andocken | **F** Andockerlaubnis anfordern / abdocken · **G** Dockingcomputer |
| Kampf | läuft automatisch · **T** Ziel wechseln · **F1–F4** Kampfprofile · **U** Kampf- und Schiffskonfiguration |
| Oberfläche | **M** Karte · **9** Kinomodus (automatische Kamera) · **F12** Flotte · **I** Inventar · **L** Handel · **F6** Schiffsregister · **F5/F9** Schnellspeichern/-laden · **Esc** Menü |

**Erste Schritte:** Du startest mit einem kleinen Schiff vor der Halcyon-Börse. Docke mit **F** an, nimm im Stationsterminal einen Auftrag an oder kaufe günstig ein und verkaufe woanders teurer. In der Nähe liegen herrenlose Wracks.

## Wenn etwas nicht läuft
- **Schwarzer Bildschirm oder Grafiktreiber-Absturz** (häufig bei Laptops mit Dockingstation): Nach einem Absturz startet das Spiel automatisch mit niedriger Grafik. Alternativ **`Sicherer Grafikmodus.cmd`** im Spielordner starten, das nutzt Direct3D 12 und die niedrigste Grafikstufe.
- **Spielstände und Einstellungen** liegen unter `%APPDATA%\Godot\app_userdata\ACREVION`.
- **Protokoll** für Fehlermeldungen: `%APPDATA%\Godot\app_userdata\ACREVION\logs\godot.log`

## Rückmeldung
Fehler, Abstürze und Eindrücke bitte als [**Issue**](https://github.com/JackONeill199/acrevion-playtest/issues) melden. Hilfreich sind:
- die Version (steht im Hauptmenü),
- was du gemacht hast und was passiert ist,
- ein Bildschirmfoto und bei Abstürzen die Datei `godot.log`.

## Lizenz und Danksagung
ACREVION ist urheberrechtlich geschützt. Die Testversion darf kostenlos heruntergeladen und gespielt werden. Weitergabe oder Verkauf sind nicht erlaubt.

Verwendete freie Inhalte:
- Schriften **Rajdhani** (Indian Type Foundry) und **IBM Plex Mono** (IBM), SIL Open Font License 1.1
- Oberflächentexturen von [Poly Haven](https://polyhaven.com) und [ambientCG](https://ambientcg.com), CC0
- Schiffsbaukit [FI ShipKit](https://github.com/savannah-i-g/fi-shipkit) von Savannah, CC-BY 4.0
- [Godot Engine](https://godotengine.org) (MIT) und .NET (MIT)
