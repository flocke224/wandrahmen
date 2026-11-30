# Wandrahmen-Planer

Plane Stuck- und Styroporrahmen für deine Wand, bevor du sägst: Rahmen anordnen, mit Türen, Fenstern und Möbeln abgleichen, alle Maße ablesen und den Materialbedarf samt Kosten ausrechnen lassen.

**[▶ Planer öffnen](https://flocke224.github.io/wandrahmen/)**

<img width="1379" height="1119" alt="Bildschirmfoto 2026-11-30 um 22 58 50" src="https://github.com/user-attachments/assets/93ad0b28-3c5d-44c9-b4a6-02e2f3d8cee4" />

Der Planer ist eine einzige HTML-Datei. Du musst nichts installieren und brauchst kein Konto, er läuft komplett im Browser – am Rechner, Tablet und Handy.

---

## Funktionen

### Rahmen planen
- Wandbreite, Wandhöhe, Wandfarbe und Leistenfarbe frei einstellbar
- **Eine Reihe** oder **zwei Reihen** mit Brüstungsleiste (Kassetten oben und unten)
- Anzahl der Rahmen pro Reihe, Leistenbreite, Abstände seitlich, oben, unten und zwischen den Rahmen
- Breiteres Mittelfeld bei ungerader Rahmenanzahl
- Optional Sockelleiste und Deckenleiste
- Vorlagen zum schnellen Start: *Kassetten oben + unten*, *Drei Felder*, *Großes Mittelfeld*, *Hohe schmale Felder*, *Ein Feld*

### Türen, Fenster und Möbel
- Tür, Fenster, Steckdose/Schalter, Sofa, Bett mit Kopfteil, Sideboard, Fernseher, Bild/Spiegel, Wandleuchte und eigene Möbel
- Eigene Möbel mit Name, Breite/Länge, Höhe und Tiefe
- **Bezugspunkt wählbar** über neun Punkte: von links, rechts oder zur Mitte und vom Boden, von der Decke oder zur Mitte – beim Umschalten bleibt das Element an seinem Platz
- Möbel mit „Merken“ als Vorlage unter **Meine Möbel** speichern
- Hinweise, wenn Türen oder Fenster einen Rahmen schneiden, eine Steckdose auf einer Leiste liegt oder etwas über die Wand ragt

### Bemaßung und Ansicht
- **Kettenmaße** links, unten und – bei unterschiedlicher Teilung – auch oben
- **Bezugsmaße ab der Ecke unten links**: steigende Bemaßung mit Nullpunkt in der Ecke
- Person mit 1,75 m als Größenvergleich
- Eigenes Foto der Wand als Hintergrund, Wandfarbe stufenlos darüberlegen
- Vergrößerte Ansicht mit Zoomen per zwei Fingern

### Material, Kosten und Export
- Leistenmeter, Anzahl der Leisten (inklusive Verschnitt) und Gehrungsschnitte
- Brüstungs-, Sockel- und Deckenleiste getrennt berechnet, Türen und Fenster werden abgezogen
- Kosten bei eingetragenen Stückpreisen
- **Zuschnittliste** mit Außen- und Innenmaßen, gruppiert nach gleichen Rahmen
- **PDF** mit drei Seiten: fertige Ansicht, Kennzahlen, Material und Kosten, Maßzeichnung, Zuschnittliste, Montagepositionen, Elemente, Einstellungen und Verarbeitungshinweise
- Wandansicht als **PNG** sichern, Zuschnittliste in die Zwischenablage kopieren

### Speichern
- Einstellungen werden automatisch im Browser gespeichert
- Mehrere **Varianten** unter eigenem Namen sichern und laden
- **Konfiguration sichern** als `.json`-Datei und später wieder öffnen – auch zum Weitergeben an andere Geräte oder Personen
- Rückgängig-Funktion für bis zu 80 Schritte

### Bedienung
- Apple-ähnliches Design mit **Tag-, Nacht- und Automatikmodus**
- **Deutsch und Englisch** per Knopf in der Navigation umschaltbar – inklusive Ergebnissen, Hinweisen, Zahlenformat, Dateinamen und PDF. Beim ersten Aufruf richtet sich die Sprache nach dem Browser
- Seitenbreite per Buttons (**iPad, Laptop, Monitor, Voll**) oder durch Ziehen an den Seitenrändern
- Für Handys optimiert, mit einblendbarer Ergebnisleiste und Nach-oben-Button

---

## Tastenkürzel

| Kürzel | Aktion |
| --- | --- |
| `Strg` + `Z` / `Cmd` + `Z` | Rückgängig |
| Doppelklick auf einen Seitenrand | Seitenbreite zurücksetzen |
| `←` / `→` auf einem Seitenrand | Seitenbreite in Schritten ändern |
| `Esc` | Vergrößerte Ansicht schließen |

---

## Nutzung

**Online:** Den Link oben öffnen. Am iPhone oder iPad über *Teilen → Zum Home-Bildschirm* wie eine App ablegen.

**Offline:** `index.html` herunterladen und per Doppelklick im Browser öffnen. Nur für den PDF-Export braucht der Planer einmalig eine Internetverbindung.

---

## Datenschutz

Alle Eingaben, Varianten, Vorlagen und Fotos bleiben **lokal in deinem Browser** (`localStorage`). Es gibt keinen Server, kein Konto und kein Tracking.

Von außen geladen werden nur:
- die Schrift *Inter* von Google Fonts (wenn die Systemschrift nicht verfügbar ist)
- die PDF-Bibliothek [jsPDF](https://github.com/parallax/jsPDF) von cdnjs, und zwar erst beim Klick auf **PDF erstellen**

Die gespeicherten Daten gelten pro Browser und pro Adresse. Wer die Browserdaten löscht, setzt den Planer zurück – wichtige Planungen deshalb zusätzlich als Konfigurationsdatei sichern.

---

## Technik

- Eine einzelne Datei `index.html` mit HTML, CSS und JavaScript, ohne Build-Schritt und ohne Framework
- Zeichnung als SVG, skaliert flüssig mit der Fensterbreite
- PDF-Erzeugung mit jsPDF 2.5.1
- Benötigt einen aktuellen Browser (Chrome, Edge, Safari oder Firefox ab Version 2024)

### Konfigurationsdatei

Die gesicherte `.json`-Datei hat diesen Aufbau:

```json
{
  "app": "wandrahmen-planer",
  "version": 1,
  "savedAt": "2026-11-30T21:00:00.000Z",
  "name": "Wohnzimmer Kassetten",
  "settings": { "wW": 400, "wH": 260, "layout": "2", "cols": 3, "obs": [] },
  "photo": null
}
```

Alle Maße sind in Zentimetern angegeben.

---

## Veröffentlichen mit GitHub Pages

1. `index.html` in dieses Repository hochladen
2. **Settings → Pages → Deploy from a branch → main / (root) → Save**
3. Nach ein bis zwei Minuten ist der Planer unter `https://BENUTZERNAME.github.io/wandrahmen/` erreichbar

---

## Hinweis

Der Planer ist eine Planungshilfe. Wände und Decken sind selten exakt gerade – alle Maße vor dem Zuschnitt an der Wand prüfen. Styroporleisten nur mit lösemittelfreiem Kleber verarbeiten.

## Lizenz

[MIT](LICENSE) © 2026 Florian Krämer
