<img src="screenshots/icon.png" alt="BamPI icon" width="96">

# BamPI

[English](README.md) · [Українська](README.uk.md) · **Deutsch** · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

BamPI steuert mehrere Drucker von Bambu Lab von einer Stelle aus, in Ihrem eigenen Netzwerk. Ein kleiner Server läuft auf einem Raspberry Pi. Sie bedienen ihn von einem Windows-Computer oder einem Android-Telefon.

Die Drucker arbeiten im Modus LAN Only mit eingeschaltetem Developer Mode. Die Cloud von Bambu Lab nutzt BamPI nicht.

BamPI ist ein unabhängiges Programm. Es wurde nicht von Bambu Lab entwickelt oder genehmigt und wird nicht von Bambu Lab unterstützt.

**Herunterladen:** [Windows (BamPI-Setup.exe)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI-Setup.exe) · [Android (BamPI.apk)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI.apk)

![Printers page](screenshots/de/printers.png)

> Die Bilder zeigen die eingebaute Demo. Drucker, Dateien, Laufwerke und Personen darin sind erfunden, und die Kamera zeigt ein Testbild.

## Inhalt

- [Was Sie brauchen](#was-sie-brauchen)
- [Drucker](#drucker)
- [Kamera](#kamera)
- [Dateien](#dateien)
- [Einen Druck starten](#einen-druck-starten)
- [Warteschlange](#warteschlange)
- [Aufträge und Kosten](#aufträge-und-kosten)
- [Statistik](#statistik)
- [Druckverlauf](#druckverlauf)
- [Strom](#strom)
- [Wartung](#wartung)
- [Speicher](#speicher)
- [Einen Drucker hinzufügen](#einen-drucker-hinzufügen)
- [Einstellungen](#einstellungen)
- [Android-App](#android-app)
- [Installation](#installation)
- [Was getestet wurde](#was-getestet-wurde)
- [Haftung](#haftung)
- [Einschränkungen](#einschränkungen)
- [Datenschutz](#datenschutz)
- [Unterstützen](#unterstützen)
- [Lizenz](#lizenz)

## Was Sie brauchen

- Einen Raspberry Pi 3, 4 oder 5 und eine SD-Karte ab 16 GB.
- Einen Computer mit 64-Bit-Windows, um die Karte vorzubereiten und das Programm zu nutzen.
- Drucker von Bambu Lab im selben Netzwerk, mit eingeschaltetem LAN Only und Developer Mode.
- Ein USB-Laufwerk am Raspberry Pi wird für die Druckdateien empfohlen. Ohne Laufwerk werden 4 GB auf der SD-Karte genutzt.
- Dateien, die in Bambu Studio gesliced und als `.gcode.3mf` exportiert wurden.

BamPI kennt diese Modelle: X1, X1 Carbon, X1E, P1P, P1S, P2S, A1, A1 mini, H2D, H2D Pro, H2S, H2C und X2D. Siehe [Was getestet wurde](#was-getestet-wurde).

## Drucker

Die erste Seite zeigt eine Karte für jeden Drucker. Darauf stehen:

- der Zustand: druckt, Pause, frei oder ein Problem;
- der Fortschritt in Prozent, die Restzeit und die aktuelle Schicht;
- der Dateiname und wer den Druck gestartet hat;
- die Temperaturen von Düse, Bett und Druckraum, wenn der Drucker sie meldet;
- das Filament in jedem AMS-Fach oder auf der externen Spule, mit Farbe;
- der geschätzte Stromverbrauch;
- ein Foto der Druckerkamera.

Auf der Karte können Sie einen Druck anhalten, fortsetzen und abbrechen. Nehmen Sie nach dem Druck das Teil ab und drücken Sie **Bett ist frei**. Bis dahin schickt die Warteschlange nichts Neues an diesen Drucker.

Filter über den Karten zeigen nur Drucker, die drucken, frei sind, ein Problem haben oder deren AMS nicht voll ist. Jeder Drucker hat außerdem ein Protokoll: was der Server getan hat und was der Drucker geantwortet hat.

<img src="screenshots/de/printer-card.png" alt="Printer card" width="360">

## Kamera

Die Karte zeigt ein Foto des Druckbetts, das Sie aktualisieren können. Drücken Sie **Live**, um an derselben Stelle Video zu sehen.

Mehrere Kameras können gleichzeitig live sein: normalerweise 2 auf einem Raspberry Pi 3 und 4 auf neueren Modellen. Das lässt sich in den Einstellungen ändern. Bei den Serien X1, P2, H2 und X2 muss am Drucker LAN liveview eingeschaltet sein.

<img src="screenshots/de/camera.png" alt="Live camera" width="360">

## Dateien

Die Druckdateien liegen auf dem Raspberry Pi. Sie können:

- Dateien `.gcode.3mf` in das Fenster ziehen oder auswählen;
- Dateien aus dem Windows-Explorer senden: Rechtsklick, **Senden an**, **BamPI**;
- Ordner anlegen, umbenennen und Dateien zwischen ihnen verschieben;
- zu jeder Datei Bild, Druckermodell, Düsengröße, Filament, Druckzeit und Gewicht sehen.

![Files page](screenshots/de/files.png)

## Einen Druck starten

Für jede Datei wählen Sie:

- einen bestimmten Drucker oder irgendeinen freien Drucker des richtigen Modells;
- die Anzahl der Kopien;
- ob das AMS benutzt wird;
- einen Auftrag, wenn die Teile dazugehören;
- den Start: in die Warteschlange, jetzt oder an einem bestimmten Datum mit Uhrzeit.

BamPI prüft die Datei zuerst. Eine Datei für ein anderes Druckermodell oder eine andere Düsengröße wird nicht an den Drucker gesendet. Filamenttyp und Farbe aus der Datei werden den AMS-Fächern zugeordnet.

![Setting a start time](screenshots/de/start-time.png)

## Warteschlange

Die Warteschlange gibt jeden Druck an den ersten freien Drucker, der passt: richtiges Modell, richtige Düse, Filament eingelegt und Bett frei. Sie können Drucke nach oben und unten verschieben, abbrechen oder ihre Startzeit ändern. Wenn ein Druck wartet, steht der Grund dabei.

Ist ein Druck für eine bestimmte Zeit geplant und der Drucker nicht bereit, wartet der Server noch 10 Minuten. Danach wird der Druck mit dem Grund als „Nicht gestartet“ markiert.

Um einen Drucker aus der Warteschlange zu nehmen, drücken Sie auf seiner Karte **Aus Warteschlange nehmen**. Die Warteschlange schickt ihm dann nichts Neues, ein laufender Druck geht aber weiter. Drucke für irgendeinen freien Drucker gehen an die anderen, Drucke nur für diesen Drucker warten. Von Hand können Sie auf ihm weiter drucken. **Zurück in die Warteschlange** nimmt ihn wieder auf.

<img src="screenshots/de/out-of-queue.png" alt="Printer taken out of the queue" width="360">

![Queue page](screenshots/de/queue.png)

## Aufträge und Kosten

Ein Auftrag fasst Drucke zusammen, die zusammengehören, zum Beispiel 60 Telefonständer. BamPI zählt fertige Teile, Druckzeit, Filament, Strom und Kosten, für den ganzen Auftrag und pro Teil. Auch fehlgeschlagene Drucke zählen zu den Kosten.

Sie geben die Währung, den Strompreis und den Preis pro Kilogramm für jeden Filamenttyp ein.

![Orders page](screenshots/de/orders.png)

## Statistik

Fertige und abgebrochene Drucke, Druckzeit, Filament, Strom und Kosten, insgesamt und für jeden Drucker. Zur Auswahl stehen 7 Tage, 30 Tage, ein Jahr oder die ganze Zeit.

![Statistics page](screenshots/de/stats.png)

## Druckverlauf

Eine Liste aller Drucke mit Datei, Drucker, Anfang, Ende, Ergebnis, Filament, der Person, die gestartet hat, Strom und Kosten. Sie können nach dem Dateinamen suchen und nach Drucker, Benutzer und Zeitraum filtern.

Drucke, die aus Bambu Studio gestartet wurden, stehen auch in der Liste, aber ohne Filamentgewicht.

![Print history page](screenshots/de/history.png)

## Strom

Diese Seite hilft, wenn viele Drucker an einer schwachen Leitung hängen. Sie zeigt die geschätzte Leistung und den Strom im Moment, das mögliche Maximum und die Last auf jeder der drei Phasen.

Sie wählen die Phase jedes Druckers und für jede Phase eine von zwei Regeln:

- **Auto**: Tragen Sie die Ampere des Sicherungsautomaten ein. Die Warteschlange startet den nächsten Drucker erst, wenn sein Aufheizen hineinpasst. 20 % bleiben als Reserve.
- **Manuell**: Legen Sie eine Pause in Minuten zwischen den Starts fest.

Die Drucker melden keine Watt. Die Zahlen sind Schätzungen aus dem Zustand des Druckers und der veröffentlichten Tabelle von Bambu Lab. BamPI sieht andere Geräte an der Leitung nicht und ersetzt keinen elektrischen Schutz.

![Power page](screenshots/de/power.png)

## Wartung

BamPI zählt die Druckstunden jedes Druckers und zeigt, wann etwas zu reinigen, zu schmieren oder zu prüfen ist. Drücken Sie danach **Erledigt**, und die Zählung beginnt von vorn. Ein Administrator kann die Intervalle ändern und die Stunden eintragen, die vor BamPI gedruckt wurden.

![Maintenance page](screenshots/de/maintenance.png)

<img src="screenshots/de/maintenance-intervals.png" alt="Maintenance intervals" width="420">

## Speicher

Hier sehen Sie die USB-Laufwerke am Raspberry Pi und den freien Platz. Sie wählen, auf welchem Laufwerk die Druckdateien und auf welchem die Datenbank liegt, und können ein Laufwerk sicher entfernen.

Wird das Laufwerk mit der Datenbank entfernt, können Sie die Drucker trotzdem steuern.

![Storage page](screenshots/de/storage.png)

## Einen Drucker hinzufügen

BamPI sucht Drucker im Netzwerk und zeigt die gefundenen an. Dann geben Sie nur noch den Access Code ein. Sie können auch alles von Hand eingeben: Name, Modell, IP-Adresse, Seriennummer und Access Code. Diese Angaben stehen auf dem Bildschirm des Druckers.

Bekommt ein Drucker eine neue IP-Adresse, findet der Server ihn über die Seriennummer wieder.

![Add printer page](screenshots/de/add-printer.png)

## Einstellungen

- **Sprache**: Englisch, Ukrainisch, Deutsch, Französisch, Spanisch, Italienisch, Polnisch und Russisch.
- **Benutzer**: Ein Administrator darf alles. Ein Bediener arbeitet mit Dateien, Warteschlange, Aufträgen und Drucken, ändert aber keine Drucker, Benutzer, Preise oder Speicher.
- **Kameras**: wie viele gleichzeitig live sein dürfen.
- **Sicherung**: Drucker, Benutzer, Warteschlange, Verlauf, Aufträge und Einstellungen in einer Datei speichern und daraus wiederherstellen. Druckdateien sind nicht enthalten. Die Sicherung enthält die Access Codes der Drucker, bewahren Sie sie also sicher auf.
- **Netzwerk**: sehen, wie der Raspberry Pi verbunden ist, und ein weiteres WLAN hinzufügen. Ein Netzwerkkabel funktioniert ohne Einstellungen.
- **Fernzugriff**: Verbindung von unterwegs über Tailscale. Sie brauchen ein eigenes Tailscale-Konto.
- **Server-Update**: Das Windows-Programm kann den Server auf dem Raspberry Pi aktualisieren. Startet die neue Version nicht, kehrt der Pi zur vorherigen zurück.

![Settings page](screenshots/de/settings.png)

![Backup, cameras and network](screenshots/de/settings-backup-network.png)

## Android-App

Die App hat dieselben Seiten wie das Windows-Programm, außer dem Server-Update. Sie können auch aus einer anderen App eine Datei mit BamPI teilen. Hat der Server eine neuere Version der App, bietet die App deren Installation an.

![Android app](screenshots/de/android.png)

## Installation

1. Laden Sie `BamPI-Setup.exe` von der Seite [Releases](../../releases) herunter und öffnen Sie die Datei. Das Programm ist nicht signiert, deshalb kann Windows eine Warnung zeigen. Wählen Sie **Weitere Informationen** und dann **Trotzdem ausführen**.
2. Wählen Sie eine Sprache. Wenn Sie sich erst umsehen möchten, öffnen Sie die Demo. Sie funktioniert ohne Raspberry Pi und ohne Drucker.
3. Bereiten Sie die SD-Karte vor. Der Installer lädt Raspberry Pi OS von der offiziellen Seite und schreibt es mit Ihren Einstellungen auf die Karte. **Alles auf der gewählten Karte wird gelöscht.**
4. Stecken Sie die Karte in den Raspberry Pi und schalten Sie ihn ein. Der erste Start braucht Internet und dauert einige Minuten.
5. Installieren Sie BamPI mit demselben Installer auf dem Computer und melden Sie sich mit dem gewählten Namen und Passwort an. Sie können den Ordner wählen und ob eine Verknüpfung auf dem Desktop angelegt wird.
6. Fügen Sie Ihre Drucker hinzu.
7. Für Android öffnen Sie die Adresse des Raspberry Pi im Browser des Telefons und laden die App herunter, oder Sie nehmen `BamPI.apk` von der Seite Releases.

![Installer, first page](screenshots/de/installer.png)

![Installer, settings for the Raspberry Pi](screenshots/de/installer-settings.png)

![Installer, BamPI on the computer](screenshots/de/installer-app.png)

## Was getestet wurde

BamPI ist ein neues Programm. Bitte lesen Sie dies, bevor Sie sich darauf verlassen.

- Das Drucken vom Server, die Zuordnung der Filamentfarben und der Zustand nach dem Druck wurden an einem echten X2D mit einem Raspberry Pi 3 geprüft.
- Andere Modelle werden nach dem dokumentierten und in der Community bekannten Protokoll unterstützt, wurden aber nicht an echten Druckern geprüft.
- Raspberry Pi 4 und 5 wurden noch nicht geprüft.

Wenn etwas mit Ihrem Drucker nicht funktioniert, schreiben Sie bitte auf der Seite [Issues](../../issues).

## Haftung

Der Autor hat BamPI am eigenen Drucker getestet. Sie nutzen BamPI auf eigenes Risiko: Der Autor haftet nicht für Schäden an Ihren Druckern.

## Einschränkungen

- Nur Dateien `.gcode.3mf` werden angenommen. BamPI sliced keine Modelle.
- Drucker ohne LAN Only und Developer Mode lassen sich nicht steuern.
- Ein Raspberry Pi 3 Model B funktioniert nur mit WLAN auf 2,4 GHz.
- Ein WLAN, das nur WPA3 erlaubt, wird nicht unterstützt. Nutzen Sie WPA2 oder WPA2/WPA3.
- Die Verbindung zwischen Programm und Server ist nicht verschlüsselt. Öffnen Sie den Server nicht zum Internet. Nutzen Sie für den Zugriff von außen Tailscale.

## Datenschutz

BamPI enthält keine Werbung und sammelt keine Statistiken über Sie. Druckerdaten, Access Codes und Verlauf bleiben auf Ihrem Raspberry Pi. Das Internet wird bei der Installation zum Herunterladen des Systems und seiner Teile genutzt, zum Abgleich der Uhrzeit und für Tailscale, wenn Sie es einschalten.

## Unterstützen

BamPI ist kostenlos. Wenn es Ihnen nützt, können Sie den Autor auf [Ko-fi](https://ko-fi.com/bampi) unterstützen. Der Menüpunkt **Unterstützen** öffnet dieselbe Seite. Keine Funktion hängt davon ab.

## Lizenz

BamPI kann kostenlos heruntergeladen und benutzt werden. Der Quellcode ist nicht veröffentlicht. BamPI darf ohne Erlaubnis des Autors nicht kopiert, geändert oder verkauft werden.

BamPI nutzt Bibliotheken anderer Projekte, die ihre eigenen Lizenzen behalten. Siehe [die Liste und die Lizenztexte](licenses/third-party-licenses.txt).

Bambu Lab, Bambu Studio und die Druckernamen sind Marken ihrer Inhaber. Sie stehen hier nur, um zu zeigen, mit welchen Druckern BamPI arbeitet.
