# Willkommen zum Mobidp-Datenmodell Wiki 🚗📊

Dieses Wiki dokumentiert das **kanonische Datenmodell für Mobidp Parking Sites**.  
Es dient als zentrale Referenz für Entwickler, Data Scientists und alle, die mit unseren Parkplatz- und Taxistand-Daten arbeiten.

---

## Zielsetzung 🎯
Dieses Wiki soll helfen, Daten **konsistent, verständlich und nutzbar** zu halten.  
Es zeigt, wie jedes Feld korrekt verwendet wird, welche Werte erwartet werden und wie Sonderfälle behandelt werden.

---

## Was du hier findest 📖

- **Feldbeschreibungen** – Erklärung jedes Feldes im Datenmodell und Beispiele für die korrekte Nutzung.  
- **JSON-Beispiele** – Konkrete Datensätze, die zeigen, wie die Felder ausgefüllt werden sollen.  
- **Best Practices** – Tipps für saubere, konsistente und nachvollziehbare Datenerfassung.  
- **Links & Ressourcen** – Weiterführende Dokumentation, APIs und externe Referenzen.

---

## Hinweise zur Nutzung 🛠
- Alle Felder, die optional sind, sollten nur gesetzt werden, wenn **relevante Informationen** vorliegen.  
- Redundante Informationen vermeiden – z. B. `description` nicht gleich `name` setzen.  
- Einheitliche Formate für Zeit, Koordinaten und Adressen einhalten.  
- Null-Werte sauber verwenden (`null`), statt Platzhalter wie `"None"` oder leere Strings.


