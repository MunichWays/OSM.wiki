# Kreislaufschränke
Kreislaufschränke / Giveboxen und Bücherschränke: Orte zum Tauschen und Verschenken von Kleidung, Spielen, Haushaltsgegenständen oder Büchern. Frei zugänglich, meist 24/7 nutzbar.

https://kreislaufschraenke.de/ _"Mit uns kreisen die Dinge im Viertel und nicht um die Welt."_

## Empfohlene Tags

[Openstreetmap.org Tag:amenity=give_box](https://wiki.openstreetmap.org/wiki/DE:Tag:amenity%3Dgive_box)

- `amenity=give_box`  
  *Basis-Tag für Kreislaufschränke / Giveboxen*

**Zusätzliche Attribute (optional):**
- `name=Lo Ta - Lochhauser Tauschschrank`
- `operator=Kreislaufschränke München e.V.`
- `website=https://kreislaufschraenke.de/`
- `contact:email=kontakt@kreislaufschraenke.de`
- `contact:phone=+49 89 4807040`
- `opening_hours=24/7` - syntax siehe [DE:Key:opening_hours](https://wiki.openstreetmap.org/wiki/DE:Key:opening_hours)
- `wheelchair=yes/no` - Bitte füge dieses Attribut hinzu, weil viele Einrichtungen nicht mit einem Rollstuhl erreichbar sind.
- `description=<nützliche Informationen>` - zum Beispiel im Hinterhof oder Eingang neben ...
- `image=https://kreislaufschraenke.de/wp-content/uploads/2024/06/IMG_1040-scaled.jpg`
- `check_date=2025-09-06` angeben, wenn möglich. Denn die Angaben können sich für Kreislaufschränke schneller ändern als zum Beispiel für einen Radweg.
- `lit=yes/no` beleuchtet
- `covered=yes/no`
   "no" wenn man davor im Regen stehen würde, yes bei zusätzlicher Überdachung oder wenn man reingehen kann.
- `addr:street, addr:housenumber, addr:postcode, addr:city=München` Adresse optional mit [Key: addr:*=*](https://wiki.openstreetmap.org/wiki/DE:Key:addr:*), 


falls abweichend von Standard:
- `location=indoor` oder "outdoor" wenn die Lage indoor vermuten lassen könnte, zum Beispiel auf einer frei zugänglichen Terrasse
- `access=no`
  falls nicht öffentlich zugänglich, zum Beispiel in einem verschlossenen Gebäude  
- `level=1` - 1. Stock oder -1 im Untergeschoss

Optional, wenn nur für bestimmte Arten verwendet:
- `give_box=clothes`  
  Beispiel: Kleiderschrank im Viertel  
- `give_box=household_items`  
  Beispiel: Schrank mit Geschirr, Spielen, Kleinkram  
- `give_box=toys`  
  Beispiel: Tauschschrank auf einem Spielplatz  
- `give_box=books`  
  Beispiel: Mischschrank mit Büchern und anderen Dingen  

---
✨ Empfehlung: Immer `amenity=give_box` verwenden und mit `give_box=*` den Inhalt genauer beschreiben.

## TauschGut-Kühlschränke
https://www.caritas-tauschgut.de/ - Lebensmittelrettung 
- [amenity=food_sharing](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dfood_sharing)

Optional Tags:

- [name](https://wiki.openstreetmap.org/wiki/Key:name)=* : TauschGut--Kühlschrank im Stadtteilladen Westkreuz
- [fridge](https://wiki.openstreetmap.org/wiki/Key:fridge)=* : yes/icebox/no
- [operator](https://wiki.openstreetmap.org/wiki/Key:operator)=* : Caritasverband der Erzdiözese München und Freising e.V.
- [website](https://wiki.openstreetmap.org/wiki/Key:website)=* : https://www.caritas-tauschgut.de/
- [opening_hours](https://wiki.openstreetmap.org/wiki/Key:opening_hours)=* : Tu 09:30-18:00; We 09:30-18:00; Th,Fr 09:30-14:00; PH off
- [description](https://wiki.openstreetmap.org/wiki/Key:description)=* : Lebensmittel retten, Lebensmittel teilen
- image : https://www.caritas-tauschgut.de/wp-content/uploads/2023/12/TauschGut21-scaled.jpg
- wheelchair : yes

[microwave](https://wiki.openstreetmap.org/wiki/Key:microwave)=*
[access](https://wiki.openstreetmap.org/wiki/Key:access)=*



## Overpassturbo Abfrage

 * Abfage starten: [Overpassturbo Kreislaufschränke München](https://overpass-turbo.eu/s/2buM)

```python
[out:json][timeout:120];

// --- München als Suchfläche
{{geocodeArea:München}}->.a;

// --- Sammelabfrage: Kreislaufschränke & Varianten (ohne weite Heuristik)
(
  // 1) empfohlen
  nwr(area.a)["amenity"="give_box"];
  // 2) Alternative
  nwr(area.a)["amenity"="freeshop"];
  nwr(area.a)["amenity"="food_sharing"];

  // 3) public_bookcase, aber als Tausch-/Verschenk-Schrank erkennbar
  nwr(area.a)["amenity"="public_bookcase"]["name"~
    "kreislauf(schrank|regal)?|give[[:space:]]*box|givebox|tausch(regal|schrank|box)|umsonst(schrank|regal|box)|verschenk(regal|schrank|box)|free[[:space:]]*box", i];
  nwr(area.a)["amenity"="public_bookcase"]["description"~
    "kreislauf(schrank|regal)?|give[[:space:]]*box|givebox|tausch(regal|schrank|box)|umsonst(schrank|regal|box)|verschenk(regal|schrank|box)|free[[:space:]]*box", i];
  nwr(area.a)["amenity"="public_bookcase"]["books"!="yes"];
  nwr(area.a)["amenity"="public_bookcase"]["public_bookcase"~"^(things|free_stuff)$", i];
)->.all;


// --- Aufteilen: Punkte vs. Flächen
node.all->.pts;
(.all; - .pts;)->.areas;    // = ways + relations

// --- Ausgabe: Nodes als Punkte, Ways/Relations als Zentroid
.pts out body;
.areas out center;
>;
out skel qt;
```

## uMap Karte
- Exportieren als Geojson, Name “Kreislaufschränke-Bücherboxen-München.geojson”
- Importieren in Umap: https://www.munichways.de/karte-nachbarschaftsviertel/
- Beschreibung und Formate von vorherigem Layer kopieren:
- Beschreibung:
```
{{https://www.munichways.de/img/kreislaufschrank/umap-legende-Kreislaufschränke.svg}}
Orte zum Tauschen und Verschenken von Kleidung, Spielen, Haushaltsgegenständen oder Büchern. Frei zugänglich, meist 24/7 nutzbar.
- sichtbar bei hoher Zoomstufe (weiter reinzoomen) 
- aus OpenStreetMap geladen. Diese Daten können in OSM aktualisiert werden.
siehe auch:
- [[https://kreislaufschraenke.de/|kreislaufschraenke.de]] 
- [[https://www.caritas-tauschgut.de/|caritas-tauschgut.de - TauschGut-Kühlschränke]]
```
- Interaktionsoptionen > Popup Vorlage: 
```
# {name}
Typ: {amenity} {public_bookcase:type} {give_box}
{operator}
{website} {contact:website} {email}{contact:email}  {contact:phone}
Öffnungszeiten: {opening_hours} 
Rollstuhl: {wheelchair}
Überprüfungsdatum: {check_date}
Beschreibung: {description} {note} {fixme}
{addr:street} {addr:housenumber} {addr:postcode} { addr:city}
{{{image}}}
```
- Erweiterte Eigenschaften > Zoomstufe 13 bis 25