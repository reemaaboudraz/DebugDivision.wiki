# `AuthServiceTest`
## Setup
`setUp()` runs before each test.
- Uses `@ExtendWith(MockitoExtension.class)` to mock `UserRepository` and `FirebaseAuth`
- Uses `MockedStatic<FirebaseAuth>` within tests to mock the static `FirebaseAuth.getInstance()` call
- Initializes a reusable `testUser` (customr role) and `mockUserRecord` used across the tests

## `registerUser` tests
| Test | Scenario | Expected |
|---|---|---|
| `testRegisterUser_Success` | Valid registration request | Returns user with correct `uid`, `email`, `name`, `role` and `emailVerified=false`, and `createUser` and `saveUser` are called |
| `testRegisterUser_DuplicateEmail` | `FirebaseAuthException` thrown for duplicate email | `FirebaseAuthException` is thrown. `createUser` is called but `saveUser` is never called |
| `testRegisterUser_RepositoryFailure` | Firebase user created but Firestore `saveUser` throws `ExecutionException` | `ExecutionException` is thrown. Both `createUser` and `saveUser` are called |

## `generateCustomToken` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGenerateCustomToken_Success` | Valid UID | Returns expected token string and `createCustomToken` is called |

## `getUserByUid` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetUserByUid_Success` | Valid UID, user exists | Returns user with correct `uid` and `email` |
| `testGetUserByUid_NotFound` | UID not in Firestore | Returns `null` |

## `getUserByEmail` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetUserByEmail_Success` | Valid email, user exists | Returns user with correct `email` and `name` |
| `testGetUserByEmail_NotFound` | Email not in Firestore | Returns `null` |

## `updateUserProfile` tests
| Test | Scenario | Expected |
|---|---|---|
| `testUpdateUserProfile_Success` | Valid UID with new `name` and `phoneNumber` | Returns updated user with new values, and `updateUser` in Firebase Auth and Firestore are both called |
| `testUpdateUserProfile_UserNotFound` | User not found in Firestore after Firebase Auth update | Returns `null` and Firestore `updateUser` is never called |
| `testUpdateUserProfile_WithNullValues` | `null` passed for both `name` and `phoneNumber` | Original values are preserved and not overwritten |

## `deleteUser` tests
| Test | Scenario | Expected |
|---|---|---|
| `testDeleteUser_Success` | Valid UID, both Firebase Auth and Firestore deletions succeed | Completes without error; both `deleteUser` calls are verified |
| `testDeleteUser_FirebaseAuthException` | Firebase Auth throws `FirebaseAuthException` | `FirebaseAuthException` is thrown and Firestore `deleteUser` is never called |
| `testDeleteUser_RepositoryFailure` | Firebase Auth deletion succeeds but Firestore throws `ExecutionException` | `ExecutionException` is thrown, and Firebase `deleteUser` is called but Firestore deletion fails |

# `EventServiceTest`
## Setup
`setUp()` runs before each test.
- Uses `@ExtendWith(MockitoExtension.class)` to mock `EventRepository`
- Initializes a reusable `testEvent` with all fields populated and a `validRequest` built with `buildValidRequest()` used across the tests

## `createEvent` tests
| Test | Scenario | Expected |
|---|---|---|
| `testCreateEvent_Success` | Valid request | Returns generated event ID and `saveEvent` is called |
| `testCreateEvent_SetsFieldsCorrectly` | Valid request with all fields | All fields on the saved event match the request values using `ArgumentCaptor` |
| `testCreateEvent_TrimsAndLowercasesFields` | Fields with leading/trailing whitespace and a mix of lower and upper case | All string fields are trimmed and category is lowercased |
| `testCreateEvent_NullRequest` | `null` request body | `IllegalArgumentException` is thrown and `saveEvent` is never called |
| `testCreateEvent_NullName` | `null` name | `IllegalArgumentException` is thrown and `saveEvent` is never called |
| `testCreateEvent_EmptyName` | Whitespace only name | `IllegalArgumentException` is thrown and `saveEvent` is never called |
| `testCreateEvent_NegativeTickets` | Negative `availableTickets` | `IllegalArgumentException` is thrown and `saveEvent` is never called |
| `testCreateEvent_ZeroTicketsAllowed` | `availableTickets` set to 0 | Returns event ID (zero tickets is accepted) |
| `testCreateEvent_InvalidDate` | `eventDateMillis` set to 0 | `IllegalArgumentException` is thrown and `saveEvent` is never called |
| `testCreateEvent_NullCategory_Throws` | `null` category | `IllegalArgumentException` "category is required." and `saveEvent` is never called |
| `testCreateEvent_BlankCategory_Throws` | Whitespace only category | `IllegalArgumentException` "category is required." and `saveEvent` is never called |
| `testCreateEvent_NullLocation_DefaultsToEmpty` | `null` location | Saved event has `location` set to `""` |
| `testCreateEvent_NullOrganizerId_DefaultsToEmpty` | `null` organizerId | Saved event has `organizerId` set to `""` |
| `testCreateEvent_NewFieldsDefaultToEmptyWhenNull` | `null` for all optional fields (`artist`, `organization`, `city`, `country`, `overview`, `venue`, `imageUrl`, `buyTicketsUrl`) | All optional fields default to `""` on the saved event |
| `testCreateEvent_RepositoryFailure` | Firestore throws `ExecutionException` | `ExecutionException` is thrown and `saveEvent` is called |

