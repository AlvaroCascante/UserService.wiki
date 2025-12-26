# JWKS Endpoint

JSON Web Key Set (JWKS) endpoint for public key discovery.

## GET /.well-known/jwks. json

Get the public keys used for JWT signature verification.

**Authorization:** None (Public endpoint)

**Response:**
```json
{
  "keys": [
    {
      "kty": "RSA",
      "e": "AQAB",
      "use": "sig",
      "kid": "key-id-1",
      "alg": "RS256",
      "n": "0vx7agoebGcQSuuPiLJXZptN9nndrQmbXEps2aiAFbWhM78LhWx..."
    }
  ]
}
```

**Status Codes:**
- `200 OK`: Success

**Usage:**

This endpoint is used by clients and resource servers to retrieve the public keys necessary to verify the signatures of JWT tokens issued by this service.  The keys are returned in JSON Web Key (JWK) format according to RFC 7517.

Clients should cache these keys and refresh them periodically or when encountering a JWT with an unknown `kid` (key ID).