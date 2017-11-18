# Account Management Endpoints

#### Create Account

POST: `/api/signup`

Expects: JSON

```json
{
  "email": "test@example.com",
  "password": "test123",
  "username": "Jane Doe"
}
```

Success: JSON

```json
{
  "error": false,
  "session": {
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1NzcwNzM3fQ.N6pGbRL6olMSj-mx96KnGYJwS9fmTS5kMlorgadvFV8",
    "expires": 1511115770737
  }
}
```

Save `response.session.token` in localStorage for use later.

Failure: JSON

```json
{
  "error": true,
  "errorMsg": "email already registered"
}
```

#### Get Token (ie for login after initial token expires)

GET: `/api/token`

Expects: Basic Authentication Header

```
Username: "test@example.com"
Password: "test123"
```

Success: JSON

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE",
  "expires": 1511115920688
}
```

Save `response.token` in localStorage for use later.

Failure: Access denied

#### Get Username (for display)

GET: `/api/username`

Expects: JWT Header with token from `/api/token` or `/api/signup`

```
x-access-token: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE"
```

Success: JSON

```json
{
  "error": false,
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6IkphbmUgRG9lIn0.00m9_lh8X31Rzoay7L5p7ko1q2lKZzYVjsWSeCQjxkM"
}
```

```javascript
var parts = response.token.split(".");
var payload = atob(parts[1]);
var json = JSON.parse(payload);
var username = payload.username;
```

Failure: Access denied

#### Update Account

PUT: `/api/account`

Expects: JWT Header with token from `/api/token` or `/api/signup` **AND** JSON

```
x-access-token: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE"
```

```json
{
  "email": "test2@example.com",
  "password": "abc_xyz",
  "username": "John Doe"
}
```

Success: JSON

```json
{
  "error": false
}
```

Failure: JSON

```json
{
  "error": true,
  "errorMsg": "uh oh"
}
```

#### Delete Account

DELETE: `/api/account`

Expects: JWT Header with token from `/api/token` or `/api/signup` **AND** JSON

```
x-access-token: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE"
```

```json
{
  "username": "John Doe"
}
```

Success: JSON

```json
{
  "error": false
}
```

Failure: Access denied