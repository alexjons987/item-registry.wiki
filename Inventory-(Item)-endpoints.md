### GET `/inventory`
**Authentication**
```
Authorization: Bearer <jwt-token>
```
#### **Response `200 OK`**
```json
[]
```
#### **Response `403 Forbidden`**
```json
{
    "timestamp": "<timestamp>",
    "status": 403,
    "error": "Forbidden",
    "path": "/inventory"
}
```

---

### POST `/inventory/add`
**Authentication**
```
Authorization: Bearer <jwt-token>
```
**Body**
```json
{
    "level": 1,
    "name": "Book of Documentation",
    "quality": "MYTHIC",
    "origin": "Found", 
    "value": "9001"
}
```
#### **Response `200 OK`**
```json
{
    "id": 1,
    "level": 1,
    "name": "Book of Documentation",
    "quality": "MYTHIC",
    "origin": "Found", 
    "value": "9001"
}
```
#### **Response `400 Bad Request`**
```json
{
    "error": "<error-message>",
    "errors": {
        "field": "<error-message>"
    },
    "status": 400,
    "timestamp": "<timestamp>"
}
```

---

### DELETE `/inventory/delete/{id}`
**Authentication**
```
Authorization: Bearer <jwt-token>
```
#### **Response `204 No Content`**
```
<no content>
```
#### **Response `403 Forbidden`**
```json
{
    "error": "You do not have permission to delete this item",
    "status": 403,
    "timestamp": "<timestamp>"
}
```
#### **Response `404 Not Found`**
```json
{
    "error": "Item with ID {id} does not exist",
    "status": 404,
    "timestamp": "<timestamp>"
}
```

---

### PATCH `/inventory/edit/{id}`
**Authentication**
```
Authorization: Bearer <jwt-token>
```
**Body**
```json
{
    "level": 10
}
```
#### **Response `200 OK`**
```json
{
    "id": 1,
    "level": 10,
    "name": "Book of Documentation",
    "quality": "MYTHIC",
    "origin": "Found", 
    "value": "9001"
}
```
#### **Response `403 Forbidden`**
```json
{
    "error": "You do not have permission to edit this item",
    "status": 403,
    "timestamp": "<timestamp>"
}
```
#### **Response `404 Not Found`**
```json
{
    "error": "Item with ID {id} does not exist",
    "status": 404,
    "timestamp": "<timestamp>"
}
```