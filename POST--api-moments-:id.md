 ## Endpoint
`/api/moments/:id`

## Description
Edit moment with the corresponding id of `:id`.

## Request
### Method
`POST`

### Header
none

### Body
```
{
    description: string,
}
```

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
* 33: moment does not exist
* 99: unknown error