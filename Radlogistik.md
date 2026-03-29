# Radlogistik in OpenStreetMap

Cargobikes (Lastenräder) spielen eine wachsende Rolle in der urbanen Mobilität.  
Im OpenStreetMap-Kontext werden sie sowohl als **Transportmittel** (z. B. Radverkehrsinfrastruktur, Parkplätze, Sharing-Angebote) als auch als **Kartierungsobjekte** berücksichtigt.

👉 **[Zur Karte Radlogistik – MunichWaysCargo](https://www.munichways.de/karte-radlogistik/)**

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

# Lastenradparken

| <img width="103" height="220" alt="Lastenradparken" src="https://github.com/user-attachments/assets/7667d61b-6006-4758-8847-c7c5220e606c"/> |
| --- |
| `amenity=bicycle_parking` |
| `cargo_bike=designated` - Zusatzzeichen 1010-69 |

| <img width="586" height="457" alt="Lastenradparken_1" src="https://github.com/user-attachments/assets/cc2d6071-3632-422b-a59e-68936e1fdf9c" /> | <img width="586" height="457" alt="Lastenradparken_2" src="https://github.com/user-attachments/assets/989f655c-c735-40d6-8e18-e2021f6f5087" /> |
| --- | --- |
| `bicycle_parking=floor` ohne Sicherungsmöglichkeit | `bicycle_parking=stands` - mit Bügel zur Sicherung)

- `capacity=13` - ein Bügel entspricht `capacity=2`
- `capacity:cargo_bike=3` - mit Every Door App als workaround unter description eintragen

- `covered=no` -nicht vor Regen geschützt

