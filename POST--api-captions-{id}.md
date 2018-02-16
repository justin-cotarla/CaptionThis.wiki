## Endpoint
`/api/captions/{id}`

## Description
Update the caption specified by the id in the path depending on the passed operation.

## Request
### Method
`POST`

### Header
none

### Body
```
{
    operation: string,
    value: int
}
```
**- operation**
* 'select': updates the caption to be marked as the accepted caption or as the rejected answer. Accepted values are -1, 0, 1.
* 'vote': updates the caption's vote value. Accepted values are -1, 0, 1.

### Params
* id: int

## Response
### Body
For the 'select' operation:
```
{
    code: int,
}
```

For the 'vote' operation:
```
{
    code: int,
    votes: int
}
```
### Codes
* 1: good
* 2: invalid input
* 3: unknown error
* 4: unauthorized