# Payment Agreements — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to payment agreement functionality.
- Synthetic customer records and outstanding balances are available.
- An isolated test environment is configured.
- Real payment processing is disabled.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-PAY-001](#tc-pay-001) | Payment agreement creation and persistence | High | Pass reported |
| [TC-PAY-002](#tc-pay-002) | Cancel agreement action without data changes | High | Pass reported |
| [TC-PAY-003](#tc-pay-003) | Duplicate confirmation prevention | High | Pass reported (limited scope) |

## TC-PAY-001

**Payment Agreement Creation and Persistence**

| Field | Details |
| --- | --- |
| Module | Payment Agreements |
| Priority | High |
| Test Type | Functional / Integration / Data Integrity |
| Test Data | Synthetic Customer A, Agreement Amount: 500 |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized user.
2. Open a synthetic customer record.
3. Navigate to the Payments section.
4. Select an available payment agreement type.
5. Enter the applicable amount and required agreement details.
6. Save the payment agreement.
7. Verify the successful creation response.
8. Refresh and reopen the customer record.
9. Verify the saved payment agreement information.

### Expected Result

- The payment agreement is created successfully.
- Entered agreement details are saved correctly.
- The agreement is associated with the correct customer record.
- Saved information persists after reopening the record.
- Existing unrelated customer information remains unaffected.

### Actual Result (Historical Audit Observation)

Payment agreement creation and retention against the corresponding customer record were reported as working correctly.

## TC-PAY-002

**Cancel Agreement Action Without Data Changes**

| Field | Details |
| --- | --- |
| Module | Payment Agreements |
| Priority | High |
| Test Type | Functional / Negative / Regression |
| Test Data | Existing synthetic payment agreement |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open a synthetic customer record with an approved payment agreement.
2. Record the existing outstanding balance and agreement status.
3. Initiate an eligible agreement reopening action.
4. Verify the confirmation dialog.
5. Click Cancel.
6. Refresh the customer record.
7. Compare the outstanding balance and agreement status with their original values.

### Expected Result

- The confirmation dialog closes successfully.
- The requested agreement action is cancelled.
- The outstanding balance remains unchanged.
- The agreement status remains unchanged.
- No unintended financial adjustment occurs.

### Actual Result (Historical Audit Observation)

Cancellation of the agreement reopening confirmation was reported as working correctly without changing the outstanding balance or agreement status.

## TC-PAY-003

**Duplicate Confirmation Prevention**

| Field | Details |
| --- | --- |
| Module | Payment Agreements |
| Priority | High |
| Test Type | Edge Case / API / Data Integrity |
| Test Data | Synthetic approved agreement and test balance |
| Historical Audit Result | Pass reported (limited scope) |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open an eligible synthetic payment agreement.
2. Record the existing outstanding balance.
3. Initiate an authorized agreement action.
4. Confirm the action.
5. Inspect the authorized API requests.
6. Verify the resulting agreement status and balance adjustment.
7. In an isolated test environment, evaluate repeated confirmation attempts.
8. Verify that the same financial adjustment is not applied repeatedly.

### Expected Result

- A valid agreement action executes successfully.
- The corresponding financial adjustment occurs only once.
- Duplicate submissions do not produce unintended balance changes.
- UI and API results remain consistent.

### Actual Result (Historical Audit Observation)

A single API request and corresponding balance adjustment were reported as verified. Repeated-request behavior requires separate execution before complete duplicate prevention can be confirmed.

## Confidentiality

All customer information, agreement values and financial records are synthetic. Actual payment details, proprietary financial rules, internal API information and private evidence are excluded.
