# UPS Product & Logistics Reference

> **This file is a compact knowledge map for Copilot agents.** It lists UPS's logistics taxonomy, key technical terms, and system references. Agents should use this to orient themselves when working on UPS requirements.

## Business Domains

### Package Tracking & Visibility

| Area | What It Covers |
|------|---------------|
| Package Lifecycle | Pickup → Sort → Transit → Last-mile → Delivery |
| Real-time Tracking | GPS, barcode scan events, estimated delivery windows |
| Proof of Delivery | Photo capture, signature capture, geofence confirmation |
| Exception Management | Missed delivery, address correction, return to sender |
| Customer Notifications | SMS, email, push notifications for status updates |

### Sorting & Distribution

| Area | What It Covers |
|------|---------------|
| Hub Operations | Automated sorting, conveyor systems, scan tunnels |
| Route Optimization | Dynamic routing, load balancing, weather adjustments |
| Volume Forecasting | ML-based volume prediction for staffing and capacity |
| Cross-docking | Direct transfer between inbound/outbound without storage |

### Last-Mile Delivery

| Area | What It Covers |
|------|---------------|
| Driver Mobile App | Turn-by-turn, scan, photo POD, customer contact |
| Access Point Network | UPS Store, locker, partner pickup locations |
| Delivery Windows | Time-definite, scheduled delivery, flex delivery |
| Returns & Reverse Logistics | Label generation, pickup scheduling, refund triggers |

### Fleet & Operations

| Area | What It Covers |
|------|---------------|
| Vehicle Telematics | GPS, fuel, idle time, maintenance alerts |
| Electric Vehicle Fleet | EV routing, charging schedules, range management |
| Drone Delivery | Autonomous last-mile for remote/rural areas |
| Sustainability Metrics | Carbon footprint per package, route efficiency |

## Product Taxonomy

### Shipping Services
- **UPS Ground** — 1-5 business day ground delivery
- **UPS Next Day Air** — guaranteed next business day
- **UPS 2nd Day Air** — guaranteed 2nd business day
- **UPS 3 Day Select** — guaranteed 3rd business day
- **UPS Worldwide Express** — international next-day
- **UPS Standard (International)** — international ground
- **UPS SurePost** — lightweight residential (USPS last-mile)

### Technology Platforms
- **UPS Quantum View** — enterprise visibility platform
- **UPS My Choice** — consumer delivery management
- **UPS Developer Kit** — shipping/tracking/rating APIs
- **UPS CampusShip** — enterprise web-based shipping
- **UPS Worldship** — desktop shipping application
- **UPS Internet Shipping** — web-based shipping tool
- **UPS Smart Pickup** — AI-driven pickup scheduling

### Package Types
- **Letter** — flat envelope, up to 8oz
- **Pak** — padded envelope, up to 3lbs
- **Express Box (Small/Medium/Large)** — branded boxes
- **Tube** — cylindrical container for documents/posters
- **Custom Packaging** — shipper-supplied containers

## Key Technical Terms

| Term | Definition |
|------|-----------|
| **1Z Tracking Number** | UPS 18-character tracking ID (starts with "1Z") |
| **Scan Event** | Barcode scan at any point in the network creating a tracking milestone |
| **SLA** | Service Level Agreement — guaranteed delivery time |
| **POD** | Proof of Delivery — signature, photo, or geofence confirmation |
| **DIAD** | Delivery Information Acquisition Device — driver handheld scanner |
| **ORION** | On-Road Integrated Optimization and Navigation — route optimization system |
| **Preload** | Morning sort operation loading packages onto delivery vehicles |
| **Feeder** | Tractor-trailer moving packages between hubs |
| **Package Car** | Brown delivery truck for last-mile delivery |
| **InfoNotice** | Notice left when delivery attempt fails |
| **Access Point** | Third-party pickup/drop-off location |
| **Declared Value** | Shipper-stated package value for insurance purposes |
| **Dimensional Weight** | Pricing based on package volume rather than actual weight |
| **Zone** | Geographic pricing tier based on origin-to-destination distance |
| **Manifest** | Daily summary of all packages shipped by an account |

## CI Teams (Engineering Organization)

| Team | Responsibility |
|------|---------------|
| Tracking Platform | Core tracking engine, event processing, APIs |
| Mobile Engineering | Driver app (DIAD), customer mobile apps |
| Notifications | SMS, email, push notification infrastructure |
| Routing and Optimization | ORION, dynamic routing, ETA prediction |
| Hub Systems | Sort automation, conveyor control, scan infrastructure |
| Data and Analytics | Volume forecasting, ML models, dashboards |
| Integration Platform | Partner APIs, EDI, webhook infrastructure |
| Security and Compliance | PII handling, PCI compliance, access control |
| Customer Portal | ups.com, My Choice, self-service tools |
| Enterprise Solutions | CampusShip, Worldship, enterprise integrations |
