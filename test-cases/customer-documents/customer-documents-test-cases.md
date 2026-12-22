# Customer Documents — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to customer records and documents.
- Synthetic customer records are available.
- Active and inactive document templates are available.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-DOC-001](#tc-doc-001) | Empty and populated document list | Medium | Pass reported |
| [TC-DOC-002](#tc-doc-002) | Eligible document template selection | High | Pass reported |

## TC-DOC-001

**Empty and Populated Document List Validation**

| Field | Details |
| --- | --- |
| Module | Customer Documents |
| Priority | Medium |
| Test Type | Functional / UI / Data Integrity |
| Test Data | Synthetic customers with and without documents |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized user.
2. Open a customer record containing no documents.
3. Navigate to the Documents section.
4. Verify the empty state and document count.
5. Open another customer record containing generated documents.
6. Verify the displayed document names, count and available actions.

### Expected Result

- The document count matches the available documents.
- An appropriate empty state appears when no documents exist.
- Existing documents are displayed with the correct information.
- Documents remain associated with the correct customer record.

### Actual Result (Historical Audit Observation)

Document listing, document count, empty-state behavior and generated document details were reported as working correctly.

## TC-DOC-002

**Eligible Document Template Selection**

| Field | Details |
| --- | --- |
| Module | Customer Documents |
| Priority | High |
| Test Type | Functional / Integration / Negative |
| Test Data | Active Template A and Inactive Template B |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open an authorized synthetic customer record.
2. Navigate to the Documents section.
3. Open the document generation form.
4. Verify the available document templates.
5. Select an eligible active template.
6. Verify that inactive or ineligible templates cannot be selected.
7. Repeat the process using a record with no eligible templates.

### Expected Result

- Only eligible active templates are available for selection.
- Inactive and ineligible templates are restricted.
- Appropriate feedback appears when no eligible templates exist.
- Document generation is prevented without a valid template.

### Actual Result (Historical Audit Observation)

Eligible template selection, template availability and the no-template state were reported as working correctly.

## Confidentiality

All customer records, document names and template details are fictional. Proprietary document content and private evidence are excluded.
