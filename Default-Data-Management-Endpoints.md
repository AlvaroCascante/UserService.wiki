# Default Data Management Endpoints

Base path: `/api/default-data`

## GET /api/default-data/page

Get a paginated list of default data.

**Authorization:** `ROLE_SYSTEM` required

**Query Parameters:**
- `page` (optional): Page number (default:  0)
- `size` (optional): Page size (default:  10)

**Response:**
```json
{
  "data": {
    "content": [
      {
        "id":  "823e4567-e89b-12d3-a456-426614174007",
        "dataCategory": "COUNTRY",
        "dataKey": "US",
        "dataValue": "United States"
      }
    ],
    "page": 0,
    "size": 10
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions

---

## GET /api/default-data/{id}

Get default data by ID.

**Authorization:** `ROLE_SYSTEM` required

**Path Parameters:**
- `id`: DefaultData UUID

**Response:**
```json
{
  "data":  {
    "id": "823e4567-e89b-12d3-a456-426614174007",
    "dataCategory": "COUNTRY",
    "dataKey": "US",
    "dataValue": "United States"
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Data not found

---

## GET /api/default-data/page/category/{category}

Get default data by category with pagination.

**Authorization:** `ROLE_SYSTEM` required

**Path Parameters:**
- `category`: Category string

**Query Parameters:**
- `page` (optional): Page number (default: 0)
- `size` (optional): Page size (default: 10)

**Response:**
```json
{
  "data": {
    "content": [
      {
        "id": "823e4567-e89b-12d3-a456-426614174007",
        "dataCategory": "COUNTRY",
        "dataKey":  "US",
        "dataValue": "United States"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions

---

## POST /api/default-data

Create new default data.

**Authorization:** `ROLE_SYSTEM` required

**Request Body:**
```json
{
  "dataCategory": "COUNTRY",
  "dataKey": "CA",
  "dataValue": "Canada"
}
```

**Response:**
```json
{
  "data": {
    "id": "923e4567-e89b-12d3-a456-426614174008",
    "dataCategory": "COUNTRY",
    "dataKey": "CA",
    "dataValue": "Canada",
    "createdAt": "2025-12-26T10:00:00Z"
  }
}
```

**Status Codes:**
- `201 Created`: Data created successfully
- `400 Bad Request`: Invalid input
- `403 Forbidden`: Insufficient permissions

---

## PUT /api/default-data/{id}

Update default data.

**Authorization:** `ROLE_SYSTEM` required

**Path Parameters:**
- `id`: DefaultData UUID

**Request Body:**
```json
{
  "dataValue": "Updated Value"
}
```

**Status Codes:**
- `200 OK`: Data updated successfully
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Data not found