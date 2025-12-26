# Authentication Endpoints

Base path: `/api/auth`

## POST /api/auth/login

Authenticate a user and obtain access and refresh tokens.

**Authorization:** Basic Authentication required

**Headers:**
- `APP-NAME`: Application name (required)
- `Authorization`: Basic authentication credentials

**Response:**
```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.. .",
  "refreshToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.. .",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

**Status Codes:**
- `200 OK`: Authentication successful
- `401 Unauthorized`: Invalid credentials

---

## POST /api/auth/refresh

Refresh an expired access token using a refresh token.

**Request Body:**
```json
{
  "refreshToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response:**
```json
{
  "accessToken":  "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken":  "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType":  "Bearer",
  "expiresIn": 3600
}
```

**Status Codes:**
- `200 OK`: Token refreshed successfully
- `401 Unauthorized`: Invalid refresh token

---

## POST /api/auth/forgot-password

Initiate password recovery for a user.

**Request Body:**
```json
{
  "username": "johndoe"
}
```

**Response:** `204 No Content`

**Status Codes:**
- `204 No Content`: Recovery email sent
- `404 Not Found`: User not found

---

## POST /api/auth/reset

Reset a user's password (Admin only).

**Authorization:** `ROLE_ADMIN` required

**Request Body:**
```json
{
  "username": "johndoe"
}
```

**Response:** `204 No Content`

**Status Codes:**
- `204 No Content`: User reset successfully
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: User not found