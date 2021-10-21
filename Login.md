# Login

## Access:
`/api/login`

The login endpoint is used to gain authentication to the member-only portions on the website.

## Usage:

### POST
The post looks for two properties:
* "username" - Plain text of the user's username 
* "password" - Plain text of the user's password

If credentials are valid, returns a JWT with an accept message
If invalid credentials or malformed request, returns a 400 error.

#### Response Format
```json
{
    "message": "string",
    "code": 0
}
```

#### Codes
* 0 - Valid credentials
* 1 - Invalid credentials
* 2 - Malformed request

### GET

Returns a link to this page