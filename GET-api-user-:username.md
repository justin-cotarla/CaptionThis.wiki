## Endpoint
`/api/user/:username`

## Description
Get user from username

## Request
### Method
`GET`

### Header
none

### Body
none

### Params
none

## Response
### Body
```
{
    user: {
        id: int,
        username: string,
        dateAdded: string,
    }
    code: int,
}
```
### Codes
* 1: good
* 2: user does not exist
* 3: unknown error