# Mobidp – Das kanonische Datenmodell

### 🔹@type
`"ParkingSite$Bean"` ist **immer** zu setzen.

**Beispiel:**
```json
{"@type": "mobidp.parking.ParkingSite$Bean"}
```
---

### 🔹description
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
### 🔹 name

Das optionale Feld name [0..1] enthält – sofern vorhanden – den offiziellen, eindeutigen und menschenlesbaren Namen des Parkplatzes, Parkhauses oder Standortes; generische Bezeichnungen sind unzulässig, Redundanz zu description ist zu vermeiden.

**Typ:** `String`

**Beispiele:**
```json
{"name": "Parkplatz Grotenburg-Stadion"}
```

```json
{"name": null}
```
---
### 🔹publicationTime  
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
### 🔹externalId  
Dieses Feld ist **obligatorisch** [1..1].  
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
