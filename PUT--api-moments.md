## Endpoint
`/api/moments`

## Description
Save a newly created moment into the database and upload the moment to AWS S3.

## Request
### Method
`PUT`

### Header
none

### Body
```
{
    'description': string,
    'file': string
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