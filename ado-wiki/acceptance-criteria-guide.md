# Acceptance Criteria Writing Guide — UPS

> How to write testable, unambiguous acceptance criteria for User Stories.

## Format: Given/When/Then

```
Given [precondition — system state, user role, data state]
When [action — what the user or system does]
Then [expected outcome — observable, measurable result]
And [additional outcomes if needed]
```

## Rules

1. **Be specific** — use real values, not placeholders
   - ❌ "Given a valid tracking number"
   - ✅ "Given tracking number 1Z999AA10123456784 with status 'In Transit'"

2. **One behavior per scenario** — don't combine happy path and error handling
   - ❌ "When user tracks a package, it shows status or an error"
   - ✅ Scenario 1: happy path. Scenario 2: package not found. Scenario 3: API timeout.

3. **Include numbers** — latency, counts, limits
   - ❌ "Then the page loads quickly"
   - ✅ "Then the tracking details render within 2 seconds on 4G connection"

4. **Cover the edges** — every story needs at least:
   - 1 happy path scenario
   - 1 error/edge case scenario
   - 1 boundary condition (if applicable)

## Examples by Domain

### Tracking API
```
Scenario: Successful package lookup
Given a package with tracking number 1Z999AA10123456784 exists in the system
And the package has 5 scan events
When the customer calls GET /track/1Z999AA10123456784
Then the API returns HTTP 200
And the response includes all 5 scan events ordered by timestamp descending
And the response time is under 200ms

Scenario: Package not found
Given no package with tracking number 1Z000XX00000000000 exists
When the customer calls GET /track/1Z000XX00000000000
Then the API returns HTTP 404
And the response body includes error code "PKG_NOT_FOUND"
And the response suggests checking the tracking number format
```

### Notifications
```
Scenario: Delivery notification sent
Given customer john@example.com has push notifications enabled for package 1Z999AA10123456784
When the package status changes to "Delivered"
Then a push notification is sent within 30 seconds
And the notification title is "Your package has been delivered"
And the notification body includes the delivery time and POD type
```

### Driver Mobile (DIAD)
```
Scenario: Photo POD capture
Given the driver has arrived at delivery location for package 1Z999AA10123456784
And the DIAD has camera access
When the driver taps "Capture Photo" and takes a photo
Then the photo is compressed to under 500KB
And uploaded to the backend within 5 seconds on LTE
And the delivery record is updated with POD type "Photo"

Scenario: Photo POD offline
Given the driver has no network connectivity
When the driver captures a photo POD
Then the photo is stored locally on the DIAD
And a sync indicator shows "1 pending upload"
And the photo is uploaded automatically when connectivity resumes
```

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| "System handles errors gracefully" | Untestable — what does "gracefully" mean? | Specify: HTTP code, error message, retry behavior |
| "Notification is sent in a timely manner" | No measurable target | Specify: "within 30 seconds" |
| "Works on all devices" | Too broad, untestable | Specify: "iOS 15+, Android 12+, responsive web (360px-1440px)" |
| "Data is secure" | Vague — what security controls? | Specify: "encrypted at rest (AES-256), in transit (TLS 1.3), access logged" |
