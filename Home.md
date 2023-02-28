# Endpoint Available

Endpoint [Obtain Token](https://github.com/cevs89/challenge_katapult/wiki/Obtain-Token)

Endpoint [Register User](https://github.com/cevs89/challenge_katapult/wiki/Register-User)

Several Endpoints [Banks Module](https://github.com/cevs89/challenge_katapult/wiki/Banks)

Several Endpoints [Provider Module](https://github.com/cevs89/challenge_katapult/wiki/Providers)

Endpoint [Show Dashboard](https://github.com/cevs89/challenge_katapult/wiki/Show-Dashboard)

***
# Initial requirements [IMPORTANT]
You need to start the project first. Follow the steps in the README

***

## General errors of the entire API

***

### Status: `405 Method Not Allowed`

Method incorrect the petition
```javascript
{
  "detail": "Method \'METHOD' not allowed."
}
```
***

### Status: `415 Unsupported Media Type`

Does not exists the header accept type

```javascript
{
  "detail": "Unsupported media type \"text/plain;charset=UTF-8\" in request."
}
```
****

### Status: `400 Bad Request`

if the json is badly written with a coma of more.

```javascript
{
  "detail": "JSON parse error - Expecting property name enclosed in double quotes: line 8 column 1 (char 182)"
}
```
***

### Status: `401 Unauthorized`

Do not was send an token
```javascript
{
  "detail": "Authentication credentials were not provided."
}
```