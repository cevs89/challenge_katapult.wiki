# Dashboard

URL_BASE : `"http://localhost or http://domain.com"`

URL: `URL_BASE + "/v1/dashboard/view/"`

Method: `GET`

## Header:

```javascript
Content-Type: application/json
Authorization: Token token_key
```

## Response:

### Success

```javascript
200 OK
{
    "statistics": {
        "providers": 1,
        "banks": 1
    }
}
```
***

**If don¿t have any statistics**
```javascript
200 OK
{
    "statistics": {
        "providers": 0,
        "banks": 0
    }
}
```
***