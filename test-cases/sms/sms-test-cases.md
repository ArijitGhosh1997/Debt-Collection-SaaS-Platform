# SMS Communication — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to SMS communication settings.
- Synthetic customer records and SMS templates are available.
- An isolated test environment is configured.
- External SMS delivery is disabled or connected to a test service.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-SMS-002](#tc-sms-002) | Initial and follow-up SMS configuration | High | Pass reported (application-level) |
| [TC-SMS-003](#tc-sms-003) | Stop scheduled SMS communication | High | Pass reported (application-level) |

## TC-SMS-002

**Initial and Follow-Up SMS Configuration Validation**

| Field | Details |
| --- | --- |
| Module | SMS Communication |
| Priority | High |
| Test Type | Functional / Integration / Data Validation |
| Test Data | Synthetic Customer A, SMS Template A |
| Historical Audit Result | Pass reported (application-level) |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to the communication automation settings.
2. Enable initial SMS communication.
3. Select a synthetic SMS template.
4. Configure a follow-up SMS and execution interval.
5. Save the configuration.
6. Trigger the workflow using a synthetic customer record.
7. Verify the generated SMS content.
8. Inspect communication history and scheduling records.
9. Compare the generated messages with the configured templates.

### Expected Result

- Initial and follow-up SMS configurations are saved successfully.
- SMS messages are generated according to the selected configuration.
- Message content matches the applicable template.
- Communication history reflects the generated messages.
- Scheduling and processing records remain consistent.

### Actual Result (Historical Audit Observation)

SMS configuration, template selection, message generation and application-level communication records were reported as working correctly.

External carrier delivery was not confirmed within this audit scope.

## TC-SMS-003

**Stop Scheduled SMS Communication**

| Field | Details |
| --- | --- |
| Module | SMS Communication |
| Priority | High |
| Test Type | Negative / Integration / Regression |
| Test Data | Synthetic customer with a pending SMS follow-up |
| Historical Audit Result | Pass reported (application-level) |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Configure an SMS follow-up for a synthetic customer.
2. Trigger the communication workflow.
3. Verify that an SMS follow-up is scheduled.
4. Stop the engagement before the scheduled execution time.
5. Inspect scheduling records using authorized database access.
6. Wait until the original execution time.
7. Verify the communication history and test service records.

### Expected Result

- Pending SMS communication is cancelled or prevented from executing.
- The stopped workflow does not generate further scheduled SMS messages.
- Scheduling records reflect the applicable cancellation state.
- Existing communication history remains unaffected.

### Actual Result (Historical Audit Observation)

Pending SMS schedules were reported as not executing after the engagement was stopped. External carrier delivery validation was outside the verified scope.

## Confidentiality

All phone numbers, customer records, SMS templates and configuration values are synthetic. Internal messaging infrastructure, proprietary API details and private evidence are excluded.
