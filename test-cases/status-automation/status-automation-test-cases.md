# Workflow Automation — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has permission to configure workflow automation.
- Synthetic customer records and statuses are available.
- A test communication template is available.
- An isolated environment is configured for scheduled communication testing.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-AUTO-001](#tc-auto-001) | Automation trigger and follow-up configuration | High | Pass reported |
| [TC-AUTO-002](#tc-auto-002) | Cancel outdated follow-ups after status change | High | Pass reported |

## TC-AUTO-001

**Automation Trigger and Follow-Up Configuration**

| Field | Details |
| --- | --- |
| Module | Workflow Automation |
| Priority | High |
| Test Type | Functional / Configuration / Persistence |
| Test Data | Test Status A, Client A, Team A |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized administrator.
2. Navigate to Workflow Automation.
3. Select a synthetic status as the automation trigger.
4. Select the applicable client and team.
5. Configure a template-based follow-up.
6. Select the required communication template.
7. Configure the follow-up interval.
8. Save the automation settings.
9. Refresh the page and reopen the configuration.
10. Verify all saved settings.

### Expected Result

- Available statuses can be selected as automation triggers.
- Client and team selections are retained correctly.
- Follow-up configuration is saved successfully.
- The selected template and interval persist after refresh.
- Existing unrelated automation settings remain unaffected.

### Actual Result (Historical Audit Observation)

Status selection, client and team configuration, template-based follow-up settings and configuration persistence were reported as working correctly.

## TC-AUTO-002

**Cancel Outdated Email Follow-Ups After Status Change**

| Field | Details |
| --- | --- |
| Module | Workflow Automation |
| Priority | High |
| Test Type | End-to-End / Integration / Regression |
| Test Data | Synthetic Customer A, Test Status A and Test Status B |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Configure an email follow-up for Test Status A.
2. Assign a synthetic customer record to Test Status A.
3. Verify that a follow-up is scheduled.
4. Change the customer status before the scheduled execution.
5. Inspect the pending scheduled communication records.
6. Wait until the original follow-up execution time.
7. Verify the test mailbox and communication history.

### Expected Result

- The previous status follow-up is cancelled.
- Outdated communication does not execute.
- The previous workflow does not incorrectly continue.
- Communication history reflects the applicable customer status.

### Actual Result (Historical Audit Observation)

Pending email follow-ups associated with the previous customer status were reported as successfully cancelled after a status change.

## Confidentiality

All automation rules, customer records and configuration values are synthetic. Internal business logic, private scheduler details and original evidence are excluded.
