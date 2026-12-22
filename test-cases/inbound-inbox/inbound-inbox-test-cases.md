# Inbound Inbox — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- The user has authorized access to the Inbound Inbox.
- Synthetic customer records and communication histories are available.
- An isolated email and SMS testing environment is configured.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-INBOX-001](#tc-inbox-001) | Unified customer conversation and data mapping | High | Pass reported |
| [TC-INBOX-002](#tc-inbox-002) | Inbox filter reset and refresh | Medium | Pass reported after retest |
| [TC-INBOX-003](#tc-inbox-003) | Reply channel switching | High | Pass reported with limitation |

## TC-INBOX-001

**Unified Customer Conversation and Data Mapping**

| Field | Details |
| --- | --- |
| Module | Inbound Inbox |
| Priority | High |
| Test Type | Functional / Integration / Data Integrity |
| Test Data | Synthetic Customer A, CASE-001 |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Navigate to the Inbound Inbox.
2. Generate synthetic email and SMS communications associated with the same customer record.
3. Open the corresponding conversation.
4. Verify the customer name and case reference.
5. Inspect the email and SMS communication history.
6. Compare message timestamps and chronological ordering.
7. Verify the displayed customer information against the corresponding customer record.

### Expected Result

- Incoming communication is associated with the correct customer record.
- Email and SMS messages appear within the applicable conversation.
- Communication history is displayed chronologically.
- Customer information remains consistent across the inbox and customer record.
- Unrelated conversations are not incorrectly merged.

### Actual Result (Historical Audit Observation)

Customer-to-record mapping, unified email and SMS conversations, communication history and customer information consistency were reported as working correctly.

## TC-INBOX-002

**Inbox Filter Reset and Refresh**

| Field | Details |
| --- | --- |
| Module | Inbound Inbox |
| Priority | Medium |
| Test Type | Functional / UI / Regression |
| Test Data | Multiple synthetic customer conversations |
| Historical Audit Result | Pass reported after retest |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open the Inbound Inbox.
2. Apply an available conversation filter.
3. Verify the filtered results.
4. Click the Clear All option.
5. Verify that the applied filters are removed.
6. Generate a new eligible synthetic conversation.
7. Click Refresh.
8. Verify the updated conversation list.

### Expected Result

- Filters display the applicable conversations.
- Clear All removes the applied filters.
- The default conversation list is restored.
- Refresh displays newly available conversations.
- Existing conversation history remains unaffected.

### Actual Result (Historical Audit Observation)

Filter reset and refresh functionality were reported as working correctly after defect resolution and successful retesting.

## TC-INBOX-003

**Reply Channel Switching**

| Field | Details |
| --- | --- |
| Module | Inbound Inbox |
| Priority | High |
| Test Type | Functional / Integration |
| Test Data | Synthetic email and SMS conversation |
| Historical Audit Result | Pass reported with limitation |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Open a synthetic customer conversation.
2. Select the email communication channel.
3. Verify the email reply configuration.
4. Switch the communication channel to SMS.
5. Enter a synthetic test message.
6. Submit the message using an isolated test service.
7. Verify the selected channel and communication history.
8. Confirm that existing messages remain associated with their original channels.

### Expected Result

- Users can switch between available communication channels.
- The selected channel applies to the next outgoing message.
- New messages remain associated with the correct customer conversation.
- Existing communication history remains unchanged.

### Actual Result (Historical Audit Observation)

Channel switching and application-level reply behavior were reported as working correctly. External SMS delivery remained outside the fully verified scope.

## Confidentiality

All customer information, email addresses, phone numbers and communication content are synthetic. Private conversations, proprietary integration details and internal evidence are excluded.
