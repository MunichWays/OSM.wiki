# Schulstraßen

Schulstraßen sind Straßenabschnitte im Umfeld von Schulen, die dauerhaft oder zeitweise für den motorisierten Verkehr gesperrt werden, um sichere Schulwege zu schaffen.

Diese Seite beschreibt, wie Schulstraßen in OpenStreetMap erfasst werden können.
<p align="center">
  <img src="https://www.munichways.de/img/infra/Schulstrasse_Am-Hollerbusch.png" height="300"> <br>Schulstraße Am Hollerbusch, München
</p>

## Grundsatz

OSM-Key: **traffic_intervention=school_street**  
https://wiki.openstreetmap.org/wiki/Key:traffic_intervention

Schulstraßen sind kein eigener Straßentyp. In OpenStreetMap wird daher meist die bestehende Straße (z. B. `highway=residential`) beibehalten und um `traffic_intervention=school_street` sowie die jeweiligen Verkehrsregelungen ergänzt.

## Empfohlenes Tagging

### Temporäre Schulstraße

Zeitweise Sperrung während der Bring- und Holzeiten:

```text
highway=residential
traffic_intervention=school_street
motor_vehicle:conditional=no @ (Mo-Fr 07:30-08:15)
```

### Dauerhafte Schulstraße

Falls die Straße dauerhaft für den Kfz-Verkehr gesperrt wurde:

```text
highway=residential
motor_vehicle=no
traffic_intervention=school_street
```
oder
```text
highway=pedestrian
bicycle=yes
traffic_intervention=school_street
```
Optional:

```text
bus=yes
PSV=yes (public service vehicles)
```

Je nach tatsächlicher Situation vor Ort.

## Schulstraßen in Deutschland

Schulstraßen werden unterschiedlich umgesetzt, beispielsweise als:

* zeitweise Durchfahrtverbote
* Anlieger frei
* Poller oder Schranken
* Verkehrsberuhigte Bereiche
* Fußgängerzonen
* Modalfilter

Das Tagging sollte stets die örtliche Beschilderung und Verkehrsregelung abbilden.

## Anlieger frei

Falls Anwohnende weiterhin einfahren dürfen:

```text
highway=residential
traffic_intervention=school_street
motor_vehicle=destination
```

oder bei zeitlicher Einschränkung:

```text
highway=residential
traffic_intervention=school_street
motor_vehicle:conditional=destination @ (Mo-Fr 07:30-08:15)
```

## Temporäre Sperrung mit Absperrungen

Falls die Straße während bestimmter Zeiten physisch gesperrt wird:

```text
barrier=gate
access:conditional=no @ (Mo-Fr 07:30-08:15)
```

oder entsprechend der örtlichen Situation.

## Kartierung der Schule

Zusätzlich sollte das Schulgelände erfasst sein:

```text
amenity=school
```

Optional:

```text
name=...
operator=...
```

## Overpass-Abfrage

Alle erfassten Schulstraßen:

```overpass
[out:json][timeout:25];
nwr["traffic_intervention"="school_street"];
out geom;
```

## uMap-Layer

Für einen dynamischen uMap-Layer:
- url:
```url
https://overpass-api.de/api/interpreter?data=[out:json][timeout:25];nwr["traffic_intervention"="school_street"]({south},{west},{north},{east});out geom;
```
- Format: osm
- Link zur Ebene als Remote-Data auswählen
- Button: Daten importieren: Fehler ignorieren (`Laden der externen Daten fehlgeschlagen für Ebene "Ebene 1" mit der URL "https://overpass-api.de/api...`
- Neue Ebene editieren: Ausgelagerte Daten:
- **Proxy: OFF**
- **Dynamisch: ON**
- ULR überprüfen

[Beispielkarte Schulstrassen](https://umap.openstreetmap.de/de/map/schulstrassen_141370)

## Verwandte Maßnahmen

* [HowTo_OSM_Fussverkehr: Schulstraßen-und Schulzonen](https://github.com/MunichWays/OSM/wiki/HowTo_OSM_Fussverkehr#schulstra%C3%9Fen-und-schulzonen)
* [Hoehengleiche-Querungen](https://github.com/MunichWays/bike-infrastructure/wiki/Hoehengleiche-Querungen)
* [Fahrradstraße](https://github.com/MunichWays/bike-infrastructure/wiki/Fahrradstra%C3%9Fe)
* [verkehrsberuhigte Strasse](https://github.com/MunichWays/bike-infrastructure/wiki/verkehrsberuhigte-Strasse)
* [Karte Platzgestaltung - Ebene Schulstrassen OpenStreetMap](https://www.munichways.de/karte-platzgestaltung)