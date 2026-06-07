# Schulstraßen

Schulstraßen sind Straßenabschnitte im Umfeld von Schulen, die dauerhaft oder zeitweise für den motorisierten Verkehr gesperrt werden, um sichere Schulwege zu schaffen.

Diese Seite beschreibt, wie Schulstraßen in OpenStreetMap erfasst werden können.

## Grundsatz

Schulstraßen sind kein eigener Straßentyp, sondern eine verkehrsrechtliche Regelung.

Daher wird zunächst die Straße selbst (z. B. `highway=residential`) erfasst und anschließend die verkehrlichen Einschränkungen ergänzt.

## Empfohlenes Tagging

### Temporäre Schulstraße

Zeitweise Sperrung während der Bring- und Holzeiten:

```text
highway=residential
traffic_intervention=school_street
motor_vehicle:conditional=no @ (Mo-Fr 07:30-08:15)