## Endpoint
`/api/captions/:id`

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
    value: int, string
}
```
**- operation**
* 'edit': changes the current caption to a new specified caption.
* 'select': updates the caption to be marked as the accepted caption or as the rejected answer. Accepted values are -1, 0, 1.
* 'vote': updates the caption's vote value. Accepted values are -1, 0, 1.

### Params
* id: int

## Response
### Body
For the 'edit' and 'select' operation:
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
* 11: unauthorized
* 21: invalid input
* 22: invalid operation
* 23: invalid user operation
* 32: caption does not exist
* 99: unknown error