# Assignment & Ownership — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to customer assignment functionality.
- Synthetic customer records and team members are available.
- The customer record has an existing assigned owner.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-ASGN-001](#tc-asgn-001) | Reset unsaved assignment changes | Medium | Pass reported |
| [TC-ASGN-002](#tc-asgn-002) | Customer reassignment and assignment history | High | Pass reported (limited scope) |

## TC-ASGN-001

**Reset Unsaved Assignment Changes**

| Field | Details |
| --- | --- |
| Module | Assignment & Ownership |
| Priority | Medium |
| Test Type | Functional / Negative |
| Test Data | Synthetic Customer A, Agent A, Agent B |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized user.
2. Open a synthetic customer record assigned to Agent A.
3. Navigate to the Assignment section.
4. Record the existing assignment history.
5. Select Agent B without saving the changes.
6. Click Reset.
7. Verify the assigned owner and assignment history.

### Expected Result

- Unsaved assignment changes are discarded.
- The original assigned owner is restored.
- No additional assignment history entry is created.
- Existing customer information remains unchanged.

### Actual Result (Historical Audit Observation)

The reset functionality restored the original assigned owner successfully without creating an additional assignment history entry.

## TC-ASGN-002

**Customer Reassignment and Assignment History**

| Field | Details |
| --- | --- |
| Module | Assignment & Ownership |
| Priority | High |
| Test Type | Functional / Integration / API Validation |
| Test Data | Synthetic Customer A, Agent A, Agent B, Team A |
| Historical Audit Result | Pass reported (limited scope) |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open a synthetic customer record.
2. Verify its existing assigned owner and team.
3. Change the assigned owner from Agent A to Agent B.
4. Save the assignment.
5. Verify the success response.
6. Inspect the authorized API response.
7. Verify the updated assignment summary.
8. Check the assignment history.
9. Refresh the page and verify assignment persistence.

### Expected Result

- The customer is successfully reassigned to Agent B.
- The existing team remains unchanged where applicable.
- The assignment summary displays the updated owner.
- The API response reflects a successful operation.
- A corresponding assignment history entry is created.
- The updated assignment persists after refresh.

### Actual Result (Historical Audit Observation)

Customer reassignment, assignment summary updates, successful API response and assignment history creation were reported as working correctly. Independent post-refresh persistence evidence was not available for this audit case.

## Confidentiality

All customer records, user names, team names and assignment details are synthetic. Actual customer information, internal API details and private evidence are excluded.
