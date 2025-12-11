# Mobidp – Das kanonische Datenmodell

### 🔹@type (Pflicht)
`"ParkingSite$Bean"` ist **immer** zu setzen.

**Beispiel:**
```json
{"@type": "mobidp.parking.ParkingSite$Bean"}
```
---

### 🔹description (Optional)
Dieses Feld ist **optional**.  
Es darf **nur gesetzt werden, wenn wirklich informative Ergänzungen** zum Datensatz vorhanden sind.  
`description` darf **nicht redundant** zu `name` oder anderen Feldern sein (also **kein** `{"description": "Parkhaus Aegidii"}` wenn `name = "Parkhaus Aegidii"`).

**Typ:** `String`

**Beispiele:**
```json
{"description": "Das Parkhaus wird vom 01.12.2025 bis zum 12.12.2025 instandgesetzt und ist geschlossen."}
```

```json
{"description": null}
```
---
### 🔹name (Optional)

Das optionale Feld name enthält – sofern vorhanden – den offiziellen, eindeutigen und menschenlesbaren Namen des Parkplatzes, Parkhauses oder Standortes; generische Bezeichnungen sind unzulässig, Redundanz zu description ist zu vermeiden.

**Typ:** `String`

**Beispiele:**
```json
{"name": "Parkplatz Grotenburg-Stadion"}
```

```json
{"name": null}
```
---
### 🔹publicationTime (Pflicht) 
Es enthält einen **Zeitpunkt im ISO-8601-Format** mit optionaler Zeitzone.  
Wenn keine Zeitzone explizit angegeben ist, wird **UTC** als Standard angenommen.

**Typ:** `DateTime (ISO-8601)`

**Beispiele:**
```json
{"publicationTime": "2025-08-22T10:15:30Z"}
```

```json
{"publicationTime": "2025-08-22T12:15:30+02:00"}
```

```json
{"publicationTime": null}
```
---
### 🔹externalId (Pflicht) 
Es dient als **eindeutiger Schlüssel** für den Datensatz und ermöglicht die **Identifikation** über verschiedene Systeme hinweg. Er sollte möglichst stabil bleiben (keine Änderungen bei trivialen Anpassungen). Hierbei sollte der Präfix immer der Name des mobidp-impoters sein, nach dem Stil: `"IMPORTER_NAME"- "Id_aus_der_Quelldatei"`  

**Typ**  `String` 

**Beispiele:**
```json
{"externalId": "park-and-ride-bielefeld-01"}
```

```json
{"externalId": "parkplaetze-krefeld-13"}
```
```json
{"externalId": "taxistand-nrw-03"}
```
```json
{"externalId": null}
```
---
### 🔹externalVersion (Optional) 

Dieses Feld ist **optional**.  
Es dient zur **Versionierung des externen Datensatzes** (z. B. wenn ein Importer oder die Quellschnittstelle für denselben Datensatz eine neue Version liefert). 

**Typ:** `String` 

**Beispiele:**  
```json
{"externalVersion": "2025-01-15T12:00:00Z"}
```
```json
{"externalVersion": "v2"}
```
```json
{"externalVersion": null}
```
---
### 🔹type (Pflicht) 

Dieses Feld beschreibt die **Art der Parkfläche** und dient zur Klassifikation. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt, ansonsten bleibt es `null`. Die möglichen Werte sind standardisiert und stammen aus einem festgelegten Enum (z. B. `"ON_STREET"`, `"CAR_PARK"`, `"OFF_STREET_PARKING_GROUND"`). Der Wert muss **eindeutig zur Parkplatzart passen** und darf nicht frei erfunden werden. Für genauere Kategorisierung siehe Kapitel "Kategorisierung der Parkplatz- Arten" 

**Typ:** `Enum`  

**Beispiele:**  
```json
{"type": "ON_STREET"}
```
```json
{"type": "CAR_PARK"}
```
```json
{"type": null}
```
---
#### 🔹 ParkingSiteTypeEnum (Pflicht)

Enumeration zur Beschreibung der **Art einer Parkfläche**. Sie dient der Klassifikation, z. B. für die Zuordnung von Services, Optimierungen oder Einschränkungen.  

**Typ:** `Enumeration`  

🔸 Mögliche Werte

- **CAR_PARK**  
  Ein Parkhaus oder Parkplatz in Form eines Gebäudes.

- **ON_STREET**  
  Parken entlang der Straße.

- **OFF_STREET_PARKING_GROUND**  
  Parkplatz auf freiem Gelände, meist nur eine Ebene.

- **MOTORWAY_PARKING**  
  Autobahnparkplatz, meist inklusive Lkw-Parkmöglichkeiten und Serviceeinrichtungen für Fahrer.

- **RESTAREA**  
  Rastplatz. Lkw-Parkmöglichkeiten möglich, Fokus liegt auf Pkw.

- **TEMPORARY_PARKING**  
  Temporäre Parkfläche, z. B. für Bauarbeiten vorgesehen. Qualität und Ausstattung können provisorisch sein.

