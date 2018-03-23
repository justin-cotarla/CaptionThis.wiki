 ## Endpoint
`/api/captions/:id`

## Description
Delete caption with the corresponding id of `:id`.

## Request
### Method
`DELETE`

### Header
none

### Body
none

### Params
```id```

## Response
### Body
```
{
    code: int,
}
```
### Codes
* 1: good
* 11: unauthorized 
* 21: invalid input
* 22: invalid user operation
* 32: caption does not exist
* 99: unknown error