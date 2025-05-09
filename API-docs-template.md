## 1. Overview

**API Name:** MyAPI  
**Base URL:** `https://api.example.com/v1`  
**Authentication:** Bearer Token  
**Rate Limit:** 100 requests/min  
**Description:** Briefly describe what this API does.

## 2. Authentication

**Method:** Bearer Token  
**Header:** `Authorization: Bearer <your-token>`  
**How to Obtain:** Sign in to your dashboard and generate an API token.

## 3. Endpoints

_Example: Get Balance_

**Endpoint:** `GET /balance`  
**Description:** Retrieves the current balance.

**Headers:**
- `Authorization: Bearer <token>`

**Response:**
```json
{
  "object": "balance",
  "available": [...],
  "pending": [...]
}
```
Errors:

- `401 Unauthorized`: Missing or invalid token

- `500 Internal Server Error`: Unexpected issue on server


#### Example: Create Payment

**Endpoint:** `POST /payments`  
**Description:** Creates a new payment.

**Body Parameters:**
| Name       | Type     | Required | Description         |
|------------|----------|----------|---------------------|
| amount     | integer  | yes      | Amount in cents     |
| currency   | string   | yes      | e.g., `usd`, `czk`  |
| source     | string   | yes      | Payment source ID   |

**Response:**
json
```
{
  "id": "pay_123",
  "status": "succeeded",
  ...
}
```

### 4. **Error Reference**

| Code | Message                  | Meaning                           |
|------|--------------------------|-----------------------------------|
| 400  | Bad Request              | Missing/invalid parameters        |
| 401  | Unauthorized             | Invalid token                     |
| 404  | Not Found                | Resource does not exist           |
| 500  | Internal Server Error    | Something went wrong on our end   |

