<!--!!generated from .../values-de/fdroid.xml!!-->
    
<img src="CsvViewer.svg" width="80" height="80" >   
 
## CsvViewer

Android App zum anzeigen/sortieren/auffinden von CSV Daten in einer Table.


## Warum gibt es in jedem release verschiedene minSdkXX Android APKs ('flavors')?
* minSdk29 ist optimiert für Android-10 ('Q') oder neuer: funktioniert nicht mit Android-9 oder älter.
* minSdk24 ist optimiert für Android-7 ('Nougat') oder neuer: funktioniert nicht mit Android-6 oder älter.
* minSdk23 ist optimiert für Android-6 ('Marshmallow') oder neuer: funktioniert nicht mit Android-5 oder älter.
* minSdk21 ist optimiert für Android-5 ('Lollipop') oder neuer; Enthält mindestens eine bekannte Sicherheitslücke : funktioniert nicht mit Android-4.4 oder älter.

## Wie benutzt man CsvViewer?
* Öffnen Sie in einem Dateimanager eine Datei, die auf '.csv' endet.
  * Wählen Sie im 'Öffnen mit'-Dialog 'CsvViewer' aus.
* Wird CsvViewer ohne eine '.csv'-Datei gestartet, werden Beispiel-Daten angezeigt.
* Klicken Sie auf eine Spaltenüberschrift, um die Tabelle zu sortieren. (^) bedeutet Sortierung von klein nach groß.  (v) bedeutet Sortierung von groß nach klein.
* Ein langer Klick auf eine Tabellenzelle öffnet ein Kontextmenü, um die Tabelle nach dieser Spalte zu filtern.
* Ein Klick auf den Such-Button '🔍' aktiviert die 'Zeilen enthalten'-Suche
  * Beispiel: '🔍 2001 SuSI' zeigt alle Zeilen an, die (ohne Groß-/Kleinschreibung zu beachten) in irgendeiner Spalte die Begriffe '2001' und 'susi' enthalten

## Funktionen
* Automatische Erkennung des CSV-Formats
  * Unterstützte Trennzeichen: ; , : | oder <Tab>
  * Unterstützte optionale Anführungszeichen: “ '
  * Die erste CSV-Zeile wird als Kopfzeile verwendet
* Automatische Erkennung des Spaltentyps
  * Datum/Uhrzeit bei Format 'yyyy-MM-dd HH:mm:ss' Beispiel: '2026-12-24 17:59:55'
  * Ja/Nein (Boolean), wenn nur 2 unterschiedliche Werte vorhanden sind
  * Zahlen (Integer/Long)
  * (Noch nicht implementiert): Dezimalzahlen (Double)
  * String, wenn kein anderer Typ erkannt wird
* Displays CSV-Data with Action 'SEND', 'SENDTO' and 'VIEW' with mimeTypes 'text/csv', 'text/comma-separated-values' and 'application/vnd.ms-excel'.

## Anforderungen
* MinSdk = 21 = Lollipop (oder höher)
* Genügend Speicher, um die komplette CSV-Datei im Arbeitsspeicher zu halten.


