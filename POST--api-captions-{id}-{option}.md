## Endpoint
`/api/captions/{id}/{option}`

## Description
Update the vote count of the caption specified by the id in the path.

## Request
### Method
`POST`

### Header
none

### Body
none

### Params
* id: int
* options: downvote, upvote

## Response
### Body
```
{
    code: int,
    caption_id: int,
    votes: int
}
```
### Codes
* 1: good
* 2: invalid input
* 3: unknown error
* 4: unauthorized