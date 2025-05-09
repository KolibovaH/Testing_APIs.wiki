## 1. Overview

**API Name:** Public API Testing

**Base URL:** 
- `https://jsonplaceholder.typicode.com`    
- `https://httpbin.org` 
 
**Authentication:** Not Required / No Authentication

**Rate Limit:** Depends on the API provider

**Description:** Sample API calls to test GET and POST, and parameter usage using free public APIs.

## 2. Authentication

**Method:** None

**Header:** None

**How to Obtain:** Public API without authentication.

## 3. Endpoints

**Get Post (JSONPlaceholder)**

**Endpoint:** `GET /posts/1`

**Full URL:** `GET https://jsonplaceholder.typicode.com/posts/1`
 
**Description:** Retrieves a single post with ID `1`.

**Headers:**
- none

**Response:** (json)
```
{
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
}
```
Errors:

- `404 Not Found`: Requested resource could not be found.

**Post Data Echo (httpbin)**

**Endpoint:** `POST /post`

**Full URL:** `POST https://httpbin.org/post`
 
**Description:** Accepts POSTed JSON and echoes it back for testing.

**Headers:**
- `Content-Type: application/json`

**Body:** (json)
```
{
  "name": "Test User",
  "email": "test@example.com"
}
```

**Response:** (json)
```
{
  "json": {
    "name": "Test User",
    "email": "test@example.com"
  },
  "url": "https://httpbin.org/post",
  "headers": {
    "Content-Type": "application/json",
    ...
  },
  "origin": "xxx.xxx.xxx.xxx"
}
```


### 4. **Error Reference**

| Code | Message               | Meaning                         |
|------|---------------------  |---------------------------------|
| 400  | Bad Request           | Malformed input or query.       |
| 404  | Not Found             | Resource doesn't exist.         |
| 500  | Internal Server Error | Unexpected server issue.        |
