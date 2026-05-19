# Requirements Standards — UPS Engineering

> How we write requirements at UPS. Follow these conventions for consistency across teams.

## Work Item Hierarchy

```
Epic (Product Requirement)
  └── Feature (System Requirement)
        └── User Story (Team-level work)
              └── Task (optional sub-work)
```

## Naming Conventions

| Level | Pattern | Example |
|-------|---------|---------|
| Epic | `[Domain] - [Capability]` | `Tracking - Real-time Photo POD` |
| Feature | `[System] - [What changes]` | `Tracking API - Add photo POD endpoint` |
| User Story | `[Team] - [Action] - [Context]` | `Mobile Engineering - Capture photo POD - DIAD v6` |

## Acceptance Criteria Format

Always use Given/When/Then with **specific values**:

```
Given a driver has delivered package 1Z999AA10123456784
When the driver captures a photo via DIAD
Then the photo is uploaded within 5 seconds
And the tracking status updates to "Delivered" with POD type "Photo"
And the customer receives a push notification within 30 seconds
```

**Anti-patterns to avoid:**
- ❌ "System should respond quickly" → ✅ "API responds in <200ms p99"
- ❌ "Handle errors appropriately" → ✅ "Return HTTP 429 with retry-after header when rate limited"
- ❌ "Notify the customer" → ✅ "Send push notification via FCM/APNs within 30s of delivery scan"

## Story Point Reference

| Points | Complexity | Example |
|--------|-----------|---------|
| 1 | Trivial — config change, copy update | Add new tracking status code to enum |
| 2 | Simple — single component, clear path | Add field to API response |
| 3 | Moderate — some logic, one integration | New notification trigger rule |
| 5 | Complex — multiple components or new logic | New scan event type end-to-end |
| 8 | Very complex — cross-system, new patterns | New delivery channel (e.g., locker integration) |
| 13 | Epic-level — should probably be split | Full new service type launch |

## Tags

| Tag | When to Use |
|-----|------------|
| `AI-Review` | Created or modified by Copilot agent — needs human review |
| `Security` | Touches auth, PII, PCI, or access control |
| `Performance` | Has specific latency/throughput targets |
| `Integration` | Involves external system or partner API |
| `Holiday-Critical` | Must be done before peak season (Nov 1) |
