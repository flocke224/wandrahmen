# Wandrahmen-Planer

**Stuck- und Styroporrahmen planen, bevor gesägt wird.**
Der Planer zeigt deine Wand mit allen Rahmen, Türen und Möbeln maßstabsgetreu, bemaßt alles bis auf den Millimeter und rechnet aus, wie viele Leisten du kaufen und wie du sie zuschneiden musst.

**[▶ Planer öffnen](https://BENUTZERNAME.github.io/wandrahmen/)** · kostenlos, ohne Anmeldung, auf Deutsch und Englisch

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/planer-dunkel.png">
  <img src="docs/planer-hell.png" alt="Wandrahmen-Planer: Wand mit sechs Kassettenrahmen, Brüstungsleiste und vollständiger Bemaßung">
</picture>

---

## So funktioniert's

1. **Wand eingeben** – Breite, Höhe und Farbe. Optional ein Foto der echten Wand als Hintergrund.
2. **Rahmen anordnen** – eine Vorlage wählen oder Reihen, Anzahl und Abstände selbst festlegen.
3. **Türen, Fenster und Möbel ergänzen** – so siehst du sofort, ob etwas im Weg ist.
4. **Ergebnis mitnehmen** – Materialbedarf, Kosten und Zuschnittliste ablesen oder als PDF für den Baumarkt und die Werkstatt speichern.

<img src="docs/einstellungen.png" alt="Einstellungen für Wand und Rahmen links, Materialbedarf und Zuschnittliste rechts">

---

## Funktionen

### Rahmen
- Eine Reihe oder zwei Reihen mit Brüstungsleiste – der klassische Altbau-Look mit Kassetten oben und unten
- Anzahl der Rahmen, Leistenbreite und alle Abstände frei einstellbar, optional ein breiteres Mittelfeld
- Sockel- und Deckenleiste zuschaltbar
- Fünf Vorlagen mit kleiner Vorschau zum schnellen Start

### Türen, Fenster und Möbel
- Tür, Fenster, Steckdose, Sofa, Bett, Sideboard, Fernseher, Bild, Wandleuchte und eigene Möbel mit Breite, Höhe und Tiefe
- Möbel erscheinen als halbtransparente Umrisse – die Rahmen dahinter bleiben sichtbar
- Position wahlweise ab linker oder rechter Kante, Boden, Decke oder Wandmitte
- Eigene Möbel lassen sich als Vorlage unter **Meine Möbel** merken
- Hinweise, wenn eine Tür einen Rahmen schneidet, eine Steckdose auf einer Leiste liegt oder etwas über die Wand ragt

### Bemaßung
- Kettenmaße für alle Abstände und Rahmengrößen
- Bezugsmaße ab der Ecke unten links – praktisch zum Anzeichnen mit Zollstock oder Laser
- Person mit 1,75 m als Größenvergleich
- Vergrößerte Ansicht mit Zoomen per Fingergeste
- Die Wandansicht behält ihre Höhe – beim Ändern der Maße springt nichts auf der Seite
- Beim Scrollen läuft eine kleine Vorschau der Wand mit – so siehst du jede Änderung sofort, auch weit unten in den Einstellungen

### Material und Kosten
- Leistenmeter, Stückzahl inklusive Verschnitt und Anzahl der Gehrungsschnitte
- Brüstungs-, Sockel- und Deckenleiste getrennt berechnet, Türen und Fenster werden abgezogen
- Kosten bei eingetragenen Stückpreisen
- Zuschnittliste mit Außen- und Innenmaßen

### PDF für die Umsetzung

<p>
  <img src="docs/pdf-seite-1.png" width="49%" alt="PDF Seite 1: fertige Wandansicht, Kennzahlen und Materialliste">
  <img src="docs/pdf-seite-2.png" width="49%" alt="PDF Seite 2: Maßzeichnung mit Positionsnummern, Zuschnittliste und Montagepositionen">
</p>

Drei Seiten zum Ausdrucken:
- **Seite 1:** So sieht die Wand fertig aus, dazu Kennzahlen, Material und Kosten
- **Seite 2:** Maßzeichnung mit **Positionsnummern** an jedem Rahmen, passend zu Zuschnittliste und Montagepositionen
- **Seite 3:** Türen, Fenster, Möbel, alle Einstellungen und Tipps zur Verarbeitung

### Speichern und Teilen
- Einstellungen werden automatisch im Browser gespeichert
- Mehrere **Varianten** unter eigenem Namen sichern und vergleichen
- **Konfiguration** als `.json`-Datei sichern und später oder auf einem anderen Gerät wieder öffnen
- Zuschnittliste in die Zwischenablage kopieren, Wandansicht als PNG speichern
- Rückgängig für bis zu 80 Schritte

### Auch unterwegs

<p>
  <img src="docs/mobil.png" width="32%" alt="Planer auf dem iPhone: Wandansicht und Einstellungen">
  <img src="docs/mobil-ergebnis.png" width="32%" alt="Planer auf dem iPhone: Materialbedarf und Zuschnittliste">
</p>

- Für Handy und Tablet optimiert, mit einblendbarer Ergebnisleiste
- Auf dem Handy startet die Wandansicht ohne Maßketten, damit die Wand groß bleibt – ein Schalter blendet sie bei Bedarf ein
- Tag-, Nacht- und Automatikmodus
- Komplett auf **Deutsch oder Englisch** umschaltbar, inklusive Zahlenformat und PDF
- Seitenbreite am Rechner per Knopf (iPad, Laptop, Monitor, Voll) oder durch Ziehen am Rand

---

## Tastenkürzel

| Kürzel | Aktion |
| --- | --- |
| `Strg` + `Z` / `Cmd` + `Z` | Rückgängig |
| Doppelklick auf einen Seitenrand | Seitenbreite zurücksetzen |
| `←` / `→` auf einem Seitenrand | Seitenbreite in Schritten ändern |
| `Esc` | Vergrößerte Ansicht schließen |

---

## Datenschutz

Alles bleibt **auf deinem Gerät**. Eingaben, Varianten, Vorlagen und Fotos werden nur im Browser gespeichert (`localStorage`). Es gibt keinen Server, kein Konto und kein Tracking.

Von außen geladen werden nur die Schrift *Inter* von Google Fonts und die PDF-Bibliothek [jsPDF](https://github.com/parallax/jsPDF) – Letztere erst beim Klick auf **PDF erstellen**.

Gespeichert wird pro Browser. Wichtige Planungen deshalb zusätzlich mit **Konfiguration sichern** als Datei ablegen.

---

## Technik

- Eine einzige Datei `index.html` – HTML, CSS und JavaScript ohne Framework und ohne Build-Schritt
- Zeichnung als SVG, skaliert flüssig mit der Fensterbreite
- PDF-Erzeugung mit jsPDF 2.5.1
- Läuft in aktuellen Versionen von Chrome, Edge, Safari und Firefox

**Offline nutzen:** `index.html` herunterladen und per Doppelklick öffnen. Nur für das PDF wird einmalig eine Internetverbindung gebraucht.

<details>
<summary>Aufbau der Konfigurationsdatei</summary>

```json
{
  "app": "wandrahmen-planer",
  "version": 1,
  "savedAt": "2026-11-30T21:00:00.000Z",
  "name": "Wohnzimmer",
  "settings": { "wW": 400, "wH": 260, "layout": "2", "cols": 3, "colsLow": 3, "obs": [] },
  "photo": null
}
```

Alle Maße in Zentimetern.
</details>

---

## Hinweis

Der Planer ist eine Planungshilfe. Wände und Decken sind selten exakt gerade – miss vor dem Zuschnitt an der Wand nach. Styroporleisten nur mit lösemittelfreiem Kleber verarbeiten.

## Lizenz

[MIT](LICENSE) © 2026 Florian Krämer
