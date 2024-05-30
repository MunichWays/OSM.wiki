## OSM Grenzen einpflegen
- JSOM installieren (empfohlen), siehe https://github.com/MunichWays/OSM/wiki/JOSM
- Geoportal als Vorlage der Grenze nehmen und soweit es sinnvoll ist beibehalten
- Relation anlegen, Beispiel Grenze 11 Am Hirschgarten
- bestehende Grenzen aus admin_level 9 und 10 verwenden. ggf. die Linienen passen teilen.
  - die neue Relation dieser bestehen Linie zuweisen
- fehlende Linien ergänzen, siehe Beispiel Grenze 11 Am Hirschgarten
  - Tags: ohne Name weil eine Grenze später ja immer mindestens 2 Nachbarschaftsvierel abgrenzt.
  - boundary=adminitrative
  - admin_level=11
  - ...
  - die neue Relation dieser neuen Linie zuweisen

## Overpass turbo abragen

Alle Grenzen zu München: https://overpass-turbo.eu/s/1J8K

```python
[out:json][timeout:25];
(
  area["admin_level"="6"]["name"="München"]->.boundaryarea;
  // 9=Bezirk, 10=Quartier, 11= Nachbarschaft
    way(area.boundaryarea)["boundary"]["admin_level" = "11"];
    way(area.boundaryarea)["boundary"]["admin_level" = "10"];
    way(area.boundaryarea)["boundary"]["admin_level" = "9"];
    relation(area.boundaryarea)["boundary"]["admin_level" = "11"];
    relation(area.boundaryarea)["boundary"]["admin_level" = "10"];
    relation(area.boundaryarea)["boundary"]["admin_level" = "9"];
);    
// print results
out body;
>;
out skel qt;
```

[Doku und Links zu Verwaltungsgrenzen in München](https://docs.google.com/document/d/1oli7etltZpbFVV1QjseTjUqop5X140ibraJs9E1ON6w/edit?usp=sharing)

## Nachbarschaftstreffs 
  * Nachbarschaftstreffs / Gemeindezentren: https://overpass-turbo.eu/s/1J9Z

```python
[out:json][timeout:25];
(
  area["admin_level"="6"]["name"="München"]->.boundaryarea;
  // Alle Nachbarschaftstreffs als Nodes
  node(area.boundaryarea)["amenity" = "community_centre"];
  // Extrahiere die Eckpunkte der Ways als Punkte
  foreach(
    way._(area.boundaryarea)["amenity" = "community_centre"]->.way;
    (
      node(w.way);
    );
  );
);
// Print results
out body;
>;
out skel qt;
```