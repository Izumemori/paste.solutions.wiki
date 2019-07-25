## API

### POST /api/new

Ratelimit: 1/5

#### Request

```json
{
	"snippet": "<the paste>",
	"language": "<the language of the paste>"
}
```

#### Response

```json
{
	"id": "<id of the saved snippet>",
	"language": "<id of the saved snippet>"
}
```

### GET /api/snippet/{id}

Ratelimit: 1/1

#### Response

```json
{
  "id": "MmdCjag01",
  "language": "nginx",
  "snippet": "proxy_cache_path  /data/nginx/cache  levels=1:2 ..."
}
```

### Error

#### Example Response

```json
{
	"error": "Content too long.",
	"error_code": "1000"
}
```