- **SPECIAL_LOCATION_PARKING**  
  Parkplatz zu einer spezifischen Einrichtung gehörend, z. B. Bahnhof, Flughafen, Einkaufszentrum.

- **OTHER**  
  Sonstige Parkflächen, die nicht in die oben genannten Kategorien passen.

✅ Hinweise
- Die Klassifikation hilft, **Services, Regeln und Optimierungen** je nach Parkflächentyp zu differenzieren.  
- Wird häufig zusammen mit `equipmentAndServices`, `security` oder `tariffDescription` genutzt, um **kontextbezogene Informationen** bereitzustellen.

---
### 🔹equipmentAndServices (Optional)

Dieses Feld beschreibt die Ausstattung und Services, die an der Parkfläche verfügbar sind, in freier, natürlicher Sprache. Es wird nur gesetzt, wenn die Quelle diese Informationen bereitstellt; ansonsten bleibt die Liste leer `[]`. Der Text sollte klar und präzise angeben, welche Einrichtungen oder Dienstleistungen vorhanden sind (z. B. Ladestationen, WC, Fahrradständer, überdachte Parkplätze) und keine codierten Werte oder Enums enthalten.

**Typ:** `String` 

**Beispiele:**  
```json
{"equipmentAndServices": ["Ladestation für Elektroautos, Fahrradständer, überdachte Parkplätze"]}
```
```json
{"equipmentAndServices": ["Toiletten und Getränkeautomat vorhanden"]}
```
```json
{"equipmentAndServices": []}
```
---
### 🔹security (Optional)

Dieses Feld beschreibt die **Sicherheitsaspekte**, die an der Parkfläche vorhanden sind, in freier, natürlicher Sprache. Es wird nur gesetzt, wenn die Quelle diese Informationen bereitstellt; ansonsten bleibt die Liste leer `[]`. Der Text sollte **klar und präzise** angeben, welche Sicherheitsvorkehrungen vorhanden sind (z. B. Videoüberwachung, Schranken, Wachpersonal) und keine codierten Werte oder Enums enthalten.

**Typ:** `String`

**Beispiele:**  
```json
{"security": ["Videoüberwachung und Schranken vorhanden"]}
```
```json
{"security": ["Wachpersonal rund um die Uhr, beleuchtetes Gelände"]}
```
```json
{"security": []}
```
---
### 🔹openingTimesDescription (Optional)

Dieses Feld beschreibt die Öffnungszeiten der Parkfläche in freier, natürlicher Sprache. Es wird nur gesetzt, wenn die Quelle diese Informationen bereitstellt; ansonsten bleibt die Liste leer `[]`. Der Text sollte klar und präzise angeben, wann die Parkfläche geöffnet ist (z. B. „Mo-Fr 08:00–17:00“, „24/7“, „nur nach Vereinbarung“) und keine codierten Werte oder Enums enthalten. Bitte an die Vorgaben von OSM halten https://wiki.openstreetmap.org/wiki/Key:opening_hours .

Für strukturierte Angaben können die **OpenStreetMap-Notation für Öffnungszeiten** und **ISO-8601-Zeitangaben** herangezogen werden, zum Beispiel:  
- `Mo-Fr 08:00-17:00` = Montag bis Freitag von 08:00 bis 17:00 Uhr  
- `24/7` = durchgehend geöffnet  
- `Sa-Su 10:00-20:00` = Samstag und Sonntag von 10:00 bis 20:00 Uhr  

**Typ:** `String`

```json
{"openingTimesDescription": ["Mo-Fr 08:00–17:00"]}
```
```json
{"openingTimesDescription": ["Mo-Fr 08:00-12:00,13:00-17:30"]}
```
```json
{"openingTimesDescription": []}
```
---
### 🔹isOpenNow (Optional)

Dieses Feld gibt an, ob die **Parkfläche aktuell geöffnet** ist. Der Wert ist `true`, wenn die Parkfläche zum Zeitpunkt der Abfrage geöffnet ist, und `false`, wenn sie geschlossen ist. Wenn keine Information vorliegt, bleibt der Wert `null`.  


**Typ:** `Boolean`

**Beispiele:**  

```json
{"isOpenNow": true}
```
```json
{"isOpenNow": false}
```
```json
{"isOpenNow": null }
```
---
### 🔹temporaryClosed (Optional) 

Dieses Feld gibt an, ob die **Parkfläche vorübergehend geschlossen** ist – unabhängig von den regulären Öffnungszeiten. Der Wert ist `true`, wenn die Parkfläche beispielsweise wegen Wartung oder Bauarbeiten geschlossen ist, und `false`, wenn sie normal verfügbar ist.

**Typ:** `Boolean`  

**Beispiele:**  
```json
{"temporaryClosed": true}
```
```json
{"temporaryClosed": false}
```
```json
{"temporaryClosed": null}
```
---
### 🔹operatorInformation (Optional)

Dieses Feld enthält **Informationen über den Betreiber** der Parkfläche in freier, natürlicher Sprache. Es wird nur gesetzt, wenn die Quelle diese Informationen bereitstellt; ansonsten bleibt die Liste leer `[]`. 

