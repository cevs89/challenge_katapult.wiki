# Register User

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/accounts/register/"`

Method: `POST`

## Header:

```javascript
Content-Type: application/json
```

## Body Example:
```javascript
{
    "email": "carlos.velazquez@katapult.com",
    "password": "katapult123",
    "password2": "katapult123"
}
```

## Validate Fields:

| Field            | type data       |maxlength  | Required  |
| -----------------|-----------------|-----------|-----------|
| email (username) | String          | NA        | YES       |
| password         | password        | NA        | YES       |
| password2        | password        | NA        | YES       |

## Response:

### Success

```javascript
200 OK
{
    "token": "f307d92798f0da18398451c9452ee8a87dea",
    "user": {
        "email": "carlos.velazquez@katapult.com"
    }
}
```
***

### Errors

**If password and password2 doesn't match **

```javascript
Status Code: 400 Bad Requests
msg:

{
    "password": [
        "Password fields didn't match"
    ]
}

OR

{
    "password2": [
        "Password fields didn't match"
    ]
}
```

***

**If you send email not valid**

```javascript
Status Code: 400 Bad Requests
msg:
{
    "email": [
        "Enter a valid email address."
    ]
}
```

***

**If you try to register emails already exists**

```javascript
Status Code: 400 Bad Requests
msg:
{
    "email": [
        "user with this Email Address already exists."
    ]
}
```