# Providers Save [POST]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/provider/"`
|
Method: `POST`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## Body Example:
```javascript
{
    "name_provider": "Proveedor",
    "nit_provider": "123456789-0",
    "name_contact_person": "Obi Wan Kenobi",
    "bank": "BBVA"
}
```

## Validate Fields:

| Field                   | type data       |maxlength  | Required  |
| ------------------------|-----------------|-----------|-----------|
| name_provider           | String          | 255       | YES       |
| nit_provider            | String          | 11 (9-1)  | YES       |
| name_contact_person     | String          | 255       | YES       |
| bank                    | Instance        | 50        | YES       |
| number_contact_person   | String          | 10        | NO        |
| number_account_banking  | String          | 15        | NO        |


## cURL

```curl
curl -X POST -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/provider/ --data '{
    "name_provider": "Proveedor",
    "nit_provider": "123456789",
    "name_contact_person": "Obi Wan Kenobi",
    "bank": "BBVA"
}'
```
## Response:

### Success

```javascript
200 OK
{
    "id": 1,
    "uuid": "18e55699-9cea-4b21-92c8-1431d185bafb",
    "name_provider": "Proveedor",
    "nit_provider": "123456789-0",
    "name_contact_person": "Obi Wan Kenobi",
    "number_contact_person": "Sin información en la tabla",
    "is_active": true,
    "created_at": "2023-02-28 21:39",
    "modified_at": "2023-02-28 21:39",
    "bank": {
        "name_bank": "BBVA",
        "accoun_banking": "Sin información en la tabla"
    }
}
```
***

### Errors

**If you try same banks already exists**

```javascript
Status Code: 400 Bad Requests
msg:

"{'name_provider': 'Provider Already Exists'}"
```
***

**Max length extra limint**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "<filed>": [
        "max length is 50"
    ]
}
```

**If you send a bank doesn't exists**

>Show the list available banks

```javascript
Status Code: 400 Bad Requests
msg:

"Banks Doesn't exists: List available: ['otrobanco', 'bbva']"
```

***

**Validate NIT**

**If max length limint**
```javascript
Status Code: 400 Bad Requests
msg:

{
    "nit_provider": [
        "max length is 11"
    ]
}
```

**if send value not allowed**
```javascript
Status Code: 400 Bad Requests
msg:

"[\"['1234567890 must be 9 digit before the dash (-) or just 9 digit']\"]"
```

***

# Providers List [GET]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/provider/"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## cURL

```curl
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/provider/
```

## Response:

### Success

```javascript
200 OK
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "uuid": "bcebd209-d4be-4b6c-b833-1a52c8e06c13",
            "name_provider": "Proveedor",
            "nit_provider": "123456789-0",
            "name_contact_person": "Obi Wan Kenobi",
            "number_contact_person": "Sin información en la tabla",
            "is_active": true,
            "created_at": "2023-02-28 20:33",
            "modified_at": "2023-02-28 20:33",
            "bank": {
                "name_bank": "BBVA",
                "accoun_banking": "Sin información en la tabla"
            }
        }
    ]
}
```

**When pagintations it's present**

```javascript
200 OK
{
    "count": 10,
    "next": "http://localhost:8000/v1/provider/?page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "uuid": "9a89fe34-4e9b-49aa-b709-508b54d2f032",
            "name_provider": "Proveedor",
            "nit_provider": "123456789-0",
            "name_contact_person": "Obi Wan Kenobi",
            "number_contact_person": "Sin información en la tabla",
            "is_active": true,
            "created_at": "2023-02-28 21:35",
            "modified_at": "2023-02-28 21:35",
            "bank": {
                "name_bank": "BBVA",
                "accoun_banking": "Sin información en la tabla"
            }
        },
        {................}
    ]
}
```
***
**If don't have any data**

```javascript
200 OK
{
  "count": 0,
  "next": null,
  "previous": null,
  "results": []
}
```

***

# Providers Details [GET]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/provider/{id}/"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## cURL

```curl
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/provider/4/
```

## Response:

### Success

```javascript
200 OK
{
  "id": 4,
  "uuid": "18e55699-9cea-4b21-92c8-1431d185bafb",
  "name_provider": "Proveedor",
  "nit_provider": "123456789-0",
  "name_contact_person": "Obi Wan Kenobi",
  "number_contact_person": "Sin información en la tabla",
  "is_active": true,
  "created_at": "2023-02-28 21:39",
  "modified_at": "2023-02-28 21:39",
  "bank": {
    "name_bank": "BBVA",
    "accoun_banking": "Sin información en la tabla"
  }
}
```
***
**If you try to get banks that doesn't exists**

```javascript
Status Code: 400 Bad Requests

"Providers Doesn't exists"
```

***

# Providers Update [PUT]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/provider/{id}/"`

Method: `PUT`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## Body Example:
```javascript
{
    "name_provider": "Proveedor 21",
    "nit_provider": "123456789-0",
    "name_contact_person": "Obi Wean Kenobi",
    "bank": "bbva"
}
```

## Validate Fields:

| Field                   | type data       |maxlength  | Required  |
| ------------------------|-----------------|-----------|-----------|
| name_provider           | String          | 255       | YES       |
| nit_provider            | String          | 11 (9-1)  | YES       |
| name_contact_person     | String          | 255       | YES       |
| bank                    | Instance        | 50        | YES       |
| number_contact_person   | String          | 10        | NO        |
| number_account_banking  | String          | 15        | NO        |

## cURL

```curl
curl -X PUT -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/provider/4/ --data '{
    "name_provider": "Proveedor 21",
    "nit_provider": "123456789-0",
    "name_contact_person": "Obi Wean Kenobi",
    "bank": "bbva"
}'
```

## Response:

### Success

```javascript
200 OK
{
    "id": 4,
    "uuid": "18e55699-9cea-4b21-92c8-1431d185bafb",
    "name_provider": "Proveedor 1",
    "nit_provider": "123456789-0",
    "name_contact_person": "Obi Wean Kenobi",
    "number_contact_person": "Sin información en la tabla",
    "is_active": true,
    "created_at": "2023-02-28 21:39",
    "modified_at": "2023-02-28 21:51",
    "bank": {
        "name_bank": "BBVA",
        "accoun_banking": "Sin información en la tabla"
    }
}
```
***

### Errors [Same ProvidersSave]

**If you try same banks to already exists**

```javascript
Status Code: 400 Bad Requests
msg:

"{'name_provider': 'Provider Already Exists'}"
```
***

**Max length extra limint**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "<field>": [
        "max length is NUMBER"
    ]
}
```

***

**If you send other type data requirid**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "<field>": [
        "must be of string type"
    ]
}
```

***

# Providers Delete [DELETE]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/provider/{id}/"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## cURL

```curl
curl -X DELETE -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/provider/4/
```

## Response:

### Success

```javascript
200 OK
{
  "msg": "The record it's was delete"
}
```
***
**If you try to delete banks that doesn't exists**

```javascript
Status Code: 400 Bad Requests

"Providers Doesn't exists"
```