**Typ:** `String`  

**Beispiele:**  
```json
{"operatorInformation": ["Stadtwerke München"]}
```
```json
{"operatorInformation": ["Niederlassung Ost","+49 345 940 997 00","https://www.autobahn.de/ost"]}
```
```json
{"operatorInformation": []}
```
---
### 🔹tariffDescription (Optional)

Dieses Feld beschreibt die **Parkgebühren** der Parkfläche in freier, natürlicher Sprache. Es wird nur gesetzt, wenn die Quelle diese Informationen bereitstellt; ansonsten bleibt die Liste leer `[]`. Der Text sollte **klar und präzise** angeben, welche Tarife gelten (z. B. „2 € pro Stunde“, „kostenlos am Wochenende“). 

**Typ:** `String`  

**Beispiele:**  
```json
{"tariffDescription": ["Park-Tarif – 1. – 2. Std.: 2,00 € / 60 Min. ab 3. Std.: 1,50 € / 60 Min."]}
```
```json
{"tariffDescription": ["Kostenlos am Wochenende"]}
```
```json
{"tariffDescription": []}
```
---
### 🔹freeParking (Optional)

Dieses Feld gibt an, ob die **Parkfläche kostenfrei** ist. Der Wert ist `true`, wenn das Parken an diesem Standort kostenlos ist, und `false`, wenn Gebühren erhoben werden. Wenn keine Information vorliegt, bleibt der Wert `null`. 

**Typ:** `Boolean`  

**Beispiele:**  
```json
{"freeParking": true}
```
```json
{"freeParking": false}
```
```json
{"freeParking": null}
```
---
### 🔹zoneDescription (Optional)

Dieses Feld beschreibt eine **spezifische Zone**, zu der die Parkfläche gehört, in freier, natürlicher Sprache. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt die Liste leer `[]`. Typische Beispiele sind Tarifzonen, Bewirtschaftungszonen oder städtische Parkzonen. Sie kann ebenfalls wie in Beispiel 2 formatiert dargestellt werden.

**Typ:** `String`

**Beispiele:**
```json
{"zoneDescription": ["Innenstadt Tarifzone A"]}
```
```json
{"zoneDescription": ["de:05124:11313", "Wuppertal Sonnborn Bf", "Wuppertal"]}
```
```json
{"zoneDescription": []}
```
---
### 🔹urlLinkAddress (Optional)

Dieses Feld enthält eine **URL-Adresse**, die auf eine Internetressource verweist, von der weitere relevante Informationen zur Parkfläche abgerufen werden können. Es wird nur gesetzt, wenn die Quelle eine gültige URL bereitstellt; ansonsten bleibt der Wert `null`. 

**Typ:** `String`  

**Beispiele:**  
```json
{"urlLinkAddress": "https://www.stadtwerke-muenchen.de/parkhaus/zentral"}
```
```json
{"urlLinkAddress": "https://www.autobahn.de/ost"}
```
```json
{"urlLinkAddress": null}
```
---
### 🔹maximumParkingDuration (Optional)

Dieses Feld gibt die **maximale Parkdauer** an, die an der Parkfläche erlaubt ist. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`. 

Die Dauer wird im **ISO-8601-Format** angegeben, zum Beispiel:  
- `PT2H` = 2 Stunden  
- `P1D` = 1 Tag  
- `PT30M` = 30 Minuten  

**Typ:** `Duration`  

**Beispiele:**  
```json
{"maximumParkingDuration": "PT2H"} 
```
```json
{"maximumParkingDuration": "P1D"} 
```
```json
{"maximumParkingDuration": null} 
```
---
### 🔹numberOfSpaces (Optional)

Dieses Feld gibt die **Gesamtanzahl der Parkplätze** an, die an der Parkfläche verfügbar sind. Geschlossene Stellplätze (z. B. wegen Wartung oder Bauarbeiten) sind dabei **nicht enthalten**. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`.

**Typ:** `Integer`  

**Beispiele:**  
```json
{"numberOfSpaces": 120}
```
```json
{"numberOfSpaces": null}
```
---
### 🔹availableSpaces (Optional)

Dieses Feld gibt die **aktuell freien Stellplätze** an, die an der Parkfläche verfügbar sind. Es beschreibt also die Anzahl der **momentan unbesetzten Parkplätze**. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`. Der Wert ist **dynamisch** und kann sich in **Echtzeit** ändern.

**Typ:** `Integer`  

**Beispiele:**  
```json
{"availableSpaces": 37}
```
```json
{"availableSpaces": 0}
```
```json
{"availableSpaces": null}
```
---
### 🔹id (Pflicht)

Dieses Feld enthält den **eindeutigen Identifikator** der Parkfläche (Rohdatei). Es wird automatisch vergeben und dient dazu, die Parkfläche in Datensätzen eindeutig zu referenzieren. Der Wert darf **nicht null** sein und sollte für jede Parkfläche einzigartig sein.  

**Typ:** `String`  

**Beispiele:**  
```json
{"id": "parking_12345"}
```
```json
{"id": "DE-TH-073021"}
```
---
### 🔹occupancyTrend (Optional)

Dieses Feld beschreibt den **Trend der Belegung** der Parkplätze an der Parkfläche. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`. 

