# Template Management — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to template management.
- Synthetic email and SMS templates are available.
- The test environment is accessible.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-TPL-001](#tc-tpl-001) | Template creation and editing | High | Pass reported |
| [TC-TPL-002](#tc-tpl-002) | Template deletion restrictions | High | Pass reported |
| [TC-TPL-003](#tc-tpl-003) | Dynamic placeholder persistence | Medium | Pass reported |

## TC-TPL-001

**Email and SMS Template Creation and Editing**

| Field | Details |
| --- | --- |
| Module | Template Management |
| Priority | High |
| Test Type | Functional / API / Regression |
| Test Data | Synthetic email and SMS templates |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to Template Management.
2. Open the template creation form.
3. Verify mandatory-field validation.
4. Create a valid email template.
5. Create a valid SMS template.
6. Verify each template appears in the appropriate channel list.
7. Edit the template content and save the changes.
8. Refresh and reopen the templates.
9. Verify the saved information and authorized API response.

### Expected Result

- Mandatory fields are validated correctly.
- Email and SMS templates are created successfully.
- Templates appear in their appropriate channel lists.
- Updated content persists after refreshing the page.
- API responses reflect successful save operations.

### Actual Result (Historical Audit Observation)

Email and SMS template creation, field validation, editing, API save operations and content persistence were reported as working correctly.

## TC-TPL-002

**Template Deletion Restrictions**

| Field | Details |
| --- | --- |
| Module | Template Management |
| Priority | High |
| Test Type | Functional / Negative / Integration |
| Test Data | Unused Template A and Referenced Template B |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Create two synthetic templates.
2. Associate one template with an approved test workflow.
3. Attempt to delete the unused template.
4. Verify its removal from the template list.
5. Attempt to delete the template referenced by the workflow.
6. Verify the restriction message and template availability.

### Expected Result

- An unused template can be deleted successfully.
- A referenced template is protected according to the configured business rules.
- Existing workflow configuration remains unaffected.

### Actual Result (Historical Audit Observation)

Unused template deletion and restrictions on deleting referenced templates were reported as working correctly.

## TC-TPL-003

**Dynamic Placeholder Persistence**

| Field | Details |
| --- | --- |
| Module | Template Management |
| Priority | Medium |
| Test Type | Functional / API / Data Integrity |
| Test Data | Synthetic customer-name placeholder |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open a synthetic communication template.
2. Insert a supported dynamic placeholder.
3. Save the template.
4. Verify the authorized API response.
5. Refresh the page and reopen the template.
6. Compare the saved content with the configured content.

### Expected Result

- Supported placeholders can be inserted.
- Template content is saved successfully.
- Placeholders remain intact after refresh.
- API response and displayed template content remain consistent.

### Actual Result (Historical Audit Observation)

Supported placeholder insertion, successful API response and content persistence were reported as working correctly. Placeholder replacement during message delivery requires separate validation.

## Confidentiality

All templates and communication content are fictional. Proprietary templates, internal API details and private evidence are excluded.