👉 [Unterwegs mit der App Every Door OSM ergänzen](https://github.com/MunichWays/OSM/wiki/How-To-OSM-Radverkehr#every-door-app)

# Lieferzonen

## 1. Lieferzone am Fahrbahnrand

Lieferplätze für Lastenräder können auch mit den `parking:lane`-Tags erfasst werden.  Das eignet sich, wenn die Lieferzone Teil einer Parkreihe am Straßenrand ist.

<img width="101" height="218" alt="Lieferzone" src="https://github.com/user-attachments/assets/892df3f5-fedd-4f0d-9471-59711ef13ac4" />

Wie lauten die OSM Tags für: 

- **Geoportal**: Parkregel: Absolutes Halteverbot 7-20 Uhr, Bewohnerparken 20-23 Uhr, Wirtschaftsverkehr: Lade- und Lieferbereich (auch temporär), Anzahl: 3
- **Schild** Absolutes Haltverbot: "werktags 7-20 h", "Lieferverkehr frei", "werktags 20-23 h" Bewohner mit Parkausweis Franziskanerstraße frei"

<img src="https://upload.wikimedia.org/wikipedia/commons/e/e6/Zusatzzeichen_1026-35_-_Lieferverkehr_frei%2C_StVO_1992.svg" 
     alt="Schild 1992 Lieferverkehr frei" 
     width="10%">
[restriction:conditional](https://wiki.openstreetmap.org/wiki/Key:restriction:conditional)
- `parking:right:restriction:conditional=none @ delivery` plus `;no_stopping @ (Mo-Fr 07:00-20:00);residents @ (Mo-Fr 20:00-23:00)`
oder `parking:right:restriction:conditional=no_stopping @ (Mo-Sa 07:00-23:00; PH off); none @ (delivery AND Mo-Sa 07:00-20:00; PH off); none @ (residents AND Mo-Sa 20:00-23:00; PH off)` bei beiden kam eine Syntax Warnung in JOSM, ist in Klärung (2025-10-28 Rosenheimer Str)

- `parking:right=lane` auf der Straße oder `parking:right=street_side` im Seitenraum
- `parking:right:restriction=no_stopping` [restriction](https://wiki.openstreetmap.org/wiki/DE:Key:restriction)
- `parking:right:zone=Franziskanerstraße` [zone](https://wiki.openstreetmap.org/wiki/Key:zone)

Andere Varianten:
- `parking:right:capacity=3` (3 Stellplätze, selten genutzt, ergibt sich aus der Länge)
- `capacity:parking:lane:right:cargo_bike` = `2` (Spezialfall Lastenräder)
- `cargo_bike`= `designated`
- `capacity:cargo_bike`= `3` (eher genutzt bei Fahrradabstellplätzen)

Nicht in München:

<img src="https://upload.wikimedia.org/wikipedia/commons/0/03/Hungary_road_sign_H-058.svg" 
     alt="Hungary_road_sign_H-058" 
     width="10%">

- parking:side:[restriction](https://wiki.openstreetmap.org/wiki/DE:Key:restriction)=loading_only
Ladezone. Impliziert, dass Parken nicht erlaubt ist, aber Fahrzeuge zum Ein- und Ausladen oder Ein- und Aussteigen von Mitfahrenden halten können.


Alle Details: [Helfer_bei_der_Aktualisierung_veralteter_parking:lane=*_und_parking:condition=*-Daten](https://wiki.openstreetmap.org/wiki/DE:Street_parking#Helfer_bei_der_Aktualisierung_veralteter_parking:lane=*_und_parking:condition=*-Daten)

Seit Dezember 2022 gibt es ein neues Schema, veraltete Tags finden:
```
[out:json];
(
  // falsch:  parking:lane...
  // richtig: parking:<side>=lane
  way[~"^parking:lane.*$"~"."]({{bbox}});
  
// falsch:  parking:condition...
// richtig: parking:<side>:condition...  
  way[~"^parking:condition.*$"~"."]({{bbox}});
);
out body;
>;
out skel qt;
```

## 2. separate Fläche oder Punkt als Ladezone
Zum Beispiel Parkbucht zwischen Baumreigen
Be- und Entladen frei
Möglich als Punkt, Fläche
- `amenity=parking`
- `access=delivery`
- `orientation=parallel` ...
- `restriction=loading_only` 
- `cargo_bike=designated` → ausdrücklich für Lastenräder vorgesehen.  
- `capacity:cargo_bike=3` → Anzahl der Stellplätze bzw. Ladeplätze für Cargobikes.

## 3. separate Straße als Lieferzone
Eine Lieferzone (z. B. vor Geschäften oder in einer Wohnstraße) kann in OSM wie folgt erfasst werden:
- `highway`= `service` (separate Linie/Straße)
- `service`= `loading_area`
- `access`= `delivery`
- `cargo_bike`= `designated`
- `capacity:cargo_bike`= `3`

#### Erklärung
- `highway=service` + `service=loading_area` → definiert die Straße als Ladezone.  
- `access=delivery` → Nutzung ist auf Lieferungen beschränkt.  
- `cargo_bike=designated` → ausdrücklich für Lastenräder vorgesehen.  
- `capacity:cargo_bike=3` → Anzahl der Stellplätze bzw. Ladeplätze für Cargobikes.

- [OSM Verkejrswende Wiki: How_to_map Ladezone](https://wiki.openstreetmap.org/wiki/Verkehrswende-Meetup/Parkraum/How_to_map_a#Ladezone_/_Be-_und_Entladen_frei)
- [Karte: Geoportal München Fachdaten: Ruhender verkehr > "Laden, Leisten, Liefern"](https://geoportal.muenchen.de/portal/master/?Map/layerIds=851e75b3-b26e-4e19-b3fe-682abb034756,mor_wfs:opendata_ruhver_mim_fahrverbot_poly,mor_wfs:opendata_ruhver_parkseiten_laden_liefern_leisten&visibility=true,false,true&transparency=0,0,0&Map/center=[691298.8550060401,5334831.810320525]&Map/zoomLevel=6)
- [opendata_ruhver_parkseiten_laden_liefern_leisten](https://opendata.muenchen.de/dataset/opendata_ruhver_parkseiten_laden_liefern_leisten)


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

# How to uMap Karte Radlogistik MunichWaysCargo

1. vollständiges Backup lokal speichern: Symbol links "Teilen und Herunterladen" > vollständiges Backup
- Kurzlink zu Karte: [munichways.de/karte-radlogistik](https://www.munichways.de/karte-radlogistik/)

## Von OSM importieren

### Lastenradparken

```
[out:json][timeout:180];

// --- Suchgebiet: München
{{geocodeArea:München}}->.a;

// A) Exklusive/typisierte Cargobike-Stellplätze
(
  node(area.a)["amenity"="bicycle_parking"]["bicycle_parking"="cargo_bike"];
  way(area.a)["amenity"="bicycle_parking"]["bicycle_parking"="cargo_bike"];
  relation(area.a)["amenity"="bicycle_parking"]["bicycle_parking"="cargo_bike"];
)->.type_cargo;

// B) Abstellanlagen mit separater Cargobike-Kapazität
(
  node(area.a)["amenity"="bicycle_parking"]["capacity:cargo_bike"];
  way(area.a)["amenity"="bicycle_parking"]["capacity:cargo_bike"];
  relation(area.a)["amenity"="bicycle_parking"]["capacity:cargo_bike"];
)->.cap_cargo;

// C) Abstellanlagen mit Attribut cargo_bike=*
(
  node(area.a)["amenity"="bicycle_parking"]["cargo_bike"~"^(yes|designated|only)$", i];
  way(area.a)["amenity"="bicycle_parking"]["cargo_bike"~"^(yes|designated|only)$", i];
  relation(area.a)["amenity"="bicycle_parking"]["cargo_bike"~"^(yes|designated|only)$", i];
)->.attr_cargo;

// D) Beschreibung enthält "cargo_bike" (workaround für Every Door App)
(
  node(area.a)["amenity"="bicycle_parking"]["description"~"cargo_bike", i];
  way(area.a)["amenity"="bicycle_parking"]["description"~"cargo_bike", i];
  relation(area.a)["amenity"="bicycle_parking"]["description"~"cargo_bike", i];
)->.desc_cargo;

// --- Alles zusammen
(.type_cargo; .cap_cargo; .attr_cargo; .desc_cargo;);
// auch Linien und Flächen als Punkt für uMap
out tags center;
```

Decription-Einträge finden und in OSM in korrekten Tag übertragen

```
[out:json][timeout:180];
// --- Suchgebiet: München
{{geocodeArea:München}}->.a;
// Beschreibung enthält "cargo_bike" (workaround für Every Door App)
(
  node(area.a)["amenity"="bicycle_parking"]["description"~"cargo_bike", i];
  way(area.a)["amenity"="bicycle_parking"]["description"~"cargo_bike", i];
  relation(area.a)["amenity"="bicycle_parking"]["description"~"cargo_bike", i];
)->.desc_cargo;
// --- Alles zusammen
(.desc_cargo;);
// auch Linien und Flächen als Punkt für uMap
out tags center;
``` 

#### Pop-Up Vorlage uMap
``` 
# Tag Cargo_bike
[[https://wiki.openstreetmap.org/wiki/DE:Tag:amenity%3Dbicycle_parking|Einrichtung]]  : {amenity}
Anzahl Lastenräder: {capacity:cargo_bike}
Anzahl Fahrräder: {capacity}
[[https://wiki.openstreetmap.org/wiki/DE:Key:cargo_bike|cargo_bike]]: {cargo_bike}
{description}
[[https://github.com/MunichWays/OSM/wiki/How-To-OSM-Radverkehr|➡️ OSM Anleitung im Wiki]]
{{https://www.munichways.de//img/legende/Verkehrszeichen-Lastenradparken.jpg|100}}
``` 
### Lieferparkplätze allgemein
exclusives Parken für Lieververkehr

```
[out:json][timeout:180];

// --- Suchgebiet: München
{{geocodeArea:München}}->.a;

// ==================================================
// 1) Lieferzonen am Fahrbahnrand
// ==================================================

// Klassisches Schema
(
  way(area.a)["parking:lane:left"="delivery"];
  way(area.a)["parking:lane:right"="delivery"];
  way(area.a)["parking:lane:both"="delivery"];

  way(area.a)["parking:condition:left"="delivery"];
  way(area.a)["parking:condition:right"="delivery"];
  way(area.a)["parking:condition:both"="delivery"];
)->.classic;

// Streetside Parking Schema
(
  way(area.a)["parking:both:access"="delivery"];
  way(area.a)["parking:left:access"="delivery"];
  way(area.a)["parking:right:access"="delivery"];
)->.streetside;

// ==================================================
// 2) Separate Fläche oder Punkt als Ladezone
// ==================================================
(
  node(area.a)["amenity"="parking"]["access"="delivery"];
  way(area.a)["amenity"="parking"]["access"="delivery"];
  relation(area.a)["amenity"="parking"]["access"="delivery"];
)->.ladeflaeche;

// ==================================================
// 3) Separate Straße als Lieferzone
// ==================================================
(
  way(area.a)["highway"="service"]["service"="loading_area"]["access"="delivery"];
  relation(area.a)["highway"="service"]["service"="loading_area"]["access"="delivery"];
)->.lieferstrasse;

// ==================================================
// Alles zusammen ausgeben
// ==================================================
(.classic; .streetside; .ladeflaeche; .lieferstrasse;);
out tags geom;
```

## Daten aus dem Open Data Portal importieren

### eingeschränktes Parkverbot Laden Liefern Leisten

1. **Quelle öffnen**  
   [Open Data Portal München](https://opendata.muenchen.de/dataset/opendata_ruhver_parkseiten_laden_liefern_leisten/resource/c84fc97a-4639-4aa4-97e5-6fcf896ada26)  

   Das Portal liefert GeoJSON im Koordinatensystem **EPSG:25832 (UTM)**.  
   uMap benötigt jedoch **WGS84 (EPSG:4326)** – sonst bleibt die Ebene leer.

2. **Korrekte Abfrage**  
   - Original-Link:  
     ```
     http://geoportal.muenchen.de/geoserver/mor_wfs/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=mor_wfs:opendata_ruhver_parkseiten_laden_liefern_leisten&outputFormat=application/json
     ```
   - Ergänzt um `&srsName=EPSG:4326`:  
     ```
     https://geoportal.muenchen.de/geoserver/mor_wfs/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=mor_wfs:opendata_ruhver_parkseiten_laden_liefern_leisten&outputFormat=application/json&srsName=EPSG:4326
     ```


3. **Import in uMap**  
   - [Inhalt vom ergänzten Link oben](https://geoportal.muenchen.de/geoserver/mor_wfs/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=mor_wfs:opendata_ruhver_parkseiten_laden_liefern_leisten&outputFormat=application/json&srsName=EPSG:4326
) aufrufen (wenn beim ersten Aufruf eine Fehlermeldung erscheint nochmal aktualisieren), alles kopieren und lokal speichern, z. B.:  
     `Laden-Liefern-Leisten-Geoportal-Muenchen_2025-09-27.geojson`  
   - In uMap importieren.  
   - Beschreibung und Popup-Form der vorherigen Version übernehmen.  
   - Farben und Linienart sind unter **Bedingte Stilregeln** (nach Status) hinterlegt.

### Lastenradparken
https://opendata.muenchen.de/dataset/opendata_ruhver_lastenradparken_line

http://geoportal.muenchen.de/geoserver/mor_wfs/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=mor_wfs:opendata_ruhver_lastenradparken_line&outputFormat=application/json&srsName=EPSG:4326

## **Kartenlinks**  
   - Direkt: [uMap Radlogistik](https://umap.openstreetmap.de/de/map/radlogistik-munichways-cargo_108462)  
   - Kurzlink: [munichways.de/karte-radlogistik](https://www.munichways.de/karte-radlogistik/)