Die möglichen Werte stammen aus einem **Enum `ParkingOccupancyTrendEnum`**, zum Beispiel:  
- `INCREASING` = Die Belegung steigt.  
- `DECREASING` = Die Belegung sinkt.  
- `STABLE` = Die Belegung bleibt ungefähr gleich.  
- `UNKNOWN` = Kein Trend verfügbar.  

**Typ:** `ParkingOccupancyTrendEnum`  

**Beispiele:**  
```json
{"occupancyTrend": "INCREASING"}
```
```json
{"occupancyTrend": "STABLE"}
```
```json
{"occupancyTrend": "UNKNOWN"}
```
```json
{"occupancyTrend": null}
```
---
### 🔹assignedFor (Optional)

Dieses Feld gibt an, ob die Zuweisung der Parkfläche **einschließend, ausschließlich, optimiert oder verboten** ist. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt die Liste leer `[]`. Wenn  **assignedFor** gesetzt wird, ist das **Enum `AssignmentTypeEnum`** ein Pflichtfeld.

Die möglichen Werte stammen aus dem **Enum `AssignmentTypeEnum`**:


- `ALLOWED_FOR` = Die angegebenen Benutzer- oder Fahrzeugtypen sind **erlaubt**. 
- `ONLY_FOR` = **Nur** die angegebenen Zuweisungen sind erlaubt; alle anderen nicht. Dies ist **gruppen-spezifisch**, d. h. die Angabe von Nutzern schränkt nicht Fahrzeuge ein und umgekehrt. 
- `OPTIMISED_FOR` = Die Parkfläche oder der Stellplatz ist **für diese Zuweisung optimiert**, andere Zuweisungen sind nicht automatisch verboten. 
- `PROHIBITED_FOR` = Diese Zuweisung ist **auf der Fläche oder am Stellplatz verboten**. 

**Typ:** `AssignmentTypeEnum`  

**Beispiele:**  
```json
{"typeOfAssignment": "ALLOWED_FOR"}
```
```json
{"typeOfAssignment": "ONLY_FOR"}
```
```json
{"typeOfAssignment": null}
```
Zugehörige Enums

- `UserTypeEnum` – beschreibt die Benutzertypen, z. B. „DISABLED“, „WOMEN“, „EMPLOYEES“.
- `VehicleTypeEnum` – beschreibt die Fahrzeugtypen, z. B. „CAR“, „VAN“, „BUS“.
- `FuelTypeEnum` – beschreibt den Treibstofftyp, z. B. „ALL“, „PETROL“, „BATTERY“.


