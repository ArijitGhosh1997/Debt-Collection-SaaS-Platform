# Account Onboarding — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- An authorized administrator account is available.
- Synthetic organization and contact information are available.
- An isolated test mailbox is configured for invitation testing.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-ONB-001](#tc-onb-001) | Required registration fields and input validation | High | Pass reported |
| [TC-ONB-002](#tc-onb-002) | Account invitation, registration and activation | High | Pass reported |

## TC-ONB-001

**Required Registration Fields and Input Validation**

| Field | Details |
| --- | --- |
| Module | Account Onboarding |
| Priority | High |
| Test Type | Functional / Negative / Validation |
| Test Data | Synthetic Organization A, admin@example.com |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized administrator.
2. Navigate to the account onboarding section.
3. Open the account invitation form.
4. Attempt to submit the form with mandatory fields left empty.
5. Enter an invalid email address.
6. Enter an invalid phone number.
7. Verify the validation feedback for each invalid input.
8. Enter valid synthetic registration information.
9. Verify that the completed form is eligible for submission.

### Expected Result

- Mandatory fields are validated correctly.
- Invalid email addresses and phone numbers are rejected.
- Incomplete or invalid registration information prevents submission.
- Appropriate validation feedback is displayed.
- Valid registration information is accepted.

### Actual Result (Historical Audit Observation)

Mandatory-field validation, email validation and phone number validation were reported as working correctly during account onboarding.

## TC-ONB-002

**Account Invitation, Registration and Activation**

| Field | Details |
| --- | --- |
| Module | Account Onboarding |
| Priority | High |
| Test Type | End-to-End / Integration / Functional |
| Test Data | Synthetic Organization A, Administrator A |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized administrator.
2. Navigate to the account onboarding section.
3. Enter valid synthetic organization and contact information.
4. Submit the account invitation.
5. Verify that the invitation arrives in the test mailbox.
6. Open the registration link.
7. Complete the required registration information.
8. Complete account activation.
9. Attempt to log in using the newly registered test account.
10. Verify access to the applicable workspace.

### Expected Result

- The account invitation is generated successfully.
- The invitation reaches the intended test recipient.
- The registration link opens the applicable registration workflow.
- Account registration and activation complete successfully.
- The newly activated account can access its authorized workspace.

### Actual Result (Historical Audit Observation)

Account invitation, registration, activation and authorized sign-in were reported as working correctly.

## Confidentiality

All organization names, contact details, accounts and invitation scenarios are synthetic. Actual registration links, credentials, internal account configurations and private evidence are excluded.
