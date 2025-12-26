# Phone Management Endpoints

Base path: `/api/persons`

## POST /api/persons/{idPerson}/phone

Add a phone number to a person.

**Authorization:** User must have access to the person

**Path Parameters:**
- `idPerson`: Person UUID

**Request Body:**
```json
{
  "phoneNumber": "+1234567890",
  "phoneType": "MOBILE"
}
```

**Response:**
```json
{
  "id": "323e4567-e89b-12d3-a456-426614174002",
  "phoneNumber": "+1234567890",
  "phoneType": "MOBILE",
  "createdAt": "2025-12-26T10:00:00Z"
}
```

**Status Codes:**
- `200 OK`: Phone added successfully
- `400 Bad Request`: Invalid input
- `403 Forbidden`: Access denied
- `404 Not Found`: Person not found

---

## PUT /api/persons/phone/{idPhone}

Update a phone number. 

**Authorization:** User must have access to the phone

**Path Parameters:**
- `idPhone`: Phone UUID

**Request Body:**
```json
{
  "phoneNumber": "+1234567890",
  "phoneType": "HOME"
}
```

**Response:**
```json
{
  "id": "323e4567-e89b-12d3-a456-426614174002",
  "phoneNumber": "+1234567890",
  "phoneType": "HOME",
  "updatedAt": "2025-12-26T10:00:00Z"
}
```

**Status Codes:**
- `200 OK`: Phone updated successfully
- `403 Forbidden`: Access denied
- `404 Not Found`: Phone not found

---

## DELETE /api/persons/phone/{idPhone}

Delete a phone number.

**Authorization:** User must have access to the phone

**Path Parameters:**
- `idPhone`: Phone UUID

**Response:** `204 No Content`

**Status Codes:**
- `204 No Content`: Phone deleted successfully
- `403 Forbidden`: Access denied
- `404 Not Found`: Phone not found