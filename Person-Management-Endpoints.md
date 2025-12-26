# Person Management Endpoints

Base path:  `/api/persons`

## GET /api/persons/page

Get a paginated list of all persons. 

**Authorization:** `ROLE_ADMIN` required

**Query Parameters:**
- `page` (optional): Page number (default: 0)
- `size` (optional): Page size (default: 10)

**Response:**
```json
{
  "data": {
    "content": [
      {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "firstName": "John",
        "lastName": "Doe",
        "idNumber": "1234567890",
        "isActive": true
      }
    ],
    "page": 0,
    "size": 10,
    "totalElements": 50,
    "totalPages": 5
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions

---

## GET /api/persons/status/{status}

Get persons by active status.

**Authorization:** `ROLE_ADMIN` required

**Path Parameters:**
- `status`: Boolean (true/false)

**Response:**
```json
{
  "data": [
    {
      "id":  "123e4567-e89b-12d3-a456-426614174000",
      "firstName": "John",
      "lastName": "Doe",
      "isActive": true
    }
  ]
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Insufficient permissions

---

## GET /api/persons/{id}

Get person details by ID.

**Authorization:** User must have access to the person

**Path Parameters:**
- `id`: Person UUID

**Response:**
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "firstName": "John",
    "lastName": "Doe",
    "idNumber": "1234567890",
    "email": "john@example.com",
    "isActive": true,
    "phones": [],
    "addresses": [],
    "profiles": []
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Access denied
- `404 Not Found`: Person not found

---

## GET /api/persons/idNumber/{idNumber}

Get person by identification number.

**Authorization:** User must have access to the person

**Path Parameters:**
- `idNumber`: Identification number string

**Response:**
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "firstName": "John",
    "lastName": "Doe",
    "idNumber": "1234567890"
  }
}
```

**Status Codes:**
- `200 OK`: Success
- `403 Forbidden`: Access denied
- `404 Not Found`: Person not found

---

## PUT /api/persons/{id}

Update person information.

**Authorization:** User must have access to the person

**Path Parameters:**
- `id`: Person UUID

**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "newemail@example.com"
}
```

**Response:**
```json
{
  "data": {
    "id":  "123e4567-e89b-12d3-a456-426614174000",
    "firstName": "John",
    "lastName": "Doe",
    "email": "newemail@example. com",
    "updatedAt": "2025-12-26T10:00:00Z"
  }
}
```

**Status Codes:**
- `200 OK`: Person updated successfully
- `403 Forbidden`: Access denied
- `404 Not Found`: Person not found