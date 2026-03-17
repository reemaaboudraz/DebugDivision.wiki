# Controllers

## `AuthControllerTest`
### Setup
`setUp()` runs before each test.
- Builds `MockMvc` with full Spring security context
- Initializes a reusable `testUser` (customer role) and `registerRequest` that are used across the tests

### Register (email) endpoint tests `POST /api/auth/register`
| Test | Scenario | Expected |
|---|---|---|
| `testRegister_Success` | Valid registration request | `201 Created` with `uid`, `email`, `name` and `customerToken` |
| `testRegister_FirebaseAuthException` | Duplicate email triggers `FirebaseAuthException` | `400 Bad Request` "Registration failed" and `generateCustomToken` is never called |
| `testRegister_ExecutionException` | Database error triggers `ExecutionException` | `500 Internal Server Error` "Server error" |
| `testRegister_InterruptedException` | Thread interrupted during registration | `500 Internal Server Error` |
| `testRegister_InvalidContentType` | Request sent as `TEXT_PLAIN` instead of JSON | `415 Unsupported Media Type` and `registerUser` is never called |

### Register (phone) endpoint tests `POST /api/auth/register-phone`
| Test | Scenario | Expected |
|---|---|---|
| `testRegisterPhone_Success` | Valid token and request body | `201 Created` with correct `uid` and `name` |
| `testRegisterPhone_invalidToken` | `FirebaseAuthException` with `UNAUTHENTICATED` | `401 Unauthorized` and `registerUserPhone` is never called |
| `testRegisterPhone_missingToken` | No `Authorization` header | `401 Unauthorized` |
| `testRegisterPhone_InvalidContentType` | Request sent as `TEXT_PLAIN` | `415 Unsupported Media Type` and neither `verifyIdToken` nor `registerUserPhone` are called |

### Get profile endpoint tests `GET /api/auth/profile`
| Test | Scenario | Expected |
|---|---|---|
| `testGetProfile_Success` | Valid token and existing user | `200 OK` with `uid`, `email`, `name` and `role` |
| `testGetProfile_UserNotFound` | Token valid but user doesn't exist in Firestore | `404 Not Found` "User not found" |
| `testGetProfile_invalidToken` | Token doesn't match UID | `403 Forbidden` |
| `testGetProfile_ExecutionException` | Database error after token verification | `500 Internal Server Error` |
| `testGetProfile_MissingUidParameter` | No `uid` query param | `400 Bad Request` and `getUserByUid` is never called |
| `testGetProfile_MissingToken` | No `Authorization` header | `401 Unauthorized` and `verifyUidWithToken` is never called |

### Update profile endpoint tests `PUT /api/auth/profile`
| Test | Scenario | Expected |
|---|---|---|
| `testUpdateProfile_Success` | Valid `name` and `phoneNumber` update | `200 OK` with updated fields |
| `testUpdateProfile_UserNotFound` | User doesn't exist in Firestore | `404 Not Found` "User not found" |
| `testUpdateProfile_FirebaseAuthException` | Firebase rejects the update | `400 Bad Request` "Update failed" |
| `testUpdateProfile_ExecutionException` | Database error during update | `500 Internal Server Error` |
| `testUpdateProfile_NullValues` | Empty map sent (no fields to update) | `200 OK` and service called with `null, null` |
| `testUpdateProfile_EmptyRequestBody` | `{}` body sent | `200 OK` and service called with `null, null` confirming that missing fields are handled correctly |

### Delete profile endpoint tests `DELETE /api/auth/profile`
| Test | Scenario | Expected |
|---|---|---|
| `testDeleteProfile_Success` | Valid `uid`, user exists | `200 OK` "User deleted successfully" |
| `testDeleteProfile_FirebaseAuthException` | Firebase can't find user to delete | `400 Bad Request` "Delete failed" |
| `testDeleteProfile_ExecutionException` | Database error during deletion | `500 Internal Server Error` |
| `testDeleteProfile_MissingUidParameter` | No `uid` query param | `400 Bad Request` and `deleteUser` is never called |

### Get user by email endpoint tests `GET /api/auth/user/email`
| Test | Scenario | Expected |
|---|---|---|
| `testGetUserByEmail_Success` | Valid email, user exists | `200 OK` with correct user fields |
| `testGetUserByEmail_UserNotFound` | Email not in Firestore | `404 Not Found` |
| `testGetUserByEmail_ExecutionException` | Database error | `500 Internal Server Error` |
| `testGetUserByEmail_MissingEmailParameter` | No `email` query param | `400 Bad Request` and `getUserByEmail` is never called |
| `testGetUserByEmail_InvalidEmailFormat` | Non-email string passed as param | `404 Not Found` Controller passes it through and service returns `null` |

### Health check endpoint tests `GET /api/auth/health`
| Test | Scenario | Expected |
|---|---|---|
| `testHealth_Success` | Health check request | `200 OK` "Authentication service is running" and no service methods are called |