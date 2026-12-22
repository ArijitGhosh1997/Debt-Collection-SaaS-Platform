# Customer Management — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to customer records.
- Multiple synthetic customer records are available.
- Customer records have different clients, teams, statuses and outstanding balances.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-CUST-001](#tc-cust-001) | Customer search and clear functionality | Medium | Pass reported |
| [TC-CUST-002](#tc-cust-002) | Combined customer filtering | High | Pass reported |
| [TC-CUST-003](#tc-cust-003) | Outstanding balance range filtering | Medium | Pass reported |

## TC-CUST-001

**Customer Search and Clear Functionality**

| Field | Details |
| --- | --- |
| Module | Customer Management |
| Priority | Medium |
| Test Type | Functional / UI |
| Test Data | Alex Example, CASE-001 |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to the customer list.
2. Search using the complete customer name.
3. Search using a partial customer name.
4. Search using uppercase and lowercase variations.
5. Search using the customer reference number.
6. Enter a value that does not match any record.
7. Clear the search field.

### Expected Result

- Matching customer records are displayed correctly.
- Partial and case-insensitive search works as expected.
- An appropriate empty state appears when no records match.
- Clearing the search restores the applicable customer list.

### Actual Result (Historical Audit Observation)

Partial search, case-insensitive search, reference-based search and the clear action were reported as working correctly.

## TC-CUST-002

**Combined Customer Filtering**

| Field | Details |
| --- | --- |
| Module | Customer Management |
| Priority | High |
| Test Type | Functional / Data Integrity |
| Test Data | Client A, Team A, Status A |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to the customer list.
2. Select a client filter.
3. Select a team filter.
4. Select a status filter.
5. Verify the displayed customer records.
6. Compare the matching records against the expected test data.
7. Remove the applied filters individually.

### Expected Result

- Each filter works independently.
- Combined filters display only records matching all selected conditions.
- Removing filters updates the displayed results correctly.

### Actual Result (Historical Audit Observation)

Combined client, team and status filtering was reported as working correctly for the tested records.

## TC-CUST-003

**Outstanding Balance Range Filtering**

| Field | Details |
| --- | --- |
| Module | Customer Management |
| Priority | Medium |
| Test Type | Functional / Boundary Value Testing |
| Test Data | Synthetic balances of 50, 100, 150, 200 and 250 |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to the customer list.
2. Apply a minimum balance of 100.
3. Verify the displayed records.
4. Apply a maximum balance of 200.
5. Verify records within the selected range.
6. Set both minimum and maximum balances to 150.
7. Verify the exact-balance filter result.

### Expected Result

- Minimum balance filtering displays eligible records.
- Maximum balance filtering excludes records above the limit.
- Records with balances of 100, 150 and 200 appear within the selected range.
- The exact-balance filter returns matching records with a balance of 150.

### Actual Result (Historical Audit Observation)

Minimum, maximum and exact balance filtering were reported as working correctly.

## Confidentiality

All customer names, reference numbers and financial values are synthetic. Confidential customer records and private evidence are excluded.
