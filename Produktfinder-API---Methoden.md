# Methoden

#### `GET /produkte`
Gibt einem alle Produkte zurück, die in der Datenbank gespeichert sind.

#### `POST /produkte`
Gibt einem alle Produkte zurück, die in der Datenbank gespeichert sind.

| Parameter | `text` | `filter` | `sort` | 
| ------------- | ------------- |  ------------- |  ------------- |
| Typ | String  | Array of Filter  | String  |

#### Beispiel für eine Anfrage
```json
{ "text": "iPhone", "filter": [ { "category": "Kategorie", "title": "Smartphone" } ], "sort": "price---ascending" }
```
