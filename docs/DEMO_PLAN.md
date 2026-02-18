# Event Sourcing Talk - Order System Demo Plan

## Overview
A progressive 5-phase demo showcasing event sourcing through an order system. Start with basic event replay, add time travel and multiple read models, then demonstrate concurrency handling (comparing to CRUD) and projection rebuilding.

---

## Phase 1: Event Stream & Replay

**Goal**: Establish the fundamental concept—events are the source of truth

**What to build**:
- Event classes: `OrderCreated`, `OrderConfirmed`, `PaymentProcessed`, `Shipped`, `Delivered`
- Simple event store (append-only list/collection)
- Replay logic: given a sequence of events, reconstruct the order state

**Demo narrative**:
1. Show event classes
2. Create an order (events append to store)
3. Replay all events sequentially
4. Show final state matches expected

**Key insight for audience**: "Events are immutable records. Current state is just a projection of replaying all events."

---

## Phase 2: Time Travel / Point-in-Time Queries

**Goal**: Show the power of asking "what was the state at time T?"

**What to build**:
- Add `timestamp` to all events
- Implement query: `GetStateAt(timestamp)`—replay only events up to that timestamp
- Show intermediate states from different moments

**Demo narrative**:
1. Create an order, progress through multiple events over time
2. Query state at several timestamps
3. Show state visibly changes as you rewind
4. Example: "At 2:00 PM, order was Pending Payment. At 2:05 PM, it was Shipped."

**Key insight for audience**: "You have a perfect audit trail. Compliance? Debugging? Time travel through your system's history."

---

## Phase 3: Multiple Read Models

**Goal**: Demonstrate that one event stream can feed many optimized projections

**What to build**:
- **Customer Dashboard projection**: `{orderId, status, total, estimatedDelivery}`
- **Finance Report projection**: `{orderId, total, tax, fees, paymentMethod}`
- **Warehouse Fulfillment projection**: `{orderId, items[], pickLocation, shippingAddress}`
- Each projection independently subscribes to events and updates

**Demo narrative**:
1. Create an order (single event stream)
2. Show all three projections populate simultaneously
3. Highlight: Same events, three different optimized views
4. Contrast to CRUD: Would need denormalization or complex joins

**Key insight for audience**: "One write path (events), infinite read paths (projections). Each optimized for its purpose."

---

## Phase 4: Concurrency Handling (CRUD vs Event Sourcing)

**Goal**: Show why event sourcing handles concurrency elegantly while CRUD struggles

**CRUD comparison**:
- Show pessimistic locking (serialize access—slow)
- Or show race condition: concurrent orders, unclear who got the last item (broken)

**Event Sourcing approach**:
- Fire 100 concurrent "place order" attempts at inventory of 10 items
- Event stream captures exact sequence (immutable log)
- Replay proves: first 10 succeed, rest are rejected—deterministically
- No mystery, no race condition

**Demo narrative**:
1. Explain CRUD problem: either slow (locking) or broken (race condition)
2. Show event sourcing: fire concurrent orders
3. Event log reveals exact sequence
4. Replay end-to-end to prove correctness
5. Point out: "No locks, no guessing, just immutable facts"

**Key insight for audience**: "The immutable log resolves concurrency naturally. Event sourcing is safer than CRUD here."

---

## Phase 5: Projection Corruption & Rebuild

**Goal**: Show resilience—read models are ephemeral and can be perfectly rebuilt

**What to build**:
- Intentionally corrupt/delete a projection (e.g., clear the finance report)
- Rebuild it by replaying the event stream
- Verify integrity restored

**Demo narrative**:
1. Show working finance projection
2. Corrupt it (delete entries, clear cache, whatever)
3. Trigger rebuild: replay event stream into projection
4. Show: perfectly restored, no data loss

**Key insight for audience**: "Projections are just materialized views. Corrupt one? Rebuild it in seconds. No complex recovery."

---

## Technical Structure

### Event Classes
```
Event (base)
  ├─ OrderCreated
  ├─ OrderConfirmed
  ├─ PaymentProcessed
  ├─ Shipped
  └─ Delivered
```

### Core Components
- **EventStore**: Append-only collection of events
- **Order Aggregate**: Replays events to compute state
- **Projections**: CustomerDashboard, FinanceReport, WarehouseView

### Implementation Notes
- Keep it simple: in-memory (no database) to stay focused
- Use C# for .NET user group
- Exclude compensating events (refunds) for scope—add as "future improvement"

---

## Verification Checklist

- [ ] Phase 1: Replay events → current state matches expected
- [ ] Phase 2: Query state at timestamp X → intermediate states are correct
- [ ] Phase 3: Trigger order event → all three projections update correctly
- [ ] Phase 4: Concurrent orders against limited inventory → no overselling, event log is deterministic
- [ ] Phase 5: Corrupt projection → rebuild → verify integrity

---

## Talking Points

1. **Events are immutable facts** — Once written, they can't change
2. **State is derived** — Current state is calculated by replaying events
3. **Multiple perspectives** — Same events can feed different read models
4. **Concurrency is natural** — Immutable log handles ordering deterministically
5. **Resilience** — Projections are ephemeral; rebuild from source of truth instantly
6. **Auditability** — Complete history with timestamps for compliance/debugging

---

## Future Enhancements (Not in this talk)
- Compensating events (refunds, cancellations)
- Event versioning/schema evolution
- Event-driven side effects (email notifications)
- Snapshotting for performance
- CQRS pattern
