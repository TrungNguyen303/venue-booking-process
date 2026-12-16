# Venue Booking Process: Analysis and Modeling

Process-based analysis of how an online marketplace handles event venue bookings, from the moment
a client submits a request until it is **confirmed, rejected, or expired**. The project covers a
process map, process sheets with KPIs, BPMN diagrams, and a conceptual data model.

📄 [Read the full report (PDF, 15 pages)](venue-booking-process.pdf)

## Overview

The marketplace sits between **clients** looking for a venue and independent **venue managers**.
It provides the platform, coordinates the communication, and handles payment.

The process is designed to:

- handle every request in a structured way and within defined response times
- help venue managers check availability and prepare offers
- always end in a clear outcome
- confirm a booking only after successful payment
- keep booking data consistent

**In scope:** the booking decision process, from request to outcome.
**Out of scope:** venue onboarding, content creation and lead generation before the request;
cancellations and refunds after confirmation.

## Process map

| Type | ID | Process |
|---|---|---|
| Management | M1 | Marketplace Operations Management |
| Management | M2 | Financial and Compliance Management |
| Management | M3 | Product and Process Improvement Management |
| **Primary** | **P1** | **Venue Booking** |
| Supporting | S1 | Availability Management |
| Supporting | S2 | Communication Handling |
| Supporting | S3 | Payment Handling |
| Supporting | S4 | Request Expiry and Status Management |

Management processes are identified but not modeled in BPMN. S1, S2 and S3 each have their own
sub-process diagram; S4 has a process sheet, and expiry appears as timer events in the diagrams.

## Main process

### Part 1: from request to client decision

The client submits a request, and the venue manager reviews it and checks availability. If the
date is free, the manager prepares an offer. If only another date is possible, the two sides
negotiate. Otherwise the request is rejected. Missed response deadlines expire the request.

![BPMN diagram of the venue booking process, part 1: from booking request to the client's decision on the offer](images/bpmn-main-part-1.png)

### Part 2: from accepted offer to confirmed booking

Accepting the offer creates a provisional booking. It is confirmed if payment succeeds and
cancelled if payment fails.

![BPMN diagram of the venue booking process, part 2: provisional booking, payment, and confirmation or cancellation](images/bpmn-main-part-2.png)

## Sub-processes

### S1: Check venue availability

Returns one of three results: available, alternative date available, or not available.

![BPMN diagram of sub-process S1, checking venue availability](images/bpmn-s1-availability.png)

### S2: Communication and negotiation

Loops through alternative dates until the client accepts, the negotiation ends, or the response
deadline passes.

![BPMN diagram of sub-process S2, negotiating alternative dates](images/bpmn-s2-negotiation.png)

### S3: Payment handling

Supports online payment and payment by invoice, including failed and overdue payments.

![BPMN diagram of sub-process S3, online and invoice payment](images/bpmn-s3-payment.png)

## Key metrics

| Process | KPIs |
|---|---|
| P1 Venue Booking | Average response time, confirmation rate, expiration rate, payment success rate, end-to-end duration |
| S1 Availability | Availability accuracy rate, check response time |
| S2 Communication | Message delivery success rate, average response time |
| S3 Payment | Payment success rate, transaction failure rate |
| S4 Expiry and status | SLA compliance rate, expiration accuracy |

## Conceptual data model

Twelve entities, centered on the **Booking Request**, which links the client and venue to the
messages, offer and booking that follow. The report describes every attribute and relationship.

![Entity-relationship diagram with 12 entities, including booking request, offer, booking, payment and venue](images/data-model.png)

## Repository contents

| Path | Description |
|---|---|
| [`venue-booking-process.pdf`](venue-booking-process.pdf) | Full report |
| [`images/`](images) | Diagrams exported from the report |

## Author

Trung Nguyen Van
