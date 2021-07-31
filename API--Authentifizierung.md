# Authentifizierung

### `POST /signin` `/signup`
Der `user_token` kann genutzt werden, um weitere Methoden zu authetifizieren. Falls der `user_token` abgelaufen ist, kann mit dem `user_refresh` eine neuer `user_token` generiert werden.

#### Beispiel für eine Anfrage
```json
{ "mail": "beispiel@beispiel.com", "password": "12321" }
```
#### Beispiel für eine Antwort
```json
{ "user_token": "as09df8a0e9f80adsf80a9sd", "user_refresh": "8fn08dafas098mc0fa9s8d", "user_id": "0ads8fa09dsf" }
```

***

### `POST /token`

#### Beispiel für eine Anfrage
```json
{ "user_refresh": "8fn08dafas098mc0fa9s8d" }
```
#### Beispiel für eine Antwort
```json
{ "user_token": "as09df8a0e9f80adsf80a9sd", "user_refresh": "8fn08dafas098mc0fa9s8d" }
```

***

### `POST /logout`

#### Beispiel für eine Anfrage
```json
{ "user_refresh": "8fn08dafas098mc0fa9s8d" }
```