- `additionalAssignment` - Dieses Feld beschreibt eine **zusätzliche Zuweisung** der Parkfläche in freier, natürlicher Sprache. Hier können zusätzliche Hinweise oder Einschränkungen angegeben werden, die nicht durch `assignedFor` und `typeOfAssignment` abgedeckt sind. Zum Beispiel: „Reserviert für Veranstaltungen am Wochenende“ oder „Zusätzliche Plätze für Elektrofahrzeuge während der Messe“. Des Weiteren können hier auch statische Parkplatzdaten festgehalten werden. Somit ist dieses Feld optional.
- `availableSpaces` - Dieses Feld gibt die **aktuell freien Stellplätze** innerhalb des Parkplatzes für die angegebene Zuweisung an (z. B. für LKWs). Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`.  

⚠️ Hinweis: Dieses Feld **soll nur in Verbindung mit `typeOfAssignment` = `OPTIMISED_FOR`, `ONLY_FOR` oder `ALLOWED_FOR`** verwendet werden und **nicht für einzelne Stellplätze**. 

*Zusammenfassendes Beispiel:*

```json
{"assignedFor": [
        {
            "typeOfAssignment": "ALLOWED_FOR",
            "vehicleType": "CAR",
            "fuelType": "BATTERY",
            "user": "ALL_USERS",
            "additionalAssignment": "Reserviert für Veranstaltungen am Wochenende",
            "availableSpaces": 22
        }
  ]
}
```
#### 🔹 VehicleTypeEnum (Optional)

Enumeration zur Beschreibung der **Fahrzeugtypen**, für die ein Parkplatz, eine Regelung oder eine Einschränkung gilt.  

**Typ:** `Enumeration`  

🔸 Mögliche Werte

- **AGRICULTURAL_VEHICLE**  
  Fahrzeug, das normalerweise für landwirtschaftliche Zwecke genutzt wird (z. B. Traktor, Mähdrescher).

- **ANY_VEHICLE**  
  Beliebiger Fahrzeugtyp.

- **ARTICULATED_BUS**  
  Gelenkbus.

- **ARTICULATED_TROLLEY_BUS**  
  Gelenk-Trolleybus.

- **ARTICULATED_VEHICLE**  
  Gelenkfahrzeug.

- **BICYCLE**  
  Fahrrad.

- **BUS**  
  Bus.

- **CAR**  
  Pkw (M1-Kategorie): max. 8 Sitzplätze zusätzlich zum Fahrersitz, max. 3,5 t.  

- **CARAVAN**  
  Wohnwagen.

- **CAR_OR_LIGHT_VEHICLES**  
  Pkw oder leichtes Fahrzeug.

- **CAR_WITH_CARAVAN**  
  Pkw mit angehängtem Wohnwagen.

- **CAR_WITH_TRAILER**  
  Pkw mit Anhänger.

- **CONSTURCTION_OR_MAINTENANCE_VEHICLE**  
  Bau- oder Wartungsfahrzeug (z. B. Bagger, Kran-Lkw).

- **FOUR_WHEEL_DRIVE**  
  Allradfahrzeug.

- **HEAVY_GOODS_VEHICLE**  
  Schwerlastfahrzeug über 3,5 t Gesamtgewicht.

- **HEAVY_GOODS_VEHICLE_WITH_TRAILER**  
  Schwerlastfahrzeug mit Anhänger.

- **HEAVY_DUTY_TRANSPORTER**  
  Schwertransporter (oft mit Übermaßen).

- **HEAVY_VEHICLE**  
  Schweres Fahrzeug (Gewichtsklasse).

- **HIGHT_SIDE_VEHICLE**  
  Hochbordiges Fahrzeug.

- **LIGHT_COMMERCIAL_VEHICLE**  
  Leichtes Nutzfahrzeug bis 3,5 t (N1).

- **LARGE_CAR**  
  Großwagen.

- **LARGE_GOODS_VEHICLE**  
  Großes Nutzfahrzeug über 3,5 t (N2 ≤ 12 t, sonst N3).

- **LIGHT_COMMERCIAL_VEHICLE_WITH_TRAILER**  
  Leichtes Nutzfahrzeug mit Anhänger.

- **LORRY**  
  Lkw (generisch).

- **METRO**  
  U-Bahn.

- **MINIBUS**  
  Kleinbus (M2): > 8 Sitzplätze, max. 5 t.

- **MOPED**  
  Moped (i. d. R. < 50cc, mit Pedalen).

- **MOTORCYCLE**  
  Motorrad.

- **MOTORCYCLE_WITH_SIDE_CAR**  
  Motorrad mit Beiwagen.

- **MOTORHOME**  
  Wohnmobil.

- **MOTORSCOOTER**  
  Motorroller (Durchstieg, kleine Räder).

- **PASSENGER_CAR**  
  Pkw (Personenbeförderung).

- **SMALL_CAR**  
  Kleinwagen.

- **TANKER**  
  Tankfahrzeug (für Flüssigfrachten).

- **THREE_WHEELES_VEHICLE**  
  Dreirädriges Fahrzeug (unspezifisch).

- **TRAILER**  
  Anhänger.

- **TRAM**  
  Straßenbahn.

- **TROLLEY_BUS**  
  O-Bus (Oberleitungsbus).

- **TWO_WHEELED_VEHCLE**  
  Zweirädriges Fahrzeug (unspezifisch).

- **VAN**  
  Van.

- **VEHICLE_WITH_CARAVAN**  
  Fahrzeug mit Wohnwagen (unspezifischer Typ).

- **VEHICLE_WITH_CATALYTIC_CONVERTER**  
  Fahrzeug mit Katalysator.

- **VEHICLE_WITHOUT_CATALYTIC_CONVERTER**  
  Fahrzeug ohne Katalysator.

- **VEHICLE_WITH_TRAILER**  
  Fahrzeug mit Anhänger (unspezifischer Typ).

- **WITH_EVEN_NUMBERED_REGISTRATION_PLATES**  
  Fahrzeug mit geradem Kennzeichen.

- **WITH_ODD_NUMBERED_REGISTRATION_PLATES**  
  Fahrzeug mit ungeradem Kennzeichen.

- **UNKNOWN**  
  Unbekannt.

- **OTHER**  
  Sonstige, nicht spezifizierte Fahrzeugtypen.

✅ Hinweise
- Die Liste kombiniert **technische Fahrzeugkategorien** (z. B. M1, N1, N2, N3) mit **praktischen Anwendungsfällen** (Caravan, Trailer, Scooter).  
- Sie kann für **Zugangsbeschränkungen, Optimierungen oder Verbote** in Kombination mit `AssignmentTypeEnum` verwendet werden.  
---
#### 🔹 FuelTypeEnum (Optional)

Enumeration zur Beschreibung der **Treibstoffarten**, die ein Fahrzeug nutzt bzw. die an einer Parkfläche oder Einrichtung (z. B. Tankstelle, Ladestation) berücksichtigt werden.  

**Typ:** `Enumeration`  

🔸 Mögliche Werte

- **ALL**  
  Alle Arten von Kraftstoff werden akzeptiert.

- **BATTERY**  
  Batterie (rein elektrischer Antrieb).

- **BIODIESEL**  
  Biodiesel.

- **DIESEL**  
  Kraftstoff für Selbstzündungsmotoren (CI = Compression Ignition).

- **DIESEL_BATTERY_HYBRID**  
  Hybridantrieb mit Diesel und Batterie.

- **ETHANOL**  
  Ethanol.

- **HYDROGEN**  
  Wasserstoff.

- **LIQUID_GAS**  
  Flüssiggas (inklusive LPG, generisch).

- **LPG**  
  Flüssiggas auf Erdölbasis (Liquefied Petroleum Gas).

- **METHAN**  
  Methangas (z. B. CNG).

- **PETROL**  
  Ottokraftstoff für Fremdzündungsmotoren (PI = Positive Ignition).

- **PETROL_95_OCTANE**  
  Benzin mit 95 Oktan.

- **PETROL_98_OCTANE**  
  Benzin mit 98 Oktan.

- **PETROL_BATTERY_HYBRID**  
  Hybridantrieb mit Benzin und Batterie.

- **PETROL_LEADED**  
  verbleites Benzin.

- **PETROL_UNLEADED**  
  unverbleites Benzin.

- **UNKNOWN**  
  Treibstoff unbekannt.

- **OTHER**  
  Sonstige, nicht spezifizierte Treibstoffarten.

✅ Hinweise
- Diese Enumeration deckt **klassische Kraftstoffe** (Diesel, Benzin, LPG), **moderne Alternativen** (Biodiesel, Ethanol, Wasserstoff) sowie **Elektro/Hybrid-Antriebe** ab.  
- Sie wird oft in Verbindung mit `AssignmentTypeEnum` und `VehicleTypeEnum` genutzt, um **Zugangsregeln oder Einschränkungen** für Parkflächen oder Umweltzonen zu beschreiben.  
---
#### 🔹 UserTypeEnum (Optional)

Enumeration zur Beschreibung der **Nutzertypen**, für die eine Parkfläche, Ausrüstung oder ein Service vorgesehen oder eingeschränkt ist.  

**Typ:** `Enumeration`  

🔸 Mögliche Werte

- **ALL_USERS**  
  Alle Nutzer.

- **SHOPPERS**  
  Einkäufer.

- **HOTEL_GUESTS**  
  Hotelgäste.

- **SUBSCIBERS**  
  Abonnenten.

- **RESERVATION_HOLDERS**  
  Nutzer mit einer gültigen Reservierung für den Parkzeitraum.

- **SEASON_TICKETS_HOLDERS**  
  Dauer- oder Saisonkarteninhaber.

- **REGISTERED_DISABLED_USERS**  
  Offiziell registrierte Menschen mit Behinderung.

- **DISABLED**  
  Menschen mit körperlicher Einschränkung.

- **HANDICAPPED**  
  Personen mit Beeinträchtigungen im Alltag.

- **HEARING_IMPAIRED**  
  Menschen mit Hörbeeinträchtigung.

- **VISUAL_IMPAIRED**  
  Menschen mit Sehbeeinträchtigung.

- **WHEEL_CHAIR_USERS**  
  Rollstuhlfahrer:innen.

- **ELDERLY_USERS**  
  Ältere Personen.

- **FAMILYS**  
  Familien.

- **MEN**  
  Männer.

- **WOMEN**  
  Frauen.

- **PREGNANT_WOMEN**  
  Schwangere Frauen.

- **PENSIOERS**  
  Rentner:innen.

- **STUDENTS**  
  Studierende.

- **STAFF**  
  Personal.

- **EMPLOYEES**  
  Angestellte.

- **CUSTOMERS**  
  Kund:innen.

- **VISITORS**  
  Besucher:innen.

- **MEMBERS**  
  Mitglieder.

- **SHORT_TERM_PARKERS**  
  Kurzzeitparkende.

- **LONT_TERM_PARKER**  
  Langzeitparkende.

- **OBERNIGHT_PARKER**  
  Übernachtende Parkende.

- **SPORT_EVENT_AWAY_SUPPORTERS**  
  Gästefans bei Sportveranstaltungen.

- **SPORT_EVENT_HOME_SUPPORTERS**  
  Heimfans bei Sportveranstaltungen.

- **RESIDENTS**  
  Anwohner:innen.

- **COMMUTERS**  
  Pendler:innen.

- **PARK_AND_RIDE_USERS**  
  Nutzer:innen, die vom Parkplatz auf den öffentlichen Verkehr umsteigen.

- **PARK_AND_WALK_USERS**  
  Nutzer:innen, die vom Parkplatz aus zu Fuß weitergehen.

- **PARK_AND_CYCLE_USERS**  
  Nutzer:innen, die vom Parkplatz auf das Fahrrad umsteigen.

- **UNKNOWN**  
  Nutzergruppe unbekannt.

- **OTHER**  
  Sonstige Nutzergruppen.

✅ Hinweise
- Diese Enumeration erlaubt die **gezielte Einschränkung oder Freigabe von Parkflächen** für bestimmte Nutzergruppen.  
- Sie wird häufig in Kombination mit `AssignmentTypeEnum`, `VehicleTypeEnum` und `FuelTypeEnum` verwendet, um **präzise Zugangsregeln** festzulegen.  
---
#### 🔹 availableSpaces (Optional)

Dieses Feld gibt die **Gesamtzahl der aktuell freien Stellplätze** innerhalb einer Parkfläche für eine bestimmte Zuweisung (Assignment) an, z. B. für LKW oder bestimmte Nutzergruppen.  

Das Feld wird **nur in Verbindung mit `typeOfAssignment = "OPTIMISED_FOR"` oder `typeOfAssignment = "ALLOWED_FOR"`** verwendet.  
Es darf **nicht** genutzt werden, wenn ein einzelner Stellplatz beschrieben wird.  

**Typ:** `Integer`   

**Beispiele:**  
```json
{"availableSpaces": 15}
```
```json
{"availableSpaces": null}
```
---
### 🔹locationDescriptor (Optional)

Dieses Feld enthält eine **ergänzende, menschenlesbare Beschreibung des Standorts** der Parkfläche. Die komplette Adresse des Standortes kann hier notiert werden. Zusätzlich kann es als Zusatzinformation dienen, die über die reine Adresse oder Geokoordinaten hinausgeht (z. B. „gegenüber dem Hauptbahnhof“, „neben Gebäude A der Universität“). Wenn die Quelle diese Information nicht bereitstellt, bleibt der Wert `null`.  

**Typ:** `String`  

**Beispiele:**  
```json
{"locationDescriptor": "Mauerfeldchen 25, 52146 Würselen"}
```
```json
{"locationDescriptor": "Gegenüber dem Hauptbahnhof, Eingang Süd"}
```
```json
{"locationDescriptor": "gegenüber Splittenbrede 22"}
```
```json
{"locationDescriptor": null}
```
---
### 🔹specificAccessInformation (Optional)

Dieses Feld enthält **Informationen zu einem spezifischen Zugangspunkt** (Einfahrt oder Ausfahrt) der Parkfläche in menschenlesbarer Form. Es wird verwendet, um z. B. die Straße oder den Bereich zu beschreiben, an dem sich der jeweilige Zugang befindet. Wenn keine Quelle diese Information bereitstellt, ansonsten bleibt die Liste leer `[]`.  

**Typ:** `String`  

**Beispiele:**  
```json
{"specificAccessInformation": "Einfahrt über Musterstraße 12"}
```
```json
{"specificAccessInformation": "Ausfahrt Richtung Hauptstraße, neben der Tankstelle"}
```
```json
{"specificAccessInformation": []}
```
---
### 🔹level (Optional)

Dieses Feld gibt das **Stockwerk** oder die **Ebene** der Parkfläche an.  
- `0` = Erdgeschoss  
- `1` = erste Ebene  
- usw.  

Alternativ kann es auch die erste Ebene eines gesamten Parkplatzes angeben, z. B. wenn sich die Parkfläche auf dem Dach eines Gebäudes befindet. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`. Der Wertebereich entspricht **0 bis 1** (Integer).  

