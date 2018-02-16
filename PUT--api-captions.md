## Endpoint
`/api/captions`

## Description
Save a newly created caption into the database.

## Request
### Method
`PUT`

### Header
none

### Body
```
{
    'content': string,
    'moment_id': int
}
```

### Params
none

## Response
### Body
```
{
    code: int,
}
```
### Codes
* 1: good
* 2: invalid input
* 3: unknown error
* 4: unauthorized