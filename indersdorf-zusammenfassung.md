# Projekt Indersdorf – Zusammenfassung
Stand: 14. Dezember 2026

---

## 1. Projektüberblick

Ziel: Bestandsbau (kein Architektenplan vorhanden) digital aufnehmen und einen Grundriss inkl. Elektroinstallationsplan erstellen.

---

## 2. Artefakte

### 🛠️ Grundriss Aufmaß & Zeichenbrett
**URL:** https://claude.ai/artifact/da0804c7-f3cc-43e5-8702-ea8795c1d335  
**Erstellt:** 2026-12-08  
**Typ:** Interaktive HTML-Anwendung (3 Tabs)

| Tab | Inhalt |
|---|---|
| 📏 Aufmaß-Anleitung | 6-schrittiger Workflow + 15-Punkte-Checkliste |
| ✏️ Zeichenbrett | Canvas mit Rastersnap, Wand/Tür/Fenster/Treppe/Text, Elektrosymbole, Maßstab 1:50/1:100/1:200, Undo, PNG-Export |
| 🔌 Symbole & Normen | DIN-Symbole, Normtabelle (DIN 18015, VDE 0100), Schutzbereichszonen Bad |

**Erweiterungen (zuletzt ergänzt):**
- Erweiterte Elektrosymbole: Wechselschalter, Dimmer, Bewegungsmelder, Klingel, Netzwerk, TV/SAT, CEE 400V, Rauchmelder, FI-Schutzschalter, Erdung, TAE, Leerrohraustritt, Mantelleitungen, UP-Verteiler, AP-Verteiler
- DIN 6771 / ISO 7200 Zeichnungsrahmen mit Schriftfeld inkl. „Geprüft"-Felder und Revisionstabelle

### 📄 Lovable Prompt – GrundrissStudio
**Typ:** Claude Docs Dokument  
**Erstellt:** 2026-12-11  
**Inhalt:** KI-Baukasten-Prompt für einen vollwertigen Grundrisseditor (DIN 1356, 2D/3D, Bemaßung, Export)

---

## 3. Herunterladbare Dateien (aus den Chats)

| Datei | Beschreibung |
|---|---|
| `grundriss.html` | Lokale Kopie des Zeichenbrett-Artefakts (ggf. nicht ganz aktuell) |
| `grundriss-anleitung.md` | Aufmaß-Anleitung als Markdown |
| `grundriss-referenz.pdf` | 3-seitiges PDF: DIN-Symbole, Normen, Schutzbereichszonen |
| `Prompt1_Grundgeruest_DE.md` | Lovable Prompt Phase 1: Grundgerüst (Einzelraum, DIN-Rahmen, Maßtabelle) |
| `Prompt2_Wandbearbeitung_DE.md` | Lovable Prompt Phase 2: Wandbearbeitung & Öffnungen |
| `Prompt3_Installationen_DE.md` | Lovable Prompt Phase 3: Installationen & Layer |
| `Prompt4_3D_Export_Zeichnungsrahmen_DE.md` | Lovable Prompt Phase 4: 3D, Export & Zeichnungsrahmen |

---

## 4. Wichtige Entscheidungen & Parameter

### Grundriss-Zeichenbrett
- Norm: DIN 18015 / VDE 0100
- Maßstäbe: 1:50 / 1:100 / 1:200
- Schriftfeld nach DIN 6771 / ISO 7200

### Lovable GrundrissStudio
- Norm: DIN 1356 (Architektur-Grundriss)
- Einheiten: mm/cm/m (frei wählbar)
- Maßstab: automatisch
- 3D: Medium (Texturen, Türen/Fenster sichtbar)
- Wandstärken: Außenwand WA1 = 0,27 m · Innenwand WI1 = 0,19 m
- Symbolische Maßnamen: L1, B1, H1, WA1, WI1
- Zeichnungsrahmen: DIN 824 + ISO 7200 Schriftfeld
- Export: PNG / PDF / DXF / SVG
- Sprache Prompts: Deutsch (inkl. Umlaute ä, ö, ü, ß)

---

## 5. Offene Punkte / mögliche Erweiterungen

- Grundriss-Zeichenbrett: lokale HTML-Datei mit neuestem Stand (Geprüft-Felder, Revisionstabelle) neu exportieren
- Mehrere Stockwerke (Layer-Tabs)
- Automatische Raumflächenberechnung
- SVG-Export für CAD-Import
- Lovable-Prompts in Lovable tatsächlich ausführen und Ergebnis testen

---

## 6. Chat-Links

| Thema | Link |
|---|---|
| Grundriss Bestandsbau & Zeichenbrett | https://claude.ai/chat/aebe3ded-7b37-40c5-b582-71210ef28d61 |
| Lovable Prompt GrundrissStudio | https://claude.ai/chat/f6282701-7e19-4b18-a30c-ffa1101411a6 |
