# Cargobikes in OpenStreetMap

Cargobikes (Lastenräder) spielen eine wachsende Rolle in der urbanen Mobilität.  
Im OpenStreetMap-Kontext werden sie sowohl als **Transportmittel** (z. B. Radverkehrsinfrastruktur, Parkplätze, Sharing-Angebote) als auch als **Kartierungsobjekte** berücksichtigt.

## Mögliche Relevanz in OSM
- **Infrastruktur:** Abstellanlagen für Lastenräder, Ladezonen, Rampen, Durchfahrtsbreiten.  
- **Sharing:** Stationen und Anbieter von Cargobike-Sharing.  
- **Restriktionen:** Wege oder Barrieren, die speziell für Cargobikes zugelassen oder ausgeschlossen sind.  
- **Nutzungshinweise:** Zusätzliche Attribute wie Breite, Tragfähigkeit oder Nutzungsbeschränkungen.

## Ziel der Seite
- Beispiele sammeln, wie Cargobikes in OSM erfasst werden können.  
- Vorschläge für einheitliche Tags dokumentieren.  
- Bestehende Good-Practice-Beispiele verlinken.  
- Austausch zwischen Mapper*innen anregen.

---

👉 Dieser Text ist ein erster Entwurf. Inhalte und Struktur können gerne ergänzt, angepasst und erweitert werden.

# Restriktionen

## Umlaufgitter / Drängelgitter

OSM Overpassturbo Abfrage

```
[out:json][timeout:180];
// --- München als Suchfläche
{{geocodeArea:München}}->.a;

// --- Umlaufgitter
(
  node(area.a)["barrier"="cycle_barrier"];
  way(area.a)["barrier"="cycle_barrier"];
  relation(area.a)["barrier"="cycle_barrier"];
);

// --- Ausgabe
out tags geom;

```