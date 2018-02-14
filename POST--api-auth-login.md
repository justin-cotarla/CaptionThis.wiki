## Endpoint
`/api/auth/login`

## Description
Authenticates user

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
* 2: invalid input
* 3: user does not exist
* 4: wrong password
* 5: unknown error