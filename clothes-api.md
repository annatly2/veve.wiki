# Wardrobe Endpoints

#### Get clothes in closet

GET: `/api/clothes/:closet`

If `:closet` is `all`, then returns all clothes. Otherwise, only returns clothes `WHERE garment.closet = closet`.

Expects: JWT Header with token from `/api/token` or `/api/signup`

```
x-access-token: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE"
```

Success: JSON

```json
{
  "error": false,
  "garments": [
    {
      "id": 1,
      "name": "Hawaiian Shirt",
      "category": "shirts",
      "color": "orange",
      "image": "...base64...",
      "closet": "formal",
      "createdAt": "2017-11-18T20:56:03.136Z",
      "updatedAt": "2017-11-18T20:56:03.136Z",
      "userId": 1
    }
  ]
}
```

Failure: Access denied or JSON

```json
{
  "error": true,
  "errorMsg": "uh oh"
}
```

#### Add garment

POST: `/api/clothes`

Expects: JWT Header with token from `/api/token` or `/api/signup` **AND** JSON

```
x-access-token: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE"
```

```json
{
  "name": "Hawaiian Shirt",
  "category": "shirts",
  "color": "orange",
  "image": "...base64...",
  "closet": "formal"
}
```

Returns: JSON

```json
{
  "id": 1,
  "name": "Hawaiian Shirt",
  "category": "shirts",
  "image": "...base64...",
  "closet": "formal",
  "createdAt": "2017-11-18T20:56:03.136Z",
  "updatedAt": "2017-11-18T20:56:03.136Z",
  "userId": 1
}
```

#### Update garment

PUT: `/api/clothes`

Expects: JWT Header with token from `/api/token` or `/api/signup` **AND** JSON

JSON must have `id` of garment. All other fields are optional.

```
x-access-token: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE"
```

```json
{
  "id": 1,
  "closet": "casual"
}
```

Returns: Access denied or JSON

```json
{
  "error": false
}
```

#### Delete garment

DELETE: `/api/clothes`

Expects: JWT Header with token from `/api/token` or `/api/signup` **AND** JSON

JSON must have `id` of garment.

```
x-access-token: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0QGV4YW1wbGUuY29tIiwiZXhwIjoxNTExMTE1OTIwNjg4fQ.gjVB1Cas4Yp_hMqeQw4fxHUl24VNrTTF9x9U3bVyUsE"
```

```json
{
  "id": 1
}
```

Returns: Access denied or JSON

```json
{
  "error": false
}
```