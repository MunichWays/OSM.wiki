Für interaktive Karten mit uMaps.

# Für Benutzer*innen
Hier finden sich Anleitungen für alle, die uMap-Karten selbst ergänzen und Inhalte beitragen möchten:
- [Anleitung: uMap-Karten selbst ergänzen](https://docs.google.com/document/d/1WKPXFyhCzGnsY8cPbW0cJBXqDbZWN8ijIQ4XnLZNHUM/edit?usp=sharing)


# Für Kartenersteller*innen
Dieser Bereich richtet sich an Personen, die uMap-Karten selbst anlegen, pflegen oder technisch weiterentwickeln.

## Wichtige Links
* Alle uMaps Karten: https://umap.openstreetmap.de/de/user/Munichways/
* Kurzlinks alle Karten: https://t1p.de/kurzlinks-MunichWays
* Weitere Daten aus OSM per overpassturbo: [MunichWays OSM Wiki](https://github.com/MunichWays/OSM/wiki/OSM-RadlVorrang-Netz-f%C3%BCr-M%C3%BCnchen)  

## Allgemeine Standards unserer uMaps Karten
- Einstellungen Benutzeroberfläche > Möchtest du beim Seitenaufruf eine Seitenleiste anzeigen? =Überschrift, so wird der Infotext beim Start angezeigt 
- Standard-Interaktionsoptionen: Popupform=Seitenleiste
- Farben für interaktive erste Ebene: 
```
- rot: Vorschlag
- gelb: beantragt (per Mail oder Meldeplattform)
- grün: umgesetzt
- grau: abgelehnt
```
- Bildzeichenform für interaktive erste Ebene: 
```
- Stecknadel: Idee / Hinweis – noch zu prüfen
- großer Kreis: Bedarf / konkrete Forderung
- Tropfen: besonders wichtiges Beispiel
```
## Tipps
- **Bilder oder Bildzeichensymbol per url von Wikimedia**: 
  - suche im Web nach "**Wikimedia** <Theme>" (z.B. Tempo 30 Schild) und finde die Wikimediaseite mit dem gesuchten Bild [Beispiel T30 Seite commons...](https://commons.wikimedia.org/wiki/File:Zeichen_274.1_-_Beginn_einer_Tempo_30-Zone,_StVO_2013.svg) 
  - wichtig: klicke auf das Bild! die url ändert sich von commons.wikimedia.org... auf upload.wikimedia.org..., nur diese url funktioniert in uMaps, [Beispiel T30 Seite upload...](https://upload.wikimedia.org/wikipedia/commons/e/eb/Zeichen_274.1_-_Beginn_einer_Tempo_30-Zone%2C_StVO_2013.svg) 
- **Hintergrundkarte** mit wenigen Details
  - Einstellungen (Zahnrad-Symbol unten rechts im Menü) > "Benutzerdefinierter Hintergrund"
  - Name: Positron
  - url: https://cartodb-basemaps-{s}.global.ssl.fastly.net/light_all/{z}/{x}/{y}.png


# Karte RadlVorrang-Netz (IST)
Umap Karte aus MunichWays Masterliste Geojson Dateien

- Link zur uMap Karte: https://www.munichways.de/umap-radlvorrangnetz

**Infotext**
Stand 20.04.2026
```
# Wie radfreundlich sind Münchens Straßen?
{{https://www.munichways.de/wp-content/uploads/2018/09/RadlVorrang-Netz-Logo_MunichWays_web.png|150}}
**Wo die Münchner Radler*innen gerne fahren.**

München hat bereits RadlVorrang-Strecken mit bekannten Namen, wie zum Beispiel den Isarradweg oder die Radl-Stammstrecke, sie sind nur schwer zu finden. Unsere Karte zeigt Euch den aktuellen Stand heute. Das „Ist RadlVorrang-Netz“ für den Alltagsradverkehr: weitestgehend akzeptabel aber mit Lücken.

[[https://www.munichways.de|munichways.de]]
👉 [[https://www.munichways.de/app/|Hol Dir die App]]

**Happy-Bike-Level:**
- [[https://www.munichways.de/berwertungskriterien-radwege/|Ausführliche Bewertungskriterien]]
{{https://www.munichways.de/img/legende/Legende_RadlVorrang-Netz.png|350}}
Links:
- [[https://github.com/MunichWays/OSM/wiki/uMap-Karten#radlvorrang-netz-ist|uMap Wiki RadlVorrang-Netz]]
- [[https://t1p.de/Anleitung-uMap-Karten|Anleitung: uMap-Karten selbst ergänzen]]
- Karte: https://www.munichways.de/karte-radlvorrangnetz/
- [[https://docs.google.com/document/d/1qp7hu_GjmsNlzEa-FbmM8N1cUy9PFemExsIySHt3-zg/edit?usp=sharing|Änderungsprotokoll der Daten]]

👉 klicke auf einen Straßenabschnitt für mehr Informationen 

```

**Bedingte Stilregeln**
- Farben grün/gelb/rot/schwarz

**Popup-Form**
```
# {osm_name} 
{munichways_name}
<iframe width="400"  height="300" src="https://www.mapillary.com/embed?map_style=Mapillary%20light&image_key={mapillary_img_id}&x=0.5&y=0.5&style=photo" frameborder="0"></iframe>
[[{munichways_mapillary_link}|Zur Mapillary Straßenansicht]]
**Happy Bike Level**: {munichways_happy_bike_level} = {munichways_color} = OSM class:bicycle: {osm_class_bicycle} 

**OpenStreetMap Daten:**
Oberfläche: {osm_surface} / Ebenheit: {osm_smoothness} /  Straßentyp: {osm_highway}
Fahrrad: {osm_bicycle} / Beleuchtet: {osm_lit} / Breite: {osm_width}
[[https://www.openstreetmap.org/way/{osm_id}|Auf OpenStreetMap ansehen]]

**MunichWays Daten:**
**MunichWays ID**: {munichways_id}
**Strecke**: {munichways_route_link}
**Ist_Radlvorrang_Netz**: {munichways_mw_rv_route}
**Ist Situation**: {munichways_current}
**Beschreibung**: {munichways_description}

**Soll Massnahmen**: {munichways_target}
**Massnahmen Kategorie**: {munichways_measure_category_link}
{munichways_district_link}
**Status Umsetzung**: {munichways_status_implementation}
**Zielnetz**: {munichways_net_type_target}
**Besondere Merkmale:**: {munichways_neuralgic_point}
**Links**:
{munichways_links}
```

**Layer Deine Ergänzungen**
interaktive Ebene für Verbesserungsvorschläge. Dieser Layer muss ganz oben als erstes stehen.

Infotext Layer Deine Ergänzungen
```
**Änderungen und Ergänzungen hier eintragen**

Wir übernehmen Deine Hinweise regelmäßig in OpenStreetMap und unsere Masterliste.
[[https://docs.google.com/document/d/1qp7hu_GjmsNlzEa-FbmM8N1cUy9PFemExsIySHt3-zg/edit?usp=sharing|Änderungsprotokoll OSM class:bicycle]]
```

**Layer Alle Strecken**
Komplette geojson Datei ALL_RadlVorrangNetz_Ist.geojson importieren

- sichern: uMaps Karte komplettes Backup lokal speichern (Menü links Teilen Symbol)
- in der uMap Karte neue Ebene importieren
- gehe zu Download: [MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing): **ALL_RadlVorrangNetz_Ist.geojson**
- Datei ALL_RadlVorrangNetz_Ist.geojson hochladen
- Layer Alle Strecken umbenennen in "Alle Strecken (alt)" und beim Seitenaufruf NICHT aufrufen
- Neuen Layer umbenennen in "Alle Strecken", Text "Stand 20.04.2026"
- Speichern (kann länger dauern)
- Bisherigen 2. Layer "Alle Strecken (alt)" löschen (kann dauern)
- sichern per komplettes Backup lokal speichern


**Layer NUR RadlVorrangNetz**
wird realtime vom Webserver gelesen.
How to Layer erstellen mit realtime / dynamischen laden 
- uMaps Karte komplettes Backup lokal speichern (Menü links Teilen Symbol)
- in der uMap Karte neue Ebene importieren
- url: https://www.munichways.de/App/<geojson> Beispiel https://www.munichways.de/App/NUR_RadlVorrangNetz_Ist.geojson
-  Format geojson
- "Link zur Ebene als Remote-Data" aktivieren (wichtig sonst wird nur einmalig geladen)
-  Neue Ebene nach Wunsch bearbeiten
- Speichern
- sichern per komplettes Backup lokal speichern

# Karte gleichberechtigte Ampelschaltung
Link: https://www.munichways.de/karte-gleichberechtigte-ampelschaltung

**Infotext**
Stand 22.01.2026
```
**Ampelschaltungen für Fuß- und Radverkehr**
{{https://user-images.githubusercontent.com/50057640/75051584-71f37c00-54ce-11ea-92d0-43b517e8d94f.jpeg|200}}

Ampeln müssen sich am **Fuß- und Radverkehr** orientieren.  
Unnötige Stopps sind hier besonders belastend, da Anfahren Muskelkraft erfordert und lange Wartezeiten zu Unsicherheit und Regelverstößen führen.

**Grundforderung**
- **50 / 50** gleichberechtigte Schaltung für Fuß-, Rad- und Kfz-Verkehr
- Abweichungen nur in **begründeten Ausnahmefällen**
- maximal **30 / 70**, zeitlich begrenzt (z. B. Kfz-Hauptverkehrszeiten)
- **transparent begründet und überprüfbar**

**Problematisch**
- sogenannte **Bettelampeln**
- lange Wartezeiten
- Grün nur auf Anforderung
→ faktische Benachteiligung von Fuß- und Radverkehr

**Ziel**
Sichere, faire und verständliche Ampelschaltungen.  
Nicht der Kfz-Verkehrsfluss, sondern **Sicherheit, Komfort und Zugänglichkeit** sind der Maßstab.

**Links**:
- [[https://github.com/MunichWays/bike-infrastructure/wiki/Ampeln-Fuss%E2%80%90-Radverkehr|Infrastruktur Wiki: Ampeln für Fuß- und Radverkehr]]
- [[https://github.com/MunichWays/OSM/wiki/uMap-Karten#gleichberechtigte-ampelschaltung|uMap Wiki gleichberechtigte Ampelschaltung]]
- diese Karte: https://www.munichways.de/karte-gleichberechtigte-ampelschaltung
```

**Layer benachteiligende Ampelschaltung**
interaktive Ebene für verbesserungswürdige Ampeln.
 
Interaktionsoptionen > Popupform=
```
# {name}
{description}
{mapillary_vorschau}
```
**Layer Ampeln aktueller Kartenausschnitt:** 
Realtime Ebene alle Ampeln aus OSM. 
Ausgelagerte Daten: `https://overpass-api.de/api/interpreter?data=[out:json];(nwr[crossing=traffic_signals]({south},{west},{north},{east}););out center;`

Formeigenschaften: Farbe: DeepSkyBlue, Bildzeichenform: Kreis
Erweiterte Eigenschaften: Zoomstufe 13 bis 99 - wegen Performance und Optik, ausblenden bei niedriger Zoomstufe (großer Kartenausschnitt

**Layer Ampeln München**
Exportiert aus OpenStreetMap. Zeigt zu viele einzelne Ampeln
- Ebenentyp=Gruppiert, verbessert die Ansicht ein wenig
- Formeigenschaften > Farbe=Orange, Bildzeichenform=Kreis

Overpassturbo Abfrage siehe: https://github.com/MunichWays/OSM/wiki/Overpass-turbo#gleichberechtigte-ampelschaltung

# Karte Tempo 10, Tempo 20
- Karte: https://www.munichways.de/karte-tempo20/
- Infra Wiki: https://github.com/MunichWays/bike-infrastructure/wiki/Tempo-20

**Bedingte Stilregeln**
- maxspeed=10, etc

**Layer aus aktuellem Kartenausschnitt**
- Ausgelagerte Daten: Format osm, url (Beispiel Tempo 10: 
```
https://overpass-api.de/api/interpreter?data=[out:json];nwr[maxspeed=10][access!=private]({south},{west},{north},{east});out geom; 
```
- Format: osm
- Dynamisch: off
- Proxy: off

**Erweiterte Eigenschaften**
- Tempo 30 und 50 sind viele Daten, deshalb Zoomstufe begrenzen auf **13** bis 99
- Layer Tempo 30 und 50 "beim Seitenaufruf anzeigen" = Off (kann im Layer/Ebenensymbol bei Bedarf sichtbar gemacht werden) 

# Karte Fahrradabstellanlagen

Link zur Karte: https://www.munichways.de/karte-fahrradparken

**Layer OSM Abstellplätze aktuell**
- Ausgelagerte Daten: url:
```
https://overpass-api.de/api/interpreter?data=[out:json];nwr[maxspeed=10][access!=private]({south},{west},{north},{east});out geom; 
```
- Format: osm
- Dynamisch: off
- Proxy: off

**Formate**
* großer Kreis Parksymbol
* Symbol-Deckkraft = 0.3
* sichtbar ab Zoomstufe 16 (näher rangehen)

**Popup-Vorlage:**
```
# Einrichtung : {amenity}
Typ: {bicycle_parking}
Überdacht - {covered}
Anzahl Fahrräder: {capacity}
Anzahl Lastenräder: {capacity:cargo_bike}
[[https://wiki.openstreetmap.org/wiki/DE:Key:cargo_bike|cargo_bike]] - {cargo_bike}
[[https://wiki.openstreetmap.org/wiki/DE:Tag:amenity%3Dbicycle_parking|OSM Fahrradabstellanlage]]  
{description}
[[https://github.com/MunichWays/OSM/wiki/How-To-OSM-Radverkehr|➡️ OSM Anleitung im Wiki]]
```

**Layer OSM Abstellplätze 14.03.2026**
```
[out:json][timeout:25];
(
  area["admin_level"="6"]["name"="München"]->.boundaryarea;
  	node(area.boundaryarea)["amenity" = "bicycle_parking"];
    way(area.boundaryarea)["amenity" = "bicycle_parking"];
    relation(area.boundaryarea)["amenity" = "bicycle_parking"];
);    
// print results
out body;
>;
out skel qt;
```


siehe https://github.com/MunichWays/OSM/wiki/Overpass-turbo#bicycle_parking

## Nachbarschaftsviertel
### Ebene Trinkwasserbrunnen
pop-up:
```
# OpenStreetMap:
{amenity} {fountain} {man_made} Innen: {indoor}
{seasonal} {opening_hours} - {description}
[[https://www.openstreetmap.org/{@id}|Auf OpenStreetMap ansehen]]
# Geoportal
{objekt}
{bezeichnung}
{bemerkung}
```
https://www.munichways.de/karte-nachbarschaftsviertel/



