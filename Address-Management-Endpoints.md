# Address Management Endpoints

Base path: `/api/persons`

## POST /api/persons/{idPerson}/address

Add an address to a person. 

**Authorization:** User must have access to the person

**Path Parameters:**
- `idPerson`: Person UUID

**Request Body:**
```json
{
  "street": "123 Main St",
  "city": "Springfield",
  "state": "IL",
  "zipCode": "62701",
  "country": "USA",
  "addressType": "HOME"
}
```

**Response:**
```json
{
  "id": "423e4567-e89b-12d3-a456-426614174003",
  "street": "123 Main St",
  "city": "Springfield",
  "state": "IL",
  "zipCode": "62701",
  "country": "USA",
  "addressType": "HOME",
  "createdAt": "2025-12-26T10:00:00Z"
}
```

**Status Codes:**
- `200 OK`: Address added successfully
- `400 Bad Request`: Invalid input
- `403 Forbidden`: Access denied
- `404 Not Found`: Person not found

---

## PUT /api/persons/address/{idAddress}

Update an address. 

**Authorization:** User must have access to the address

**Path Parameters:**
- `idAddress`: Address UUID

**Request Body:**
```json
{
  "street": "456 Oak Ave",
  "city": "Springfield",
  "state": "IL",
  "zipCode": "62702"
}
```

**Response:**
```json
{
  "id": "423e4567-e89b-12d3-a456-426614174003",
  "street": "456 Oak Ave",
  "city":  "Springfield",
  "state":  "IL",
  "zipCode": "62702",
  "updatedAt": "2025-12-26T10:00:00Z"
}
```

**Status Codes:**
- `200 OK`: Address updated successfully
- `403 Forbidden`: Access denied
- `404 Not Found`: Address not found

---

## DELETE /api/persons/address/{idAddress}

Delete an address.

**Authorization:** User must have access to the address

**Path Parameters:**
- `idAddress`: Address UUID

**Response:** `204 No Content`

**Status Codes:**
- `204 No Content`: Address deleted successfully
- `403 Forbidden`: Access denied
- `404 Not Found`: Address not found