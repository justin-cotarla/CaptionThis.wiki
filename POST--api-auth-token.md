## Endpoint
`/api/auth/token`

## Description
Validates a token, and refreshes it

## Request
### Method
`POST`

### Header
none

### Body
```
{
    token: string,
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
* 2: invalid input
* 3: invalid token
* 4: unknown error