# Nachbarschaftstreffs
[Die Münchner Nachbarschaftstreffs](https://nachbarschaftstreff-muenchen.de/die-treffs)
## OSM Nachbarschaftstreffs einpflegen
- Punkt zeichen
- [Key: amenity](https://wiki.openstreetmap.org/wiki/DE:Tag:amenity%3Dcommunity_centre), Wert: community_centre, Beispiel: amenity=community_centre		
- Key: name
- [Key: addr:*=*](https://wiki.openstreetmap.org/wiki/DE:Key:addr:*), Ausprägungen: addr:country=DE, addr:city=München, postcode, Street, housenumber
- [Key: contact:*=*](https://wiki.openstreetmap.org/wiki/DE:Key:contact:*), Kontaktinformationen, wird seltener benutzt macht hier Sinn, um alle contact Keys zusammen zu organisieren, wie bei addr	
- [Key: website](https://wiki.openstreetmap.org/wiki/DE:Key:website) Webseite ist mehr als nur Kontaktinfo	
- [Key: contact:email oder email](https://wiki.openstreetmap.org/wiki/Key:email), Datenschutz: nur wenn offiziell in Klarschrift ohne Captcha auf einer Webseite 	
- [Key: contact:phone oder phone](https://wiki.openstreetmap.org/wiki/DE:Key:phone), Wert:	+49 89 74038472, Datenschutz: nur wenn offiziell in Klarschrift ohne Captcha auf einer Webseite
- [Key: operator](https://wiki.openstreetmap.org/wiki/DE:Key:operator), Betreiber, Träger der Einrichtung	
- [Key: opening_hours](https://wiki.openstreetmap.org/wiki/DE:Key:opening_hours), Beispiel: Mo-Fr 06:30-12:30,15:30-20:00; Sa 08:00-12:00; PH off	

## Overpass Abfrage Nachbarschaftstreffs 
  * Nachbarschaftstreffs / Gemeindezentren: https://overpass-turbo.eu/s/2aQ4

```python
[out:json][timeout:90];

// München als Suchfläche
{{geocodeArea:München}}->.a;

// Community-Centre in allen Geometrieformen
(
  node(area.a)["amenity"="community_centre"];
  way(area.a)["amenity"="community_centre"];
  relation(area.a)["amenity"="community_centre"];

  // optional: falls irgendwo noch (veraltetes) social_centre verwendet wurde
  node(area.a)["amenity"="social_centre"];
  way(area.a)["amenity"="social_centre"];
  relation(area.a)["amenity"="social_centre"];
);

// Tags + Geometrie: Punkte direkt, Flächen mit center
out tags center;
```

## uMap Karte

- Exportieren als Geojson, Name “Nachbarschaftstreffs-Muenchen.geojson”
- Importieren in Umap: https://www.munichways.de/karte-nachbarschaftsviertel/
- Beschreibung und Formate von vorherigem Layer kopieren:
- Beschreibung: 
```
Aus OpenStreetMap geladen. Diese Daten können in OSM aktualisiert werden.
Ort für soziale oder politische Initiativen
- sichtbar bei hoher Zoomstufe (weiter reinzoomen) 
- siehe auch https://nachbarschaftstreff-muenchen.de/
```
  - Interaktionsoptionen > Popup Vorlage: 
```python
# {name}
{{{image}}}
Typ: {amenity}
{website} {contact:website}
{operator}
{contact:email} {contact:phone}
{opening_hours}

{description}
```
- Erweiterte Eigenschaften: Zoomstufe 13 bis 99 (erst bei näherem ranzoomen)
- Bedingte Stilregeln: 
  - darkblue: amenity=community_centre: **Gemeinschaftszentrum**  (Treffpunkt mit Freizeit- und Kulturangeboten)
  - blue: amenity=social_centre: **Soziales Zentrum** (Ort für soziale oder politische Initiativen)

- alten Layer löschen

## Nachbarschaftsviertel / OSM Grenzen
siehe https://github.com/MunichWays/OSM/wiki/HowTo_OSM_Nachbarschaftsviertel

## Kreislaufschränke / Tauschschränke
siehe https://github.com/MunichWays/OSM/wiki/HowTo_OSM_Kreislaufschraenke