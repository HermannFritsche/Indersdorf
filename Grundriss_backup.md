# Prompt: Grundriss Aufmaß & Zeichenbrett (Projekt Indersdorf)

Stand: 21.12.2026

## Ziel

Erstelle eine eigenständige, browserbasierte HTML-Anwendung (eine Datei, ohne Server) zur digitalen Aufnahme eines Bestandsbaus ohne Architektenplan. Die Anwendung erzeugt daraus einen maßstäblichen Grundriss inklusive Elektroinstallationsplan. Sprache der Oberfläche: Deutsch, mit Umlauten (ä, ö, ü, ß). Alle Maße in Metern.

Normbezug: DIN 18015, VDE 0100, Symbole nach DIN EN 60617, Zeichnungsrahmen und Schriftfeld nach DIN 6771 / ISO 7200.

## Zugriffsregeln (verbindlich)

- Lesender und schreibender Zugriff ausschließlich auf das Verzeichnis `C:\Git_Repos\Indersdorf` und seine Unterordner.
- Zugriff auf alle anderen Verzeichnisse ist verboten.
- Dateien in diesem Verzeichnis werden nur nach ausdrücklicher Rückfrage beim Nutzer gelöscht oder geändert. Das gilt auch für das Überschreiben vorhandener Dateien. Neue Dateien ohne ausführbaren Code (zum Beispiel JSON, CSV, SVG, PNG, Markdown) dürfen ohne Rückfrage angelegt werden. Neue Dateien mit ausführbarem Code (zum Beispiel .html mit Skript, .js, .py, .bat, .ps1, .exe) nur nach Rückfrage.

## Aufbau: vier Tabs

1. **Aufmaß-Anleitung:** Workflow in 6 Schritten und eine abhakbare Checkliste mit 15 Punkten (Raumnamen, Außen- und Innenmaße, Raumhöhen, Diagonalen, Wandstärken, Türen, Fenster mit Brüstung, Türanschlag, Treppe, Vorsprünge und Schächte, tragende Wände, vorhandene Elektroverteilung, Fotos).
2. **Zeichenbrett:** Zeichenfläche mit Zeichnungsrahmen.
3. **Datenaufnahme:** Erfassungsblätter je Geschoss.
4. **Symbole & Normen:** Legende aller Elektrosymbole und Leitungstypen, Normtabelle, Schutzbereiche im Bad.

## Geschosse

- Beliebig viele Geschosse. Jedes Geschoss hat einen eigenen Reiter im Zeichenbrett und eine eigene Seite in der Datenaufnahme.
- Geschoss hinzufügen, umbenennen, duplizieren (mit Zeichnung und Datenblättern), nach oben oder unten verschieben und löschen. Löschen erfordert einen zweiten Klick zur Bestätigung. Das letzte Geschoss kann nicht gelöscht werden.
- Automatische Namen beim Hinzufügen: KG, EG, 1.OG, 2.OG, 3.OG, DG, danach „Geschoss N“.
- Der Geschossname und das gewählte Geschoss sind zwischen Zeichenbrett und Datenaufnahme gekoppelt.
- Die Wände des darunterliegenden Geschosses können hellgrau als Orientierung eingeblendet werden.

## Zeichenbrett

- **Maßstäbe:** 1:50, 1:100, 1:200. Fangraster 0,1 m.
- **Werkzeuge:** Wand, Tür, Fenster, Treppe, Raum, Text, Symbol, Leitung, Verschieben, Löschen.
- **Wand:** Wandzug per Klick, beenden mit Esc oder Rechtsklick. Wandstärken: Außenwand 0,27 m, Innenwand 0,19 m, Leichtwand 0,12 m. Wandlängen werden optional angezeigt.
- **Tür und Fenster:** Rasten an der nächsten Wand ein. Breite einstellbar. Türen mit Aufschlagbogen.
- **Treppe:** Rechteck aus zwei Ecken, Stufen und Laufrichtungspfeil automatisch.
- **Raum:** Polygon aus Eckpunkten, schließen mit Doppelklick oder Enter. Raumname und Fläche in m² im Plan, dazu eine Flächenliste mit Summe je Geschoss.
- **Verschieben:** Jedes Element mit der Maus ziehen. Bei Leitungen verschiebt das Ziehen an einem Eckpunkt nur diesen Punkt.
- **Undo** (auch Strg+Z) und „Geschoss leeren“.

## Elektrosymbole

Steckdose, Ausschalter, Wechselschalter, Dimmer, Lichtauslass, Bewegungsmelder, Klingel, Netzwerk, TV/SAT, CEE 400 V, Rauchmelder, FI-Schutzschalter, Erdung, TAE, Leerrohraustritt und Stromstoßschalter UP (Hager).