**Typ:** `Integer`  

**Beispiele:**  
```json
{"level": 0}
```
```json
{"level": 1}
```
```json
{"level": null}
```
---
### 🔹roadNumber (Optional)

Dieses Feld enthält die **Straßennummer**, wie sie von der Straßenbehörde vergeben wurde. Es dient der eindeutigen Identifikation der Straße, an der sich die Parkfläche befindet. Wenn keine Quelle diese Information bereitstellt, bleibt der Wert `null`.  

**Typ:** `String`  

**Beispiele:**  
```json
{"roadNumber": "B2"}
```
```json
{"roadNumber": "A95"}
```
```json
{"roadNumber": null}
```
---
### 🔹roadName (Optional)

Dieses Feld enthält den **Namen der Straße**, an der sich die Parkfläche befindet. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`.  

**Typ:** `String`  

**Beispiele:**  
```json
{"roadName": "Musterstraße"}
```
```json
{"roadName": "Hauptstraße"}
```
```json
{"roadName": null}
```
---
### 🔹dimension (Optional)

Dieses Feld enthält **Maße der Parkfläche** in Form von Breite, Länge oder Höhe. Die Angaben dienen der **Abbildung der räumlichen Dimensionen** und müssen nicht unbedingt der tatsächlichen Quadratmeterzahl entsprechen, z. B. bei mehrstöckigen Gebäuden oder wenn bestimmte Zonen nicht zur Gesamtfläche zählen. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`.  

