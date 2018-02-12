## Endpoint
`/api/moment/:moment-id`

## Description
Return moment information matching `:moment-id`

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
    code: int,
    moments: [{
        moment_id: int,
        user_id: int,
        img: string,
        description: string,
        date_added: string
    }]
}
```
### Codes
* 1: good
* 2: invalid input
* 3: unknown error