**Hutschienengeräte** (alle für Hutschienenmontage, dargestellt als Modulblock auf der Hutschiene, Breite nach Teilungseinheiten, Polzahl als Striche, TE-Angabe unter dem Block):

| Gerät | Pole | Einbaubreite |
|---|---|---|
| RCBO (FI/LS) Hager, 1 Phase | 2 | 2 TE |
| RCBO (FI/LS) Hager, 3 Phasen | 4 | 4 TE |
| Lasttrennschalter | 3 | 3 TE |
| Überspannungsschutz | – | 4 TE |

## Leitungen

- Typen: NYM-J 5×16, 5×10, 5×6, 5×4, 5×2,5 mm² sowie NYM-J 3×4, 3×2,5, 3×1,5 mm².
- Farbe nach Aderzahl (5-adrig und 3-adrig unterschiedlich), Strichdicke nach Aderzahl und Querschnitt.
- Aderzahl als Schrägstriche nach DIN EN 60617 und Typbezeichnung an der Leitung.
- Leitungen als freier Linienzug per Maus zeichnen (Klick je Eckpunkt, beenden mit Doppelklick, Enter oder Rechtsklick) und frei verschieben.
- Automatische Legende der verwendeten Leitungen im Plan.

## Zeichnungsrahmen

Rahmen mit Schriftfeld nach DIN 6771 / ISO 7200: Projekt, Zeichnung mit Geschossname, Maßstab, Datum, Gezeichnet, Geprüft, Blatt. Dazu eine Revisionstabelle (Rev., Datum, Änderung, Name) mit editierbaren Zeilen.

## Datenaufnahme (je Geschoss eine Seite)

- **Räume** (beliebig viele, hinzufügen, löschen, bearbeiten): Raumnummer, Raumname, Wanddicke innen, Wanddicke außen, optional Lage X/Y.
- **Wände** je Raum (dynamisch): Länge (Innenmaß), Höhe, Richtung (automatisch → ↓ ← ↑ oder frei wählbar), Wandart innen/außen, Bemerkung.
- **Fenster** je Raum (dynamisch): Wand-Nr., Breite, Höhe, Abstand von der linken Wandecke, Brüstungshöhe.
- **Türen** je Raum (dynamisch): Wand-Nr., Breite, Höhe, Abstand von der linken Wandecke.
- **Treppenhausabschnitt:** einer je Geschoss, enthält den Geschossnamen.

## Zeichnen aus der Datenaufnahme

- Schaltflächen „Dieses Geschoss zeichnen“ und „Alle Geschosse zeichnen“.
- Wandzug aus den Innenmaßen, Wandachse um die halbe Wanddicke nach außen versetzt, Fenster und Türen an der angegebenen Wand, Raum mit Name, Nummer und Fläche.
- Räume ohne Lageangabe werden nebeneinander gestellt. Maßstab wird automatisch gewählt.
- Neu zeichnen ersetzt nur die generierten Elemente, Handgezeichnetes bleibt.
- Warnungen, wenn ein Wandzug nicht schließt, eine Öffnung über das Wandende ragt oder eine Wand-Nr. ungültig ist.

## Speichern, Import und Export

- Automatische Zwischenspeicherung im Browser.
- **Dateinamen:** konstanter Teil + „_“ + Datum im Format JJJJ-MM-TT, zum Beispiel `grundriss_projekt_2026-12-21.json`, `grundriss_datenerfassung_2026-12-21.csv`, `grundriss_EG_2026-12-21.svg`.
- **Datei speichern / Datei öffnen:** Projekt als JSON mit Datenblättern, Zeichnungen, Schriftfeld und Revisionen.
- **In Ordner speichern:** frei wählbarer Ordner des Nutzers. Schreibt die Projekt-JSON, eine CSV der Datenerfassung und je Geschoss eine SVG.
- **Aus Ordner öffnen:** lädt die neueste Projekt-JSON aus dem gewählten Ordner.
- Zusätzlich SVG kopieren, SVG laden und PNG laden für das aktuelle Geschoss.
- Wo der Browser keine Ordnerwahl erlaubt, Rückfall auf Download.

## Symbole & Normen

Tabellen mit allen Elektrosymbolen, Hutschienengeräten und Leitungstypen, eine Normtabelle (DIN 18015-2, DIN VDE 0100, DIN 1356, DIN 6771 / ISO 7200, DIN EN 60617) und die Schutzbereiche im Bad nach DIN VDE 0100-701. Hinweis, dass die Übersicht die Norm nicht ersetzt und Elektroarbeiten nur durch eine Elektrofachkraft erfolgen.
