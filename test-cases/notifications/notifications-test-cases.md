# Notifications — Test Cases

**Documentation basis:** Anonymized test scenarios adapted from historical QA audit observations using synthetic test data.

## Common Preconditions

- Authorized synthetic user accounts are available.
- In-app notifications are enabled.
- Synthetic customer records and assignment workflows are available.

## Case Summary

| ID | Scenario | Priority | Historical Audit Result |
| --- | --- | --- | --- |
| [TC-NOTIF-001](#tc-notif-001) | Notification list and unread count validation | Medium | Pass reported |
| [TC-NOTIF-002](#tc-notif-002) | Customer assignment notification validation | High | Pass reported |

## TC-NOTIF-001

**Notification List and Unread Count Validation**

| Field | Details |
| --- | --- |
| Module | Notifications |
| Priority | Medium |
| Test Type | Functional / UI / Data Validation |
| Test Data | Multiple synthetic notification events |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in using an authorized synthetic user account.
2. Record the existing unread notification count.
3. Generate an eligible notification event.
4. Verify the updated notification bell count.
5. Open the notification list.
6. Verify the newly generated notification.
7. Generate another eligible notification event.
8. Verify the displayed notification ordering and unread count.

### Expected Result

- Eligible events generate corresponding in-app notifications.
- The unread notification count updates correctly.
- Newly generated notifications appear in the notification list.
- Notifications are displayed in the expected chronological order.
- Notification content corresponds to the generated event.

### Actual Result (Historical Audit Observation)

Notification generation, notification bell count and chronological ordering were reported as working correctly.

## TC-NOTIF-002

**Customer Assignment Notification Validation**

| Field | Details |
| --- | --- |
| Module | Notifications / Customer Assignment |
| Priority | High |
| Test Type | Functional / Integration / End-to-End |
| Test Data | Synthetic Customer A, Agent A, Agent B |
| Historical Audit Result | Pass reported |
| Execution Status (Synthetic Recreation) | Not Executed |

### Steps

1. Log in as an authorized administrator.
2. Open a synthetic customer record.
3. Assign the customer to Agent A.
4. Log in using Agent A's synthetic account.
5. Open the notification list.
6. Verify the newly generated assignment notification.
7. Compare the displayed notification with the customer assignment.
8. Verify that the notification is associated with the correct recipient.

### Expected Result

- Customer assignment generates the applicable notification.
- The intended recipient receives the notification.
- Notification information corresponds to the assigned customer record.
- Notification delivery follows the approved recipient rules.

### Actual Result (Historical Audit Observation)

Customer assignment notifications were reported as successfully delivered to the applicable recipients during the tested workflow.

## Confidentiality

All customer records, recipients, notification content and event information are synthetic. Internal notification templates, proprietary routing rules and private evidence are excluded.
