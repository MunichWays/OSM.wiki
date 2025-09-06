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


- Exportieren als Geojson, Name “Nachbarschaftstreffs-Muenchen.geojson”
- Importieren in Umap: https://www.munichways.de/karte-nachbarschaftsviertel/
- Beschreibung und Formate von vorherigem Layer kopieren:
  - Beschreibung: 
```python
<Leerzeile>
bei hoher Zoomstufe (weiter reinzoomen) 
aus OpenStreetMap geladen
Diese Daten können in OSM aktualisiert werden.
siehe auch https://nachbarschaftstreff-muenchen.de/
```
  - Formeigenschaften: Farbe: OrangeRed
  - Erweiterte Eigenschaften: Zoomstufe 13 bis 18
  - Interaktionsoptionen: 
```python
# {name}
{website} {contact:website}
{operator}
{email} {contact:email}
{phone} {contact:phone}
{opening_hours}

{description}
```
- alten Layer löschen

## Kreislaufschränke / Tauschschränke

 * Abfage starten: [Overpassturbo Kreislaufschränke München](https://overpass-turbo.eu/?q=W291dDpqc29uXVt0aW1lxIHEgzEyMF07CgovLyAtxJsgTcODwrxuY2hlbiBhbHMgU3XEomZsw4PCpMSiZQp7e2fEjmNvZGVBcmVhOsSexKDEsm59fS0-LmHElcSXxJnEmy3EqmFtxI1sYWJmcmHEtzogS8S-aXPFlXVmc8SicsSwbmtlICYgVmFyaWFudMSkCigKICDEmCAxKcWdxbPEh8WgxKIgZW1wZm9obMW2xbpud3IoxbDEv8WKKVsixZLEpGl0eSI9ImdpdmVfYm94IsSUxJbFusW8MsW_SMSwxaNpZyDEt27EgnrFtSBBbMW1cm5hxIvGoyAobcWzxKLHhmzEpsSsaCDFpWjFmcWpxbDEi8a0xrbGuHQpxbkgxo_GkcaTYcaVxpfGmW7Gm8adxp_FmGVlc2hvcMapxYzGrMSZM8W_RsSnx48vxKfGvseAx4LEpsSoIHB1YmxpY8alb29rY2FzZSzEpmJlciBOxpkvQsepxaZlaWJ1bsa0xLvEgmV0IEfGomXGpnjEpm7HmsecxpLEvsefYcaWxpjEjcejxpzGniLHv8iByIPIhciHyInIi8apxpfHgMSNIn7HmsW6ImvFn8WhYcWjfMahxqNbWzpzcGFjZTpdXSrIp8mNyKXJnHTJi8ePKMS-Z8SnfMePx5FrfMinKT98dW3Ehm5zdCjJqMWzyarJpMmmyazJrsajcsePxKRrW14sOzouyZp8x6dlyZDJksmUyZbJmMmayZzHqsWwacidIsiNacaqxo7GkMitxpTIsMehyLPHpMi2yLjIgsiExqbIvMiKZci_IsS7xaXFsXDEi8SHyYPJhSDJh8mJxaJmyZ3Jj8mRyZPJlcmXyZnJm8anyrvIpsuDyaB1yaLJumzJp8WmybjJq8anya3Jr8mxxIfJtMm2y43FqXzLisuPeMuRyb7KgMWpyoPKhcqHyonKi8qNyr7KkMuBypNoypXKl8qZxqrHmsW8NMW_TnXIkcSfyI_IkciTxI3IlciXx5DImcibyJ3GhXLFqm5uYsWwx4RmxKfHvceix6QgzIrEqMSiL2ZlxovEpGTFv8OiwoDCkyDHtGlyxbVpxozIkcmhx4_IgmXDg8KfxbbFvMebyp3HnsegyLLGmsi1IcemyIZkX8qUxbHKl8SJIsmByqvJhMysyYbJiMiZyYrJjMmOyozKvcqPy4DKksuDzYfJn8mhxKLJo2XJpcuLybfLmMm8y5LJssuVzZbJuc2TybvLkMm9yJDLn8qCyoTKhsqIKsqKxL7NiMqOyr_KkcuCeMmny6vMumfKmCDKmsSVzKzIrMyvyqDMsci0xp3MtCLGicS6zLjNssqWzbTMvMquY8qwyrJuyrTNgcq2zYPFoMq5y4TLps2Kza7JnM2Oy4bNkGjNks2Uy4zHkMuOzZjJsM2aybXNnMuZzZ7Li82Yy57FhM2ky6LNp82px6jOlc2ty6nLg8y5zobNtc23CinFjMW8xY_Gu8uIyaXIjwrEjyDGpmR5xJU-xJXPhHPFqseKcXTElQ&c=BObBZDc27L&R=)

```python
[out:json][timeout:120];

// --- München als Suchfläche
{{geocodeArea:München}}->.a;

// --- Sammelabfrage: Kreislaufschränke & Varianten
(
  // 1) Kanonisch empfohlen
  nwr(area.a)["amenity"="give_box"];

  // 2) Häufig genutzte Alternative (manchmal auch schrankartig genutzt)
  nwr(area.a)["amenity"="freeshop"];

  // 3) Falsch/alternativ als public_bookcase, aber Name/Beschreibung deutet Givebox an
  nwr(area.a)["amenity"="public_bookcase"]["name"~
    "kreislauf|give[[:space:]]*box|givebox|tausch(regal|schrank|box)?|umsonst(schrank|regal|box)?|verschenk[^,;:.]*|free[[:space:]]*box|sharing", i];
  nwr(area.a)["amenity"="public_bookcase"]["description"~
    "kreislauf|give[[:space:]]*box|givebox|tausch(regal|schrank|box)?|umsonst(schrank|regal|box)?|verschenk[^,;:.]*|free[[:space:]]*box|sharing", i];

  // 4) Nur über Name/Beschreibung erkennbar (falls amenity falsch/fehlend) – Fairteiler ausschließen
// deaktiviert liefert zu viele andere Ergebnisse wir carsharing oder shops mit "tausch" im Namen
//  nwr(area.a)["amenity"!="food_sharing"]["name"~
//    "kreislauf|give[[:space:]]*box|givebox|tausch(regal|schrank|box)?|umsonst(schrank|regal|box)?|verschenk[^,;:.]*|free[[:space:]]*box|sharing", i];
//  nwr(area.a)["amenity"!="food_sharing"]["description"~
//    "kreislauf|give[[:space:]]*box|givebox|tausch(regal|schrank|box)?|umsonst(schrank|regal|box)?|verschenk[^,;:.]*|free[[:space:]]*box|sharing", i];
);

// --- Ausgabe
out body;
>;
out skel qt;

```
