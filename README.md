# Scriptorium

Eine kleine Windows-Anwendung für die Vereinsbibliothek.

In unserem Ritterverein sammeln wir Bücher über das Mittelalter, vom historischen Roman bis zur Fachliteratur. Wenn jemand ein Buch mitnimmt, möchte ich beim nächsten Treffen schnell nachsehen können, wer es hat und wann es zurückkommen soll. Dafür habe ich Scriptorium entwickelt.

![Leere Bibliothek beim ersten Start](screenshots/bibliothek.png)

## Ein Buch verleihen

1. Den Titel oder Autor suchen. Bei mehreren Exemplaren hilft die Nummer auf dem Buch. Gib die vollständige Exemplar-ID ein, zum Beispiel RB000017.
2. Das Mitglied auswählen, die Rückgabefrist prüfen und die Ausleihe bestätigen.
3. Die Übersicht zeigt anstehende Fristen in Gelb und überfällige Bücher in Rot. Bei Bedarf lässt sich eine Erinnerung vorbereiten und ins Mailprogramm kopieren.

Die ISBN ist optional. Jedes Exemplar erhält eine eigene neunstellige numerische Barcodenummer. Du kannst einen vorhandenen Barcode im Buchdialog eintragen und die Nummer per Tastatur oder Scanner suchen.


## Einblicke

| Übersicht | Ausleihe |
| --- | --- |
| ![Übersicht ohne Ausleihen](screenshots/uebersicht.png) | ![Ausleihansicht vor der ersten Ausleihe](screenshots/ausleihe.png) |
| **Mitglieder** | **Einstellungen** |
| ![Leere Mitgliederliste](screenshots/mitglieder.png) | ![Fristen, Mailvorlagen und Sicherungen](screenshots/einstellungen.png) |

Die Screenshots zeigen Version 1.3.4 vor dem Anlegen der ersten Bücher und Mitglieder.

## Ausprobieren

Unter **Releases** die Datei **Scriptorium.exe** herunterladen und auf Windows 11 x64 mit .NET Framework 4.8 starten. Die Anwendung benötigt keine Installation. Eine neu angelegte Bibliothek startet ohne Bücher, Mitglieder und Ausleihen. Die EXE hat keine digitale Signatur.

## Lokale Daten

Bestand, Mitglieder und Ausleihen lassen sich offline verwalten. Scriptorium speichert die SQLite-Datenbank standardmäßig unter `%LOCALAPPDATA%\Scriptorium`. Den Speicherort kannst du in den Einstellungen wechseln. Datenbank und Sicherungen sind unverschlüsselt. Unter **Einstellungen** lassen sich Sicherungen erstellen und wiederherstellen.

Unter **Einstellungen** lassen sich Buchkategorien anlegen und löschen. Bücher aus gelöschten Kategorien wechseln zu „Ohne Kategorie“.

---

Ein persönliches Projekt von [Martin Windauer](https://github.com/MartinWindauer) · RixaLabs

C# · WPF · SQLite · Der Quellcode bleibt privat.
