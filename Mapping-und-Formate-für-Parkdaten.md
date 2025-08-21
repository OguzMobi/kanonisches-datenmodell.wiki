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

