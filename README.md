# Jalkha | جلخه

**Mobile car wash booking and dispatch in Khartoum, Bahri and Omdurman, Sudan.**

[Open the live customer app ↗](https://jalkha.onrender.com/app/) · [Staff sign-in ↗](https://jalkha.onrender.com/leader/)

I built Jalkha to coordinate a visit from the first price quote to the final payment. Customers choose a vehicle size and service in Arabic or English. Dispatch staff verify transfers, assign a supervisor and agree on an arrival window.

| Choose a service | Review the booking | Follow the visit |
|:---:|:---:|:---:|
| ![Vehicle size and service selection](images/services.png) | ![Booking reference and deposit](images/booking.png) | ![Completed service timeline](images/timeline.png) |

## One booking, two views

![Staff dashboard with a synthetic booking awaiting deposit review](images/leader.png)

In this example, the customer reports a **3,600 SDG** deposit on an **18,000 SDG** booking. Staff review the Bankak receipt before confirming the order. The team can finish the wash while the balance remains open. The server allows financial closure only after full payment.

*All screenshots come from a local test using fictional data. The links above open the live service.*

## Architecture

```mermaid
flowchart TB
  M[Expo WebView] --> C[Customer web app]
  C --> A[Node.js and TypeScript API]
  L[Leader dashboard] --> A
  A -. Live order events .-> L
  A --> P[(PostgreSQL)]
```

One service hosts the two web interfaces and the API. The Expo mobile app loads the customer interface. Server-sent events keep the dashboard current, with polling as a fallback.

## Engineering decisions

| What can go wrong? | How I handled it |
|---|---|
| A customer retries after losing connectivity | An idempotency key returns the existing booking on a repeated submission. |
| A price changes during checkout | The server recalculates the total in integer piastres and asks the customer to review the new price. |
| Two dispatchers edit one booking | A version check rejects the stale update and preserves the earlier decision. |
| A customer reports sending money | The server keeps the payment pending until staff verify the receipt. |

## Verification and limitations

I used Playwright with a local PostgreSQL database to follow a booking through both interfaces. One run passed 59 of 60 checks. The list assertion failed before the same order opened successfully. I have not established the cause, so I keep this result separate from a clean test pass.

The current rate limiter uses process memory. A deployment with multiple instances would need shared state.

**Stack** · TypeScript, Node.js, PostgreSQL, Expo, Docker, Render

*This showcase contains documentation and sample screens only. The implementation and operational data remain private.*
