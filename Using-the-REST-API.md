This app 3 endpoints.

### GET /health
**Body**: none.

**Response**:
```
{
  "status": "healthy"
}
```

### POST /encrypt
**Body**:
```
{
  "plain_text": "http://foo.com",
  "key": "bar"
}
```
plain_text should be a valid URL starting with `http://` or `https://`

**Response**:
```
{
  "status": "Ok",
  "data": {
    "id": "29b77046-2643-4abe-9295-86ccf537a6fd"
  }
}
```
The above `id` is then used for sharing links.

### GET /decrypt/{{id}}/{{key}}
**Body**: none.

**Response**: 307 http status code and a redirect to the original URL.