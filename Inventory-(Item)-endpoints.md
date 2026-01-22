# Inventory (Item)
### GET `/inventory`
```
Authorization: Bearer <jwt-token>
```
### Response `200 OK`
```json
[]
```
### Response `403 Forbidden`
```json
{
    "timestamp": "string",
    "status": 403,
    "error": "Forbidden",
    "path": "/inventory"
}
```