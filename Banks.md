# Banks Save [POST]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/banks/"`

Method: `POST`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## Body Example:
```javascript
{
    "name": "BBVA"
}
```

## Validate Fields:

| Field | type data       |maxlength  | Required  |
| ------|-----------------|-----------|-----------|
| name  | String          | 50        | YES       |

## cURL

```curl
curl -X POST -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/banks/ --data '{
    "name": "BBVA"
}'
```
## Response:

### Success

```javascript
200 OK
{
    "id": 1,
    "uuid": "a0628ec4-b2a6-4327-bad6-cc9f944eda7a",
    "name_bank": "bbva",
    "is_active": true,
    "created_at": "2023-02-28 21:06",
    "modified_at": "2023-02-28 21:06"
}
```
***

### Errors

**If you try same banks already exists**

```javascript
Status Code: 400 Bad Requests
msg:

"{'name_bank': 'Already Exists: bbva'}"
```
***

**Max length extra limint**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "name": [
        "max length is 50"
    ]
}
```

***

**If you send other type data requirid**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "name": [
        "must be of string type"
    ]
}
```

***

# Banks List [GET]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/banks/"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## cURL

```curl
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/banks/
```

## Response:

### Success

```javascript
200 OK
[{
  "id": 2,
  "uuid": "a0628ec4-b2a6-4327-bad6-cc9f944eda7a",
  "name_bank": "bbva",
  "is_active": true,
  "created_at": "2023-02-28 21:06",
  "modified_at": "2023-02-28 21:06"
}, {.....}]
```
***
**If don't have any data**

```javascript
200 OK
[]
```

***

# Banks Details [GET]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/banks/{id}/"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## cURL

```curl
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/banks/4/
```

## Response:

### Success

```javascript
200 OK
{
    "id": 1,
    "uuid": "619b8d68-5b78-4606-a0cb-18e6209ab4c0",
    "name_bank": "bbva",
    "is_active": true,
    "created_at": "2023-02-28 20:33",
    "modified_at": "2023-02-28 20:33"
}
```
***
**If you try to get banks that doesn't exists**

```javascript
Status Code: 400 Bad Requests

"Banks Doesn't exists"
```
***

# Banks Update [PUT]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/banks/{id}/"`

Method: `PUT`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## Body Example:
```javascript
{
    "name": "otroBanco"
}
```

## Validate Fields:

| Field | type data       |maxlength  | Required  |
| ------|-----------------|-----------|-----------|
| name  | String          | 50        | YES       |


## cURL

```curl
curl -X PUT -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/banks/4/ --data '{
    "name": "CARLOS"
}'
```

## Response:

### Success

```javascript
200 OK
{
    "id": 1,
    "uuid": "a0628ec4-b2a6-4327-bad6-cc9f944eda7a",
    "name_bank": "otrobanco",
    "is_active": true,
    "created_at": "2023-02-28 21:06",
    "modified_at": "2023-02-28 21:18"
}
```
***

### Errors [Same BanksSave]

**If you try same banks to already exists**

```javascript
Status Code: 400 Bad Requests
msg:

"{'name_bank': 'Already Exists: bbva'}"
```
***

**Max length extra limint**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "name": [
        "max length is 50"
    ]
}
```

***

**If you send other type data requirid**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "name": [
        "must be of string type"
    ]
}
```
***

# Banks Delete [DELETE]

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/banks/{id}/"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## cURL

```curl
curl -X DELETE -H 'Content-Type: application/json' -H 'Authorization: Token <token_key>' -i http://localhost:8000/v1/banks/4/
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

"Banks Doesn't exists"
```