**Typ:** `Object` (z. B. mit `width`, `length`, `height`) `Meter`  

**Beispiele:**  
```json
{"dimension": {"width": 2.5, "length": 5.0, "height": 2.0}}
```
```json
{"dimension": {"width": 10.0, "length": 20.0}}
```
```json
{"dimension": null}
```
---
### 🔹coordinatesForDisplay (Pflicht)

Dieses Feld enthält die **Koordinaten**, die zur Darstellung der Parkfläche auf Karten oder in Benutzeroberflächen verwendet werden. 

coordinatesForDisplay enthält `geometry`
 
#### 🔹geometry (Pflicht)

Dieses Feld enthält die **geometrische Darstellung** der Parkfläche. Es kann verschiedene Geometrietypen abbilden, z. B. einen **Punkt**, ein **Polygon** oder eine **Fläche**. Die Geometrie wird verwendet, um die exakten räumlichen Grenzen der Parkfläche in Karten und GIS-Systemen darzustellen.  

**Typ:** `Geometry`  

**Beispiele:**  
```json
{"geometry": {"type": "Point", "coordinates": [11.5820, 48.1351]}}
```
```json
{"geometry": {"type": "Polygon", "coordinates": [[[11.5820,48.1351],[11.5830,48.1351],[11.5830,48.1360],[11.5820,48.1360],[11.5820,48.1351]]]}}
```
```json
{"geometry": null}
```
---
#### 🔹srid (Pflicht)

