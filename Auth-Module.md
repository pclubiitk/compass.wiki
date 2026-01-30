# Authentication System

## Authentication Routes

| Route                     | Method | Description                                
| ------------------------- | ------ | -------------------------------------------
| `/api/auth/login`             | POST   | User login, returns Access & Refresh tokens 
| `/api/auth/signup`            | POST   | User registration
| `/api/auth/logout`            | GET    | User logout, invalidates Refresh token
| `/api/auth/verify`            | GET    | Email verification link processing          |
|  `/api/auth/me`            | GET    |  
| `/api/profile`            | GET    | Get user profile information (protected)   |
| `/api/profile`            | POST   | Update user profile information (protected)|
| `/api/profile/pfp`        | POST   | Upload profile picture (protected)         |
| `/api/profile/oa`         | GET    | OAuth connection (protected)               |


**All Backend routes are protected using the middleware located in `middleware/authenticator.go`**


## **Refresh Token** 


 This system uses a dual token JWT authentication model:

| Token Type             | Purpose                                 | Lifespan  |
| ---------------------- | --------------------------------------- | --------- |
| **Access Token (AT)**  | Used for every protected API request    | 5 minutes |
| **Refresh Token (RT)** | Used only to generate new access tokens | 7 days    |

 This design ensures:
* High security (short-lived access tokens)
* Seamless user experience (automatic session renewal)
* Forced logout when refresh token expires or is invalid

**Access Token Design**

* Authentication for API requests
* Authorization (role & visibility checks for student search)

**Access Token Payload Model**
```
UserID   uuid.UUID `json:"user_id"`
Role     int       `json:"role"`
Verified bool      `json:"verified"`
Visibility bool    `json:"visibility"`
jwt.RegisteredClaims
```

**Refresh Token Design**

* Only used to generate new Access Tokens

**Refresh Token Payload Model**
```
UserID string `json:"user_id"`
jwt.RegisteredClaims
```
* Only userID and standard JWT claims
* No role, verification or visibility data (for security)

**Token Renewal Logic**
Whenever a new Access Token is generated using a Refresh Token:
System fetches latest values from database:
* role
* verified
* visibility

Ensures permission changes take effect instantly.

**Advantages**
* Short-lived Access Tokens prevent long-term token abuse.
* Refresh Token contains minimal data → limits exposure risk.
* Database re-validation prevents stale role/visibility abuse.
* Automatic logout when Refresh Token expires.
* No need for the user to login everytime.

## Search Student Data Verification


## User Roles & Permissions

