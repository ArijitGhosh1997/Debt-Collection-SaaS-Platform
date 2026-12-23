# Calling Hours Configuration — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic configuration values.

## Common Preconditions

- The user has authorized access to calling hours configuration.
- An isolated test environment is accessible.
- Synthetic calling schedules are available.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-HOURS-001](#tc-hours-001) | Valid and invalid calling window configuration | High | Pass reported |

## TC-HOURS-001

**Valid and Invalid Calling Window Configuration**

| Field | Details |
| --- | --- |
| Module | Calling Hours Configuration |
| Priority | High |
| Test Type | Functional / Boundary Value / Negative Validation |
| Test Data | Synthetic calling window: 09:00 AM to 05:00 PM |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized administrator.
2. Navigate to Calling Hours Configuration.
3. Select the applicable synthetic configuration.
4. Configure valid calling start and end times.
5. Enable the required calling days.
6. Save the configuration.
7. Refresh the page and verify the saved values.
8. Attempt to save without a required time value.
9. Attempt to configure an invalid time range.
10. Verify the validation feedback.
11. Disable an individual calling day and verify configuration persistence.

### Expected Result

- Valid calling hours can be configured successfully.
- Enabled and disabled calling days are saved correctly.
- Invalid or incomplete time configurations are rejected.
- Appropriate validation feedback is displayed.
- Saved calling hours persist after refresh.
- Invalid changes do not overwrite the existing valid configuration.

### Actual Result (Historical Audit Observation)

Calling hours configuration, day enable/disable functionality, valid time entry and invalid or incomplete time validation were reported as working correctly.

### Scope Note

This test validates application configuration behavior. Actual call execution, jurisdiction-specific rules and legal compliance require separate verification.

## Confidentiality

All calling windows, configuration values and test scenarios are synthetic. Proprietary compliance rules, actual business configurations and private evidence are excluded.