Dieses Feld gibt das **Koordinatensystem** der Geometrie an. Es wird als **EPSG-Code** gespeichert und definiert, wie die Koordinaten interpretiert werden. Es wird nur gesetzt, wenn die Quelle diese Information bereitstellt; ansonsten bleibt der Wert `null`.  

**Typ:** `Integer`  

**Beispiele gängiger SRID-Werte:**  
- `4326` = WGS 84 (geografische Koordinaten in Grad, üblich für GPS)  
- `3857` = Spherical Mercator (projektiertes Koordinatensystem, oft für Webkarten)  
Weitere Codes und Informationen: [https://epsg.io](https://epsg.io/?q=3857)  

**Beispiele:**  
```json
{"srid": 4326}
```
```json
{"srid": 3857}
```
```json
{"srid": null}
```
---
### 🔹time (Pflicht)

Dieses Feld beschreibt den **zeitlichen Gültigkeitsbezug** eines Datensatzes und legt fest, **wann die Informationen gültig sind**.  

- **startTime**: Beginn der Gültigkeit. Wenn nur `startTime` angegeben ist, gilt der Datensatz ab diesem Zeitpunkt.  
- **endTime**: Ende der Gültigkeit. Wenn sowohl `startTime` als auch `endTime` angegeben sind, definiert dies einen **übergeordneten Gültigkeitszeitraum**. Alle Zeitpunkte ≥ `startTime` und < `endTime` liegen innerhalb dieses Bereichs. **endTime muss größer als startTime sein**.  

Optional können folgende Felder verwendet werden, um die Gültigkeit weiter zu verfeinern:  
- **validPeriods**: Legt Gültigkeitsperioden innerhalb des übergeordneten Zeitraums fest. Nur Zeitpunkte innerhalb dieser Perioden gelten als gültig.  
- **exceptionPeriods**: Legt Nicht-Gültigkeitsperioden innerhalb des übergeordneten Zeitraums fest. Alle Zeitpunkte außerhalb dieser Perioden gelten als gültig.  
- Wenn beide angegeben sind, werden zuerst die `validPeriods` ermittelt und anschließend die `exceptionPeriods` abgezogen.  

Zusätzliche Zeitpunkte:  
- **systemTime**: Erstellungszeitpunkt des Datensatzes.  
- **expiryTime**: Verfallszeitpunkt. Muss ≥ `endTime` sein, falls ein `endTime` vorhanden ist, oder > `startTime`, falls kein `endTime` gesetzt ist. Der Verfallszeitpunkt gibt an, **wie lange ein Datensatz maximal gültig ist**; danach gilt er auf jeden Fall als ungültig.  
- **deletionTime**: Löschzeitpunkt des zugeordneten Datensatzes. Falls dieses Feld gesetzt ist, wird der zugeordnete Datensatz als Löschmarkierung für das Objekt interpretiert.

**Typ:** `Object` (mit `startTime`, `endTime`, `validPeriods`, `exceptionPeriods`, `systemTime`, `expiryTime`) `Date Time`  

**Beispiele:**  
```json
{
  "time": {
    "startTime": "2025-09-30T08:00:00Z",
    "endTime": "2025-10-01T08:00:00Z",
    "validPeriods": [],
    "exceptionPeriods": [],
    "systemTime": null,
    "expiryTime": null,
    "deletionTime": null
  }
}
```
```json
{
  "time": {
    "startTime": "2025-09-30T08:00:00Z",
    "endTime": "2025-10-01T08:00:00Z",
    "validPeriods": [{"start": "2025-09-30T09:00:00Z", "end": "2025-09-30T12:00:00Z"}],
    "exceptionPeriods": [{"start": "2025-09-30T10:00:00Z", "end": "2025-09-30T10:30:00Z"}],
    "systemTime": "2025-09-29T12:00:00Z",
    "expiryTime": "2025-10-02T08:00:00Z",
    "deletionTime": null
  }
}
```
```json
{"time": null}
```






