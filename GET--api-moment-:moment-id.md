## Endpoint
`/api/moment/`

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
```limit, default: 20```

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