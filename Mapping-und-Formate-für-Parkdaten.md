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

