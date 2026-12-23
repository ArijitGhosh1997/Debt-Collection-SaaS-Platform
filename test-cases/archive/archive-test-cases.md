# Record Archiving — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to record archiving and restoration.
- Synthetic customer records are available.
- An isolated test environment supports archive and restore operations.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-ARCH-001](#tc-arch-001) | Customer record archiving and restoration | High | Pass reported |
| [TC-ARCH-002](#tc-arch-002) | Cancel archive restoration | Medium | Pass reported |

## TC-ARCH-001

**Customer Record Archiving and Restoration**

| Field | Details |
| --- | --- |
| Module | Record Archiving |
| Priority | High |
| Test Type | End-to-End / Integration / Regression |
| Test Data | Synthetic Customer A, CASE-001 |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open an eligible synthetic customer record.
2. Record its existing status and team assignment.
3. Trigger the approved archive workflow.
4. Verify that the customer is removed from the active customer list.
5. Navigate to the Archive section.
6. Verify the archived customer information.
7. Select the Restore option and confirm the action.
8. Refresh the archive and active customer lists.
9. Verify the restored customer information.

### Expected Result

- The eligible customer record is archived successfully.
- The archived record appears in the Archive section.
- The archived record is removed from the active customer list.
- Restoration returns the record to the applicable active workspace.
- Customer information remains intact during archiving and restoration.

### Actual Result (Historical Audit Observation)

Automatic archiving, removal from the active customer list and basic record restoration were reported as working correctly.

## TC-ARCH-002

**Cancel Archive Restoration**

| Field | Details |
| --- | --- |
| Module | Record Archiving |
| Priority | Medium |
| Test Type | Functional / Negative / Regression |
| Test Data | Archived Synthetic Customer B |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to the Archive section.
2. Select an archived synthetic customer record.
3. Click the Restore option.
4. Verify the restoration confirmation dialog.
5. Click Cancel.
6. Refresh the Archive section.
7. Verify the customer record in the active customer list.

### Expected Result

- The restoration confirmation dialog is displayed.
- Cancelling the action prevents restoration.
- The customer record remains archived.
- No unintended change occurs to the customer record.
- The record remains excluded from the active customer list.

### Actual Result (Historical Audit Observation)

Restoration cancellation was reported as working correctly, with the customer record remaining in its archived state.

## Confidentiality

All customer records, reference numbers and archive workflow details are synthetic. Proprietary automation rules and private evidence are excluded.
