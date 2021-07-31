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

# Authentifizierung 

#### `POST /signin`
Der `user_token` kann genutzt werden, um weitere Methoden zu authetifizieren. Falls der `user_token` abgelaufen ist, kann mit dem `user_refresh` eine neuer `user_token` generiert werden.

| Anfrage | Antwort |
| ------------- | ------------- |
| * `mail`<br> * `password` | `user_token`<br>`user_refresh`<br>`user_id`  |

<table>
    <thead>
        <tr>
            <th></th>
            <th>Body</th>
            <th>Layer 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>Anfrage</td>
            <td>`user_token`<br>`user_refresh`<br>`user_id`</td>
        </tr>
        <tr>
            <td>L3 Name B</td>
        </tr>
        <tr>
            <td rowspan=2>Anfrage</td>
            <td>L3 Name C</td>
        </tr>
        <tr>
            <td>L3 Name D</td>
        </tr>
    </tbody>
</table>

#### Beispiel für eine Anfrage
```json
{ "mail": "beispiel@beispiel.com", "password": "12321" }
```
