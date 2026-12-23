# Custom Fields — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to custom field configuration.
- Supported data types are available.
- An isolated test environment is accessible.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-FIELD-001](#tc-field-001) | Required field name and dropdown configuration validation | Medium | Pass reported |

## TC-FIELD-001

**Required Field Name and Dropdown Configuration Validation**

| Field | Details |
| --- | --- |
| Module | Custom Fields |
| Priority | Medium |
| Test Type | Functional / Negative / Data Validation |
| Test Data | Test Category, Option A, Option B |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized administrator.
2. Navigate to Custom Fields.
3. Open the custom field creation form.
4. Attempt to save without entering a field name.
5. Verify the required-field validation.
6. Enter a valid synthetic field name.
7. Verify the available data types.
8. Select the dropdown data type.
9. Add two synthetic dropdown options.
10. Save the custom field configuration.
11. Reopen the configuration and verify the saved details.

### Expected Result

- Custom fields cannot be created without a valid field name.
- Supported data types are available for selection.
- Dropdown options can be configured successfully.
- Valid custom field configuration is saved.
- The configured field type and options persist after reopening.

### Actual Result (Historical Audit Observation)

Required field name validation, available data types, dropdown selection and dropdown option creation were reported as working correctly.

## Confidentiality

All field names, dropdown values and configuration details are synthetic. Proprietary data structures, actual customer information and private evidence are excluded.
