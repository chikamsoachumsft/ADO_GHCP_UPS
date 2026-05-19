# Domain Glossary — UPS Package Tracking & Logistics

> **Purpose**: Eliminate ambiguity by defining domain terms precisely. Reference this glossary when writing requirements, reviewing code, or interpreting stakeholder requests.

---

## Package Lifecycle Stages

| Term | Definition | Notes |
|------|-----------|-------|
| **Pickup** | Package collected from shipper (scheduled, drop-off, or daily pickup) | Generates first scan event |
| **Origin Scan** | First hub scan after pickup — package enters UPS network | Creates "In Transit" status |
| **Sort** | Automated processing through hub sorting facility | Multiple scans as package moves through conveyor system |
| **In Transit** | Package moving between facilities via feeder trucks or air | May have multiple facility scans |
| **Out for Delivery** | Package loaded onto delivery vehicle for final delivery | Morning preload scan triggers this |
| **Delivered** | Package successfully delivered to recipient | POD captured (signature/photo/geofence) |
| **Exception** | Any deviation from normal flow (address issue, missed delivery, damage) | Requires resolution workflow |

## Tracking Statuses

| Status | Definition | Customer-Facing? |
|--------|-----------|-----------------|
| **Label Created** | Shipping label generated but package not yet in UPS network | Yes |
| **Picked Up** | Package collected from shipper | Yes |
| **In Transit** | Moving through UPS network | Yes |
| **Out for Delivery** | On delivery vehicle, expected today | Yes |
| **Delivered** | Successfully delivered | Yes |
| **Delivery Attempt** | Driver attempted delivery but could not complete | Yes |
| **Held at Facility** | Package held pending action (address correction, customs, etc.) | Yes |
| **Returned to Sender** | Package being returned to origin | Yes |

## Delivery Types

| Term | Definition | SLA |
|------|-----------|-----|
| **Signature Required** | Adult must sign for delivery | Driver must obtain signature on DIAD |
| **No Signature Required** | Can be left at door/mailroom | Driver leaves and captures photo POD |
| **Access Point Delivery** | Redirected to UPS Store or partner location | Available for pickup within 7 days |
| **Hold at Will Call** | Package held at UPS facility for customer pickup | Available same day after arrival |

## System Components

| System | Definition | Owner Team |
|--------|-----------|-----------|
| **DIAD** | Delivery Information Acquisition Device — driver's handheld scanner/computer | Mobile Engineering |
| **ORION** | On-Road Integrated Optimization and Navigation — route optimization engine | Routing and Optimization |
| **Quantum View** | Enterprise visibility platform — real-time tracking for business customers | Integration Platform |
| **My Choice** | Consumer delivery management — reschedule, redirect, delivery preferences | Customer Portal |
| **Package Flow** | Central event processing pipeline — ingests all scan events | Tracking Platform |
| **Smart Pickup** | AI-driven pickup scheduling based on historical volume patterns | Data and Analytics |
| **Network Planning** | Capacity planning and volume forecasting for hub operations | Hub Systems |

## Measurement & Metrics

| Metric | Definition | Target |
|--------|-----------|--------|
| **Scan-to-Visibility** | Time from physical scan to customer-visible tracking update | <30 seconds |
| **On-Time Delivery** | % of packages delivered within SLA window | 98.5% |
| **First Attempt Success** | % of deliveries completed on first attempt | 92% |
| **InfoNotice Rate** | % of deliveries requiring an InfoNotice (failed attempt) | <8% |
| **API Uptime** | Tracking API availability | 99.99% |
| **Notification Delivery** | % of notifications successfully delivered to customer | 99.9% |
