# Customer Data Import — Test Cases
**Documentation basis:** Anonymized case designs adapted from QA audit observations. Steps and test data are reconstructed for a fictional test environment. Historical results reflect the documented audit, not a new execution or independently verified evidence. This synthetic recreation has not been executed. Priorities are suggested portfolio priorities.
## Common Preconditions
- Use authorized synthetic accounts and disposable fixtures.
- Have the applicable test workflow available and an approved expected behavior.
- Disable live external delivery and payment processing. Use a test mailbox or local stub when relevant.
## Case Summary
| ID | Scenario | Priority | Historical audit result |
| --- | --- | --- | --- |
| [TC-IMP-001](#tc-imp-001) | Valid CSV preview | High | Pass reported |
| [TC-IMP-002](#tc-imp-002) | Unsupported or empty file | High | Pass reported |
| [TC-IMP-003](#tc-imp-003) | Required client selection | High | Pass reported |
| [TC-IMP-004](#tc-imp-004) | Required columns and invalid headers | High | Pass reported |
| [TC-IMP-005](#tc-imp-005) | Column order independence | Medium | Pass reported |
| [TC-IMP-006](#tc-imp-006) | Mixed valid and invalid rows | High | Pass reported |
| [TC-IMP-007](#tc-imp-007) | Imported record association | High | Pass reported |
| [TC-IMP-008](#tc-imp-008) | Cancel an import | High | Pass reported |
| [TC-IMP-009](#tc-imp-009) | Import history after refresh | Medium | Pass reported |
| [TC-IMP-010](#tc-imp-010) | Duplicate customer reference | High | Unconfirmed |

## TC-IMP-001

**Valid CSV preview**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Valid CSV preview |
| Priority | High |
| Test type | Positive / functional |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Prepare a small synthetic CSV with an accepted header row.
2. Select an authorized client and upload the file.
3. Compare the preview against the fixture.

### Expected Result

All values and rows are mapped to the correct columns.

### Actual Result (historical audit observation)

Valid CSV upload and preview accuracy were recorded as successful.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-002

**Unsupported or empty file**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Unsupported or empty file |
| Priority | High |
| Test type | Negative / validation |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Try an unsupported file, then an empty file, then a file containing headers only.
2. Inspect the feedback before attempting import.

### Expected Result

Each invalid file is rejected before records are created.

### Actual Result (historical audit observation)

Unsupported formats, empty files and headers-only files were reported as rejected.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-003

**Required client selection**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Required client selection |
| Priority | High |
| Test type | Negative / validation |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Start an import without selecting a client.
2. Attempt to proceed.
3. Select an authorized synthetic client and repeat.

### Expected Result

The user cannot proceed until a valid client is selected.

### Actual Result (historical audit observation)

Required client selection was enforced before validation.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-004

**Required columns and invalid headers**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Required columns and invalid headers |
| Priority | High |
| Test type | Negative / validation |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Upload a fixture with a required column missing, then a fixture with an unsupported header.
2. Review the validation results.

### Expected Result

Missing and unsupported columns are identified without incorrectly mapping data.

### Actual Result (historical audit observation)

Missing columns and invalid headers were reported as detected.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-005

**Column order independence**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Column order independence |
| Priority | Medium |
| Test type | Data integrity / positive |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Prepare two equivalent synthetic CSVs with different column order.
2. Compare the previews without importing both.

### Expected Result

Values map to the correct fields regardless of header order.

### Actual Result (historical audit observation)

Reordered columns retained their expected field mapping.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-006

**Mixed valid and invalid rows**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Mixed valid and invalid rows |
| Priority | High |
| Test type | End-to-end / negative |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Upload a fixture containing one valid record and one invalid record.
2. Review summary counts and row errors.
3. Import eligible records and inspect the customer list.

### Expected Result

Summary counts agree with the fixture, invalid rows are flagged and only eligible records are imported.

### Actual Result (historical audit observation)

Row validation, summary counts, valid record import and exclusion of flagged records were reported successful.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-007

**Imported record association**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Imported record association |
| Priority | High |
| Test type | Integration / data integrity |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Import a valid fictional record for Client A.
2. Search the customer list under Client A.
3. Compare its displayed fields with the fixture.

### Expected Result

The record appears under the selected client with matching values.

### Actual Result (historical audit observation)

Imported customer records were visible and associated with the selected client.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-008

**Cancel an import**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Cancel an import |
| Priority | High |
| Test type | Negative / functional |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Upload a valid fixture and review it.
2. Cancel before the final import action.
3. Search for the synthetic record.

### Expected Result

Cancellation leaves no imported customer record.

### Actual Result (historical audit observation)

Cancellation before final import was recorded as creating no records.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-009

**Import history after refresh**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Import history after refresh |
| Priority | Medium |
| Test type | Regression / persistence |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Pass reported |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Complete one synthetic import.
2. Open import history and record its row.
3. Refresh and reopen the list.

### Expected Result

The completed import remains visible without a duplicate import-history entry.

### Actual Result (historical audit observation)

Import details persisted after refresh/navigation without duplicate history entries.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.

## TC-IMP-010

**Duplicate customer reference**

| Field | Details |
| --- | --- |
| Module | Customer Data Import |
| Test scenario | Duplicate customer reference |
| Priority | High |
| Test type | Edge case / data integrity |
| Test data | Synthetic client Client A; fictional CSV fixtures with references CASE-001 and CASE-002, names Alex Example and Sam Example. For invalid and duplicate cases, modify one field/reference. |
| Historical audit result | Unconfirmed |
| Execution status (synthetic recreation) | Not Executed |

### Steps

1. Prepare records with the same fictional reference.
2. Confirm the expected duplicate policy.
3. Validate and attempt import in the test environment.

### Expected Result

Duplicate handling follows the agreed policy without unintended record creation or updates.

### Actual Result (historical audit observation)

The audit status and its execution note conflict. Confirm the duplicate policy and retest before reporting a result.

### Evidence

Private evidence is intentionally excluded. Capture new synthetic evidence during independent execution.
