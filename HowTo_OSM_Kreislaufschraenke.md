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

 * Abfage starten: [Overpassturbo Kreislaufschränke München](https://overpass-turbo.eu/?q=W291dDpqc29uXVt0aW1lxIHEgzEyMF07CgovLyAtxJsgTcODwrxuY2hlbiBhbHMgU3XEomZsw4PCpMSiZQp7e2fEjmNvZGVBcmVhOsSexKDEsm59fS0-LmHElcSXxJnEmy3EqmFtxI1sYWJmcmHEtzogS8S-aXPFlXVmc8SicsSwbmtlICYgVmFyaWFudMSkIChvaG7Fq3dlacW1IEhldcWxc8SLaykKKAogIG53cijFsMS_xYopWyLFksSkxb95Ij0iZ2l2ZV9ib3gixJTGjcaqxqvGrMatxq4gxJggMSkgZW1wZsW5bMSkxozGjsaQxpLEvmHGlcaXxpluxpvGnSLFmGVlc2hvcMaoO8avx5PHlMawxJkyxrRBbMW1cm5hxIvGosSWxo3GsTPGtHB1YmxpY8akb29rY2FzZSzEpmJlcsSmxKggVGF1xaVoLS9Wx7jIgMSkay1TxabFs2vGtXLFqm5uYsWwxr3Gj8aRxpPHgmHGlsaYxI3HhnTGnMaex6fHqcerx63Hr8exx7PGqMaXx57EjSJ-xr3GjSJrxZ_Foce-ZijIgMWZxal8xL5nxKcpP3zGoMaiW1s6c3BhY2U6XV0qxqV4yYHGoWXJkHx0x77IgCjIvMSnfMi4yIx8yZApfHVtxIZuxobIt8iLyLrJm2zJoMamyaLGonLIhsWpyZplyL3JrcmeyLrJoXzHimXJhMmGyYjJismMyY7JkCLHtWnElMiVxr_ImMeDyJzGmsifx4jIoseqx6zGpcimx7JlyKkixLvFpcWxcMSLxIfIrcivIMixyLPFosi2yblryLvJtsi-yYDJgsm-yYXJh8mJyYvJjcmPxqbJksaiyZXJl8e_xKLJtcm3yZ3JqsqpybvJpMmmyajKqMqqyr7Ju8mxybNryr3JnMuGybvJvcm_yrHKgsq0yoXKh8qJxo3IlseAxpTImseEyJ3Hh8ihx6jKk8ilx7DKl8qZypVrcyIhxp55x4zHkcqKyJfHgcqNx4XLoCLKksiky6jIp8qYxInLt8uiy7nHrsulyKh-Il4odGhpbmdzybzEvsajxobFo2YpJMqGIMqIxJUpxYjFimxsxYzGscWPIEHFo8W1aca7bsWcUHXFqcaAdnMuIEbEr8SxxKNuCm7EumXMnGzMm8qec8SVKMy7x5LFkC7MvjvMmsWJyJjMv8arxrE9IHdhecSpKyDEvsWVyp_Jp8SWzKDEnMyjc8i9x7fFnE7MucSpxKfEqcyqzKzHtCBXzZFzL1JlzZdpxIfNpMe7WsSkdHJvaWQKzYV0xKnEjyDGpWR5xJXFiseBzoDEgiDJisW0x7jElT7Elc6Bc8WqbCBxdMSV&c=BOabjjjsjM&R=)

```python
[out:json][timeout:120];

// --- München als Suchfläche
{{geocodeArea:München}}->.a;

// --- Sammelabfrage: Kreislaufschränke & Varianten (ohne weite Heuristik)
(
  nwr(area.a)["amenity"="give_box"];                            // 1) empfohlen
  nwr(area.a)["amenity"="freeshop"];                            // 2) Alternative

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
<Leerzeile>
- dunkelblau: **Kreislaufschränke**
- hellblau: **Bücherschränke** 
Orte zum Tauschen und Verschenken von Kleidung, Spielen, Haushaltsgegenständen oder Büchern. Frei zugänglich, meist 24/7 nutzbar.
- sichtbar bei hoher Zoomstufe (weiter reinzoomen) 
- aus OpenStreetMap geladen. Diese Daten können in OSM aktualisiert werden.
- siehe auch https://kreislaufschraenke.de/ *"Mit uns kreisen die Dinge im Viertel und nicht um die Welt."*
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