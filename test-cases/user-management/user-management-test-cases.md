# User Management — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- An authorized administrator account is available.
- The test environment is accessible.
- Fictional user accounts are available for testing.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-USR-001](#tc-usr-001) | User creation field validation | High | Pass reported |
| [TC-USR-002](#tc-usr-002) | Duplicate email validation | High | Pass reported |
| [TC-USR-003](#tc-usr-003) | Disable and re-enable user | High | Pass reported |

## TC-USR-001

**User Creation Field Validation**

| Field | Details |
| --- | --- |
| Module | User Management |
| Priority | High |
| Test Type | Negative / Functional / Validation |
| Test Data | Fictional user details, invalid email and phone number |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized administrator.
2. Navigate to User Management.
3. Open the Add User form.
4. Leave mandatory fields empty.
5. Enter an invalid email address and phone number independently.
6. Verify the validation messages and form submission behavior.

### Expected Result

- Mandatory fields are validated.
- Invalid email addresses and phone numbers are rejected.
- User creation is prevented when required information is incomplete.

### Actual Result (Historical Audit Observation)

Required-field validation and email/phone format validation were reported as working correctly.

## TC-USR-002

**Duplicate Email Validation**

| Field | Details |
| --- | --- |
| Module | User Management |
| Priority | High |
| Test Type | Negative / Data Integrity |
| Test Data | agent.a@example.com |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Create a synthetic user with a valid email address.
2. Attempt to create another user with the same email address.
3. Open another existing test user.
4. Attempt to update its email address to the already registered email.
5. Verify the validation response.

### Expected Result

- Duplicate email addresses are rejected during creation and editing.
- Existing user information remains unchanged.
- Appropriate validation feedback is displayed.

### Actual Result (Historical Audit Observation)

Duplicate email validation was reported as working correctly during both user creation and editing.

## TC-USR-003

**Disable and Re-enable User**

| Field | Details |
| --- | --- |
| Module | User Management |
| Priority | High |
| Test Type | End-to-End / Regression |
| Test Data | Synthetic User A |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Create a test user with an assigned role and team.
2. Disable the user account.
3. Attempt to log in using the disabled account.
4. Re-enable the user account.
5. Verify login functionality.
6. Verify the existing role and team assignments.

### Expected Result

- Disabled users cannot access the application.
- Re-enabled users regain authorized access.
- Existing role and team assignments remain unchanged.

### Actual Result (Historical Audit Observation)

Account disabling, access restoration and retention of role and team assignments were reported as working correctly.

## Confidentiality

All user information is fictional. Private evidence and internal system details are excluded.
