# Data Export & Batch Updates — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to data export and batch update functionality.
- Multiple synthetic customer records are available.
- Synthetic CSV files are available for validation.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-DATA-001](#tc-data-001) | Selected customer records and CSV export validation | High | Pass reported |
| [TC-DATA-002](#tc-data-002) | Apply valid updates while excluding invalid records | High | Pass reported |

## TC-DATA-001

**Selected Customer Records and CSV Export Validation**

| Field | Details |
| --- | --- |
| Module | Data Export |
| Priority | High |
| Test Type | Functional / Data Integrity |
| Test Data | Five synthetic customer records |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to the data export section.
2. Apply an available client, team or status filter.
3. Verify the filtered customer records.
4. Select three customer records from the displayed list.
5. Export the selected records as a CSV file.
6. Open the exported CSV file.
7. Compare the exported record count with the selected count.
8. Compare customer references and field values against the application records.

### Expected Result

- Filtering returns the applicable customer records.
- Only selected customer records are exported.
- The exported CSV contains the expected headers and values.
- Exported record counts match the selected record counts.
- No unselected or unrelated customer records are included.

### Actual Result (Historical Audit Observation)

Customer selection, CSV export and exported data consistency against application records were reported as working correctly.

## TC-DATA-002

**Apply Valid Updates While Excluding Invalid Records**

| Field | Details |
| --- | --- |
| Module | Batch Updates |
| Priority | High |
| Test Type | Negative / Integration / Data Validation |
| Test Data | Synthetic CSV containing valid and invalid update records |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Prepare a synthetic CSV containing customer update information.
2. Include an eligible customer record and an invalid customer reference.
3. Navigate to the batch update section.
4. Upload the prepared CSV file.
5. Execute file validation.
6. Verify the validation results and proposed change summary.
7. Apply the eligible changes.
8. Verify the updated customer records.
9. Confirm that invalid records were excluded from processing.
10. Compare the final customer information against the expected test data.

### Expected Result

- Valid and invalid records are identified correctly.
- Validation errors are displayed for ineligible records.
- The change summary reflects the proposed updates.
- Only eligible records are updated.
- Invalid records do not cause unintended data modifications.

### Actual Result (Historical Audit Observation)

CSV validation, change summary verification and application of eligible updates while excluding invalid records were reported as working correctly for the tested scenarios.

## Confidentiality

All exported records, CSV values and customer references are synthetic. Actual customer data, proprietary file structures and private evidence are excluded.
