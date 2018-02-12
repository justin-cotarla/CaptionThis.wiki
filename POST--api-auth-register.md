## Endpoint
`/api/auth/register`

## Description
Register a new user

## Request
### Method
`POST`

### Header
none

### Body
```
{
    'username': string,
    'password': string
}
```

### Params
none

## Response
### Body
```
{
    code: int,
    token: string,
}
```
### Codes
* 1: good
* 2: username exists
* 3: unknown error