## `getEventById` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetEventById_Success` | Valid ID, event exists | Returns event with correct `id` and `name` |
| `testGetEventById_NotFound` | ID not found in Firestore | Returns `null` |
| `testGetEventById_RepositoryFailure` | Firestore throws `ExecutionException` | `ExecutionException` is thrown |

## `getAllEvents` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetAllEvents_Success` | Two events exist in Firestore | Returns list of 2 events with correct IDs |
| `testGetAllEvents_Empty` | No events in Firestore | Returns empty non-null list |
| `testGetAllEvents_RepositoryFailure` | Firestore throws `ExecutionException` | `ExecutionException` is thrown |

## `deleteEvent` tests
| Test | Scenario | Expected |
|---|---|---|
| `testDeleteEvent_Success` | Valid ID | Completes without error and `deleteEvent` is called |
| `testDeleteEvent_RepositoryFailure` | Firestore throws `ExecutionException` | `ExecutionException` is thrown |

## `updateEvent` tests
| Test | Scenario | Expected |
|---|---|---|
| `testUpdateEvent_Success` | Valid ID and request | Completes without error; `getEventById` and `updateEvent` are both called |
| `testUpdateEvent_UpdatesFieldsCorrectly` | Valid request with all updated fields | All fields on the updated event match the new request values using `argThat` |
| `testUpdateEvent_EventNotFound` | ID not found in Firestore | `IllegalArgumentException` "Event not found." and `updateEvent` is never called |
| `testUpdateEvent_NullNewFieldsDefaultToEmpty` | `null` for all optional fields on update | All optional fields default to `""` on the updated event |
| `testUpdateEvent_RepositoryFailureOnFetch` | Firestore throws `ExecutionException` on `getEventById` | `ExecutionException` is thrown and `updateEvent` is never called |
| `testUpdateEvent_RepositoryFailureOnSave` | Firestore throws `ExecutionException` on `updateEvent` | `ExecutionException` is thrown, and both `getEventById` and `updateEvent` are called |

# `ReservationServiceTest`
## Setup
`setUp()` runs before each test.
- Uses `@ExtendWith(MockitoExtension.class)` to mock `ReservationRepository`
- Initializes a reusable `testReservation` and `validRequest` used across the tests

## `createReservation` tests
| Test | Scenario | Expected |
|---|---|---|
| `testCreateReservation_Success` | Valid request | Returns reservation with `CONFIRMED` status and `createReservationAtomically` is called |
| `testCreateReservation_PassesCorrectArgsToRepository` | Valid request | `createReservationAtomically` is called with exact `eventId`, `numberOfTickets`, `userName` and `userEmail` values |
| `testCreateReservation_TrimsNameAndEmail` | `userName` and `userEmail` with leading/trailing whitespace | Both fields are trimmed before being passed to the repository |
| `testCreateReservation_NullEventId_Throws` | `null` `eventId` | `IllegalArgumentException` "eventId is required." and repository is never called |
| `testCreateReservation_BlankEventId_Throws` | Whitespace only `eventId` | `IllegalArgumentException` is thrown and repository is never called |
| `testCreateReservation_NullUserName_Throws` | `null` `userName` | `IllegalArgumentException` "userName is required." and repository is never called |
| `testCreateReservation_BlankUserName_Throws` | Whitespace only `userName` | `IllegalArgumentException` is thrown and repository is never called |
| `testCreateReservation_NullUserEmail_Throws` | `null` `userEmail` | `IllegalArgumentException` "userEmail is required." and repository is never called |
| `testCreateReservation_BlankUserEmail_Throws` | Whitespace only `userEmail` | `IllegalArgumentException` is thrown and repository is never called |
| `testCreateReservation_ZeroTickets_Throws` | `numberOfTickets` set to 0 | `IllegalArgumentException` "numberOfTickets must be at least 1." and repository is never called |
| `testCreateReservation_NegativeTickets_Throws` | Negative `numberOfTickets` | `IllegalArgumentException` is thrown and repository is never called |
| `testCreateReservation_EventNotFound_Throws` | Repository throws `ExecutionException` wrapping `IllegalArgumentException` "Event not found." | `IllegalArgumentException` is unwrapped and rethrown with message "Event not found." |
| `testCreateReservation_NotEnoughTickets_Throws` | Repository throws `ExecutionException` wrapping `IllegalArgumentException` "Not enough tickets available." | `IllegalArgumentException` is unwrapped and rethrown with message "Not enough tickets available." |
| `testCreateReservation_FirestoreFailure_Rethrows` | Repository throws `ExecutionException` wrapping a non-`IllegalArgumentException` | `ExecutionException` is rethrown as-is |

## `getReservationById` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetReservationById_Success` | Valid ID, reservation exists | Returns reservation with correct `id` |
| `testGetReservationById_NotFound` | ID not found in Firestore | Returns `null` |
| `testGetReservationById_RepositoryFailure` | Firestore throws `ExecutionException` | `ExecutionException` is thrown |

## `getReservationsByEventId` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetReservationsByEventId_Success` | Two reservations exist for the event | Returns list of 2 reservations |
| `testGetReservationsByEventId_Empty` | No reservations for the event | Returns empty non-null list |

## `getReservationsByUserEmail` tests
| Test | Scenario | Expected |
|---|---|---|
| `testGetReservationsByUserEmail_Success` | One reservation exists for the user | Returns list of 1 reservation |
| `testGetReservationsByUserEmail_Empty` | No reservations for the user | Returns empty non-null list |

