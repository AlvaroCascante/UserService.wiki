# Profile Management Endpoints

Base path: `/api/persons`

## POST /api/persons/{idPerson}/profile

Add a profile to a person.

**Authorization:** User must have access to the person

**Path Parameters:**
- `idPerson`: Person UUID

**Request Body:**
```json
{
  "bio": "Software engineer with 5 years of experience",
  "website": "https://johndoe.com",
  "socialMedia": {
    "twitter": "@johndoe",
    "linkedin": "johndoe"
  }
}
```

**Response:**
```json
{
  "id": "523e4567-e89b-12d3-a456-426614174004",
  "bio": "Software engineer with 5 years of experience",
  "website": "https://johndoe.com",
  "socialMedia": {
    "twitter": "@johndoe",
    "linkedin": "johndoe"
  },
  "createdAt": "2025-12-26T10:00:00Z"
}
```

**Status Codes:**
- `200 OK`: Profile added successfully
- `403 Forbidden`: Access denied
- `404 Not Found`: Person not found

---

## PUT /api/persons/profile/{idProfile}

Update a profile.

**Authorization:** User must have access to the profile

**Path Parameters:**
- `idProfile`: Profile UUID

**Request Body:**
```json
{
  "bio": "Updated bio",
  "website": "https://newwebsite.com"
}
```

**Response:**
```json
{
  "id": "523e4567-e89b-12d3-a456-426614174004",
  "bio": "Updated bio",
  "website": "https://newwebsite.com",
  "updatedAt": "2025-12-26T10:00:00Z"
}
```

**Status Codes:**
- `200 OK`: Profile updated successfully
- `403 Forbidden`: Access denied
- `404 Not Found`: Profile not found