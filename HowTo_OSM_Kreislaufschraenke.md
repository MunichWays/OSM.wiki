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
- `note=<nützliche Informationen>` - zum Beispiel im Hinterhof oder Eingang neben ...
- `check_date=2025-09-06` angeben, wenn möglich. Denn die Angaben können sich für Kreislaufschränke schneller ändern als zum Beispiel für einen Radweg.
- `lit=yes/no` beleuchtet
- `addr:city=München, addr:postcode, addr:street, addr:housenumber` Adresse optional mit [Key: addr:*=*](https://wiki.openstreetmap.org/wiki/DE:Key:addr:*), 


falls abweichend von Standard:
- `covered=yes/no`
   "no" oder yes bei zusätzlicher Überdachung. Grundsätzlich kann angenommen werden, dass sie immer irgendwie regengeschützt sind.
- `location=indoor` oder "outdoor" wenn die Lage indoor vermuten lassen könnte, zum Beispiel auf einer frei zugänglichen Terrasse
- `access=no`
  falls nicht öffentlich zugänglich, zum Beispiel in einem verschlossenen Gebäude  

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

## Overpassturbo Abfrage

 * Abfage starten: [Overpassturbo Kreislaufschränke München](https://overpass-turbo.eu/?q=W291dDpqc29uXVt0aW1lxIHEgzEyMF07CgovLyAtxJsgTcODwrxuY2hlbiBhbHMgU3XEomZsw4PCpMSiZQp7e2fEjmNvZGVBcmVhOsSexKDEsm59fS0-LmHElcSXxJnEmy3EqmFtxI1sYWJmcmHEtzogS8S-aXPFlXVmc8SicsSwbmtlICYgVmFyaWFudMSkIChvaG7Fq3dlacW1IEhldcWxc8SLaykKKAogIMSYIDEpxZ3Fs8SHxaDEoiBlbXBmxblsxKTGjCBud3IoxbDEv8WKKVsixZLEpMW_eSI9ImdpdmVfYm94IsSUxJbGjcaPMsaSSMSwxaNpZyDEt27EgnrGgEFsxbVybmHEi8a1xqDGosakxqZhxqjGqsasbsauxrAixZhlZXNob3DGu8WMxr7EmTPGkseNxKlwdWJsaWPGt29va2Nhc8WrZsSnxaVoL8Snx4_HkceTx4fEpMeKdCzEpmJlcsaYcsWqbm5ixbAgxappxKXFn8W7xKlCxJ_EsnLEvmfEp8agxo_GjcSmxpJwyI4gTsasyJDIksiUyJYoxKTEt8S-IEJlZ8WxZmZlyItLRUlOICLHpMWwyJlnIsaJxo3HlsalxL7HmWHGqcarxI3HnXTGr8axx7DHsse0x7bHuMe6x7zGu8aqx5HEjSJ-xqDGjSJrxZ_FoWHFoyjIgMWZxal8yKLEpyk_fMazxrVbWzpzcGFjZTpdXSrGuHjJt8a0ZcqGfHTJrMiAKMmzbHzJr8Wza3zKhil8dW3Ehm7GhsmuxabKlcmyyLnEp8qXxrnKmca1csiAxKRrypDKpMqSypTJscqYfMehZcm6ybzJvsqAyoLKhMqGIsiLaca8yKXEmcinYsipyKvIuMmvxb5idW7HhsiOyLDIlXLHlcajyY7Gp8mRx5vJlMeeyZjHscezx7XGuMmdx7tlyaAixLvFpcWxcMSLxIfJpMmmyYTJqcW-yavJrcqxypbKkcm1yojJucm7yb3Jv8qByoPKhca5y7bKisu-yo11yo_KkcqTyqHKssqnyprKnMSHyp_LssqjyKPKksqzyqnKq8Wpyq7MkMyGaMmwypbKs8q1yrfLucq6y7zKvcq_y4HHqsinIGPLhsiPQXR0xbHLi3TGoWHEo8S3xp5nzLAox53Eosywx4nIj8iewrzIoMmLxqHLlMeYx5rJk8atyZbHn8mZy53JnMe5y6HLo8ufa3MiIcaxecejx6jLk8eXyY_Nhcecy5oizYrJm82QyZ7LosSJzZ_LnM2hx7fNjcmffiJeKHRoyYhzyrTEvsa2xobFo2YpJMq-IMuAxJUpxYzGj8WPIEHMg8ijyI0KxI8gxrhkecSVPsSVzopzxapsIHF0xJU&c=BOa18Rj6dL&R=)

```python
[out:json][timeout:120];

// --- München als Suchfläche
{{geocodeArea:München}}->.a;

// --- Sammelabfrage: Kreislaufschränke & Varianten (ohne weite Heuristik)
(
  // 1) Kanonisch empfohlen
  nwr(area.a)["amenity"="give_box"];

  // 2) Häufig genutzte Alternative
  nwr(area.a)["amenity"="freeshop"];

  // 3) Als public_bookcase falsch/alternativ genutzt, aber erkennbar kein reines Bücherregal
  //    a) per Name erkennbar (engere Begriffe, KEIN "sharing")
  nwr(area.a)["amenity"="public_bookcase"]["name"~
    "kreislauf(schrank|regal)?|give[[:space:]]*box|givebox|tausch(regal|schrank|box)|umsonst(schrank|regal|box)|verschenk(regal|schrank|box)|free[[:space:]]*box", i];

  //    b) per Beschreibung erkennbar
  nwr(area.a)["amenity"="public_bookcase"]["description"~
    "kreislauf(schrank|regal)?|give[[:space:]]*box|givebox|tausch(regal|schrank|box)|umsonst(schrank|regal|box)|verschenk(regal|schrank|box)|free[[:space:]]*box", i];

  //    c) per Attribut nahegelegt (nicht nur Bücher)
  nwr(area.a)["amenity"="public_bookcase"]["books"!="yes"];
  nwr(area.a)["amenity"="public_bookcase"]["public_bookcase"~"^(things|free_stuff)$", i];
);

// --- Ausgabe
out body;
>;
out skel qt;
```