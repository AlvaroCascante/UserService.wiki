# Application Management Endpoints

Base path: `/api/applications`

## GET /api/applications/page

Get a paginated list of all applications.

**Authorization:** `ROLE_SYSTEM` required

**Query Parameters:**
- `page` (optional): Page number (default: 0)
- `size` (optional): Page size (default: 10)

**Response:**
```json
{
  "data": {
    "content": [
      {
        "id": "623e4567-e89b-12d3-a456-426614174005",
        "name": "MyApp",
        "description": "Application description",
        "isActive": true
      }
    ],
    "page": 0,
    "size": 10,
    "totalElements": 20,
    "totalPages": 2
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions

---

## GET /api/applications/{id}

Get application details by ID.

**Authorization:** `ROLE_SYSTEM` required

**Path Parameters:**
- `id`: Application UUID

**Response:**
```json
{
  "data": {
    "application": {
      "id": "623e4567-e89b-12d3-a456-426614174005",
      "name": "MyApp",
      "description": "Application description",
      "isActive": true,
      "createdAt": "2025-01-01T10:00:00Z"
    }
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Application not found

---

## GET /api/applications/search

Search applications by name.

**Authorization:** `ROLE_SYSTEM` required

**Query Parameters:**
- `name`: Search string
- `page` (optional): Page number (default: 0)
- `size` (optional): Page size (default: 10)

**Response:**
```json
{
  "data": {
    "content": [
      {
        "id": "623e4567-e89b-12d3-a456-426614174005",
        "name":  "MyApp",
        "description": "Application description"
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

## POST /api/applications

Create a new application.

**Authorization:** `ROLE_SYSTEM` required

**Request Body:**
```json
{
  "name": "NewApp",
  "description": "New application description",
  "isActive": true
}
```

**Response:**
```json
{
  "data": {
    "application": {
      "id": "723e4567-e89b-12d3-a456-426614174006",
      "name": "NewApp",
      "description": "New application description",
      "isActive": true,
      "createdAt": "2025-12-26T10:00:00Z"
    }
  }
}
```

**Status Codes:**
- `201 Created`: Application created successfully
- `400 Bad Request`: Invalid input
- `403 Forbidden`: Insufficient permissions

---

## PUT /api/applications/{id}

Update an application. 

**Authorization:** `ROLE_SYSTEM` required

**Path Parameters:**
- `id`: Application UUID

**Request Body:**
```json
{
  "name": "UpdatedApp",
  "description": "Updated description",
  "isActive": false
}
```

**Status Codes:**
- `200 OK`: Application updated successfully
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Application not found