# Radlogistik in OpenStreetMap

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

👉 [Wiki Openstreetmap Cargobike](https://wiki.openstreetmap.org/wiki/Cargobike)

# Lieferzonen

## 1. Lieferzone am Fahrbahnrand

Lieferplätze für Lastenräder können auch mit den `parking:lane`-Tags erfasst werden.  Das eignet sich, wenn die Lieferzone Teil einer Parkreihe am Straßenrand ist.

- `parking:lane:right` = `delivery`
- `parking:condition:right` = `delivery`
- `capacity:parking:lane:right:cargo_bike` = `2`


#### Erklärung
- `parking:lane:right=delivery` → am rechten Fahrbahnrand ist die Nutzung für Lieferzwecke vorgesehen.  
- `parking:condition:right=delivery` → bestätigt die Parkregel (Lieferverkehr).  
- `capacity:parking:lane:right:cargo_bike=2` → es gibt zwei Stellplätze für Cargobikes.  

## 2. separate Fläche als Ladezone
Zum Beispiel arkbucht zwischen Baumreigen
Be- und Entladen frei
Möglich als Punkt, Fläche
- amenity=parking
- parking=*
 - orientation=*
- restriction=loading_only oder delivery

## 3. komplette Straße als Lieferzone für Cargobikes

Eine Lieferzone (z. B. vor Geschäften oder in einer Wohnstraße) kann in OSM wie folgt erfasst werden:

- `highway`= `service`
- `service`= `loading_area`
- `access`= `delivery`
- `cargo_bike`= `designated`
- `capacity:cargo_bike`= `3`

#### Erklärung
- `highway=service` + `service=loading_area` → definiert den Bereich als Ladezone.  
- `access=delivery` → Nutzung ist auf Lieferungen beschränkt.  
- `cargo_bike=designated` → ausdrücklich für Lastenräder vorgesehen.  
- `capacity:cargo_bike=3` → Anzahl der Stellplätze bzw. Ladeplätze für Cargobikes.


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
- https://github.com/MunichWays/bike-infrastructure/wiki/Umlaufgitter

## Links
- uMap Karte https://umap.openstreetmap.de/de/map/radlogistik-munichways-cargo_108462

