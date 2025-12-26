# User Management Endpoints

Base path:  `/api/users`

## GET /api/users/page

Get a paginated list of all users.

**Authorization:** `ROLE_ADMIN` required

**Query Parameters:**
- `page` (optional): Page number (default:  0)
- `size` (optional): Page size (default:  10)

**Response:**
```json
{
  "data": {
    "content": [
      {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "username":  "johndoe",
        "email":  "john@example.com",
        "isActive": true,
        "createdAt": "2025-01-01T10:00:00Z"
      }
    ],
    "page": 0,
    "size": 10,
    "totalElements": 100,
    "totalPages": 10
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions

---

## GET /api/users/{id}

Get user details by ID.

**Authorization:** User must have access to their own ID or be an admin

**Path Parameters:**
- `id`: User UUID

**Response:**
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "email": "john@example.com",
    "isActive": true,
    "person": {
      "id": "223e4567-e89b-12d3-a456-426614174001",
      "firstName": "John",
      "lastName": "Doe"
    },
    "createdAt": "2025-01-01T10:00:00Z",
    "updatedAt": "2025-01-15T14:30:00Z"
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Access denied
- `404 Not Found`: User not found

---

## GET /api/users/{idUser}/{idApplication}

Get user details including application-specific roles.

**Authorization:** User must have access to their own ID

**Path Parameters:**
- `idUser`: User UUID
- `idApplication`: Application UUID

**Response:**
```json
{
  "data": {
    "user": { },
    "roles": ["ADMIN", "USER"]
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Access denied
- `404 Not Found`: User or application not found

---

## GET /api/users/username/{username}

Get user by username.

**Authorization:** `ROLE_ADMIN` required

**Path Parameters:**
- `username`: Username string

**Response:**
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "email": "john@example.com"
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: User not found

---

## PUT /api/users/{id}

Update user information.

**Authorization:** `ROLE_ADMIN` required

**Path Parameters:**
- `id`: User UUID

**Request Body:**
```json
{
  "email": "newemail@example.com",
  "isActive": true
}
```

**Response:**
```json
{
  "data": {
    "id":  "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "email": "newemail@example.com",
    "isActive": true,
    "updatedAt": "2025-12-26T10:00:00Z"
  }
}
```

**Status Codes:**
- `200 OK`: User updated successfully
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: User not found