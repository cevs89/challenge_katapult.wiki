# Obtain Token

URL_BASE : `"http://localhost or http://domain.com"`

### Get informations users login.

URL: `URL_BASE + "/v1/accounts/login/"`

Method: `POST`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## Body Example:
```javascript
{
    "username": "katapult@example.com",
    "password": "katapult123"
}
```

## Validate Fields:

| Field            | type data       |maxlength  | Required  |
| -----------------|-----------------|-----------|-----------|
| username (Email) | String          | NA        | YES       |
| password         | password        | NA        | YES       |


## Response:

### Success

```javascript
200 OK
{
    "token": "f307d92798f0da18398451c9452ee8a87dea"
}
```
***

### Errors

**If your credentials are wrong**

```javascript
Status Code: 400 Bad Requests
msg:

{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}
```

***

**If you send other field doesn't required**

Example:

```javascript
{
    "email": "katapult@example.com",
    "password": "katapult1s23"
}
```

```javascript
Status Code: 400 Bad Requests
msg:

{
    "username": [
        "This field is required."
    ]
}
```