# Unsere Karte
- OSM Karte. [http://overpass-turbo.eu/map.html?Q=%2F*%0AThis%20has%20been%20generated%20by%20the%20overpass-turbo%20wizard.%0AThe%20original%20search%20was%3A%0A%E2%80%9Cclass%3Abicycle%3D*%E2%80%9D%0A*%2F%0A%5Bout%3Ajson%5D%5Btimeout%3A25%5D%3B%0A%2F%2F%20gather%20results%0A(%0A%20%20%2F%2F%20query%20part%20for%3A%20%E2%80%9C%22class%3Abicycle%22%3D*%E2%80%9D%0A%20%20node%5B%22class%3Abicycle%22%5D(48.03998779501747%2C11.335830688476562%2C48.242967421301366%2C11.81414794921875)%3B%0A%20%20way%5B%22class%3Abicycle%22%5D(48.03998779501747%2C11.335830688476562%2C48.242967421301366%2C11.81414794921875)%3B%0A%20%20relation%5B%22class%3Abicycle%22%5D(48.03998779501747%2C11.335830688476562%2C48.242967421301366%2C11.81414794921875)%3B%0A)%3B%0A%2F%2F%20print%20results%0Aout%20body%3B%0A%3E%3B%0Aout%20skel%20qt%3B](aktueller Abdeckungsgrad zu class:bicycle)

# Happy-Bike-Level mit Tag "class:bicycle"
Damit kann der tatsächliche Ist-Stand nach den etablierten [Berwertungsstandards](https://www.munichways.de/berwertungskriterien-radwege/) dokumentiert werden. OSM: "Normalerweise sollte nur -2 to +2 genutzt werden."	

[class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) Werte und Bedeutung:
				
- **class:bicycle=-3**
  - OSM: Unter allen Umständen vermeiden!
  - MunichWays: grau = Plan/Lücke: bzw nicht nutzen in OSM (grau gibt es ja noch nicht in der Realität
- **class:bicycle=-2**
  - OSM: Nur für kürzere Strecken nutzen oder um das Ziel zu erreichen.
  - MunichWays: schwarz = sehr stressig
- **class:bicycle=-1**
  - OSM: Wenn möglich, lieber einen anderen Weg nehmen.
  - MunichWays: rot = stressig
- Vermeide "0" und nutze lieber "-1" oder "1". --> nicht nutzen
- **class:bicycle=1**
  - OSM: Dies ist ein bevorzugter Weg.
  - MunichWays: gelb = akzeptabel
- **class:bicycle=2**
  - OSM: Ziemlich schöner Weg zum Radfahren
  - MunichWays: grün = komfortabel
- **class:bicycle=3**
  - OSM: Hervorragender Weg, für den es sich lohnt, Umwege zu nehmen!
  - MunichWays: nicht nutzen

> [Bewertungkriterien und Radnetz Definitionen](https://www.munichways.de/berwertungskriterien-radwege/)

- class:bicycle: **non_experienced** (nicht unterstützt)
Der Subtyp non_experienced würde in OSM unsere Zielgruppe der Alltagsradler*innen gut repräsentieren, es wird jedoch noch nicht verwendet.
In Komoot ist der Subtyp :non_experienced nicht im Suchkriterium enthalten. Somit wird es überlesen. Deshalb dürfen wir nur class:bicycle verwenden.
Ggf. können wir class:bicycle:non_experienced dennoch zusätzlich angeben, um die Hauptzielgruppe kenntlich zu machen.  [class:bicycle:non_experienced](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle), siehe Abschnitt "Liste der Nutzungsklassen" 
  - OSM: Bewertung von Wegen/Straßen für "unerfahrene" Radfahrende (z. B. Kinder oder Senioren).
  - MunichWays: Die Zielgruppe der "Interessierten"
> Die Mehrheit der Münchner fährt gerne Rad, quer durch alle Bevölkerungsgruppen.
> In Zukunft wollen 51 Prozent der Münchner*innen zwischen 14 und 69 Jahren das Fahrrad häufiger nutzen.
> Für die Zielgruppe der “Interessierten”  muss eine  komfortable Radinfrastruktur bereitgestellt werden, auf der sich auch ungeübte Radfahrende und Kinder jederzeit sicher fühlen. 
MunichWays Leitlinien [MunichWays Leitlinien: Ziele](https://docs.google.com/presentation/d/1O7NS9KpJ6s8IkpbrWmWL1Y6VK_P0tEBkHH9P5ZPOqyE/edit?usp=sharing)

# Hauptrouten mit Tag "Relations"
Das wurde bisher in München vom Baureferat verwendet. Dabei wird nicht der tatsächliche Ist-Stand der Streckenabschnitte dokumentiert, sondern beschilderte Planrouten.
- Tag "Relations" > "Bicycle Route"
- Carto map [https://t1p.de/Radnetzvergleich](https://t1p.de/Radnetzvergleich) 
- damit können missmatches identifiziert werden zwischen OSM Routen und dem RadlVorrang-Netz PLAN oder MunichWays IST.


# Ebene Radwege mit Key [smoothness](https://wiki.openstreetmap.org/wiki/Key:smoothness)
Es ist sinnvoll und wichtig den Tag [class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) durch andere Tags zu unterstützen. Neben der grundsätzlichen Kriterien für bisclye:yes ist der Attribut [smoothness](https://wiki.openstreetmap.org/wiki/Key:smoothness) sehr gut geeignet unsere Bewertungen nach Farben / Happy Bike Level / Stresslevel mit [class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) durch die Angabe der Oberflächen (bei uns "Ebene Radwege") zu ergänzen.

> [Bewertungkriterien und Radnetz Definitionen](https://www.munichways.de/berwertungskriterien-radwege/)

