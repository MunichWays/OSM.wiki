## OSM Grenzen einpflegen
- JSOM installieren (empfohlen), siehe https://github.com/MunichWays/OSM/wiki/JOSM
- Geoportal als Vorlage der Grenze nehmen und soweit es sinnvoll ist beibehalten: Geoportal München: Themen > Fachdaten > Verwaltungsgrenzen
Viertel und Nachbarschaftsviertel nur mit Nummern ohne Namen. [Link zur Karte](https://geoportal.muenchen.de/portal/opendata/?Map/layerIds=gsm:g_stadtkarte_gesamt,gsm_wfs:vablock_bezirksteil_opendata,gsm_wfs:vablock_viertel_opendata,gsm_wfs:vablock_stadtbezirke_opendata&visibility=true,true,true,true&transparency=0,0,0,0&Map/center=[689482.3203529125,5335625.935087798]&Map/zoomLevel=5&uiStyle=simple)
- Relation anlegen, Beispiel Grenze 11 Am Hirschgarten
  - Type=boundary
  - boundary=administrative
  - admin_level=11
  - name=Am Hirscharten
  - source=Open Data LH München 2017 oder Geoportal München
  - optional:
  - wikipedia=de:Am Hirschgarten
  - website=https://www.nt-hirschgarten.de/
  - image=https://de.wikipedia.org/wiki/Datei:2024-05-13_Am_Hirschgarten.jpg
  - wikimedia_commons=Category:Am Hirschgarten
- bestehende Grenzen aus admin_level 9 und 10 verwenden. ggf. die Linien passend teilen.
  - die neue Relation dieser bestehen Linie zuweisen
  - Rolle=outer (nicht vergessen, sonst wird ein Fehler angezeigt)
- fehlende Linien ergänzen, siehe Beispiel Grenze 11 Am Hirschgarten
  - Tags: ohne Name weil eine Grenze später ja immer mindestens 2 Nachbarschaftsvierel abgrenzt.
  - boundary=administrative
  - admin_level=11
  - source=Open Data LH München 2017 oder Geoportal München
  - die neue Relation dieser neuen Linie zuweisen: Linien markieren, unten Relation auswählen und auf Relation bearbeiten klicken, die Linie sollte rechts auftauchen > nach links übernehmen, Rolle=outer nicht vergessen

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
[Die Münchner Nachbarschaftstreffs](https://nachbarschaftstreff-muenchen.de/die-treffs)
### OSM Nachbarschaftstreffs einpflegen
- Punkt zeichen
- [Key: amenity](https://wiki.openstreetmap.org/wiki/DE:Tag:amenity%3Dcommunity_centre), Wert: community_centre, Beispiel: amenity=community_centre		
- Key: name
- [Key: addr:*=*](https://wiki.openstreetmap.org/wiki/DE:Key:addr:*), Ausprägungen: addr:country=DE, addr:city=München, postcode, Street, housenumber
- [Key: contact:*=*](https://wiki.openstreetmap.org/wiki/DE:Key:contact:*), Kontaktinformationen, wird seltener benutzt macht hier Sinn, um alle contact Keys zusammen zu organisieren, wie bei addr	
- [Key: contact:website oder website](https://wiki.openstreetmap.org/wiki/DE:Key:website)	
- [Key: contact:email oder email](https://wiki.openstreetmap.org/wiki/Key:email), Datenschutz: nur wenn offiziell in Klarschrift ohne Captcha auf einer Webseite 	
- [Key: contact:phone oder phone](https://wiki.openstreetmap.org/wiki/DE:Key:phone), Wert:	+49 89 74038472, Datenschutz: nur wenn offiziell in Klarschrift ohne Captcha auf einer Webseite
- [Key: operator](https://wiki.openstreetmap.org/wiki/DE:Key:operator), Betreiber, Träger der Einrichtung	
- [Key: opening_hours](https://wiki.openstreetmap.org/wiki/DE:Key:opening_hours), Beispiel: Mo-Fr 06:30-12:30,15:30-20:00; Sa 08:00-12:00; PH off	

### Overpass Abfrage Nachbarschaftstreffs 
  * Nachbarschaftstreffs / Gemeindezentren: https://overpass-turbo.eu/s/1Oy7

```python
[out:json][timeout:25];
(
  area["admin_level"="6"]["name"="München"]->.boundaryarea;
  // Alle Nachbarschaftstreffs als Nodes
  // 1. community_centre
  node(area.boundaryarea)["amenity" = "community_centre"];
  // Extrahiere die Eckpunkte der Ways als Punkte
  foreach(
    way._(area.boundaryarea)["amenity" = "community_centre"]->.way;
    (
      node(w.way);
    );
  );
  // 2. social_centre
  node(area.boundaryarea)["amenity" = "social_centre"];
  // Extrahiere die Eckpunkte der Ways als Punkte
  foreach(
    way._(area.boundaryarea)["amenity" = "social_centre"]->.way;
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


- Exportieren als Geojson, Name “Nachbarschaftstreffs-Muenchen.geojson”
- Importieren in [Carto](https://github.com/MunichWays/Carto/wiki/Datasets-Update-Anleitung)
- Ergebnis: https://www.munichways.de/karte-nachbarschaftsviertel/