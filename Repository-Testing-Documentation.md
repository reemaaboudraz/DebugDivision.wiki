# `EventRepositoryTest`
### Setup
`setUp()` runs before each test.
- Uses `@ExtendWith(MockitoExtension.class)` to mock all Firestore dependencies (`Firestore`, `CollectionReference`, `DocumentReference`, `DocumentSnapshot`, `QuerySnapshot`, and their `ApiFuture` wrappers)
- Initializes a reusable `testEvent` used across the tests

## `saveEvent` tests
| Test | Scenario | Expected |
|---|---|---|
| `testSaveEvent_Success` | Valid event saved to Firestore | Returns generated ID, sets `id` back on the event object, and all Firestore calls are verified |
| `testSaveEvent_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

## `getEventById` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetEventById_Success` | Valid ID, document exists | Returns event with correct `id`, `name`, `location` and `availableTickets`; `toObject` is called |
| `testGetEventById_NotFound` | Document does not exist in Firestore | Returns `null` and `toObject` is never called |
| `testGetEventById_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

## `getAllEvents` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetAllEvents_Success` | Two documents exist in Firestore | Returns list of 2 events with correct `id` and `name` fields |
| `testGetAllEvents_Empty` | No documents in Firestore | Returns empty non-null list |
| `testGetAllEvents_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

## `updateEvent` tests
| Test | Scenario | Expected |
|---|---|---|
| `testUpdateEvent_Success` | Valid event, Firestore `set` succeeds | Completes without error and all Firestore calls are verified |
| `testUpdateEvent_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

## `deleteEvent` tests
| Test | Scenario | Expected |
|---|---|---|
| `testDeleteEvent_Success` | Valid ID, Firestore `delete` succeeds | Completes without error and all Firestore calls are verified |
| `testDeleteEvent_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

# `UserRepositoryTest`
### Setup
`setUp()` runs before each test.
- Uses `@ExtendWith(MockitoExtension.class)` to mock all Firestore dependencies (`Firestore`, `CollectionReference`, `DocumentReference`, `DocumentSnapshot`, `QuerySnapshot`, and their `ApiFuture` wrappers)
- Initializes a reusable `testUser` (customer role) used across the tests

## `saveUser` tests
| Test | Scenario | Expected |
|---|---|---|
| `testSaveUser_Success` | Valid user saved to Firestore | Completes without error and all Firestore calls are verified |
| `testSaveUser_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

## `getUserByUid` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetUserByUid_Success` | Valid UID, document exists | Returns user with correct `uid`, `email` and `name`, and `toObject` is called |
| `testGetUserByUid_NotFound` | Document does not exist in Firestore | Returns `null` and `toObject` is never called |
| `testGetUserByUid_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

## `getUserByEmail` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetUserByEmail_Success` | Valid email, user exists | Returns user with correct `email` and `name`, and `toObject` is called |
| `testGetUserByEmail_NotFound` | No documents match the email query | Returns `null` |
| `testGetUserByEmail_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |
| `testGetUserByEmail_MultipleResults` | Two documents match the same email (this is just a defensive test. Firebase Auth already prevents this) | Returns the first user only |

## `updateUser` tests
| Test | Scenario | Expected |
|---|---|---|
| `testUpdateUser_Success` | Valid user, Firestore `set` succeeds | Completes without error and all Firestore calls are verified |
| `testUpdateUser_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |

## `deleteUser` tests
| Test | Scenario | Expected |
|---|---|---|
| `testDeleteUser_Success` | Valid UID, Firestore `delete` succeeds | Completes without error and all Firestore calls are verified |
| `testDeleteUser_ExecutionException` | Database error triggers `ExecutionException` | `ExecutionException` is thrown |