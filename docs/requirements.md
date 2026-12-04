
# Requirements

## 1. Functional Requirements

### FR-01: Audit Event Submission

The system shall allow authorised client applications and services to submit audit events to a single, append-only ledger.

Each submitted event shall contain:

- **Event ID:** A client-provided identifier for the event.
- **Source:** The originating application or service.
- **Event type:** An application-defined classification of the recorded activity.
- **Payload:** Event-specific information supplied by the client.

The system shall:

1. Validate submitted events against required fields and input constraints.
2. Accept application-defined event types without requiring predefined classifications.
3. Reject malformed, incomplete, or unauthorised submissions without modifying the committed ledger.
4. Preserve submitted event information once committed.

Quorumtrace shall not execute or independently validate the underlying business operations reported by client applications.

**Example:** A user management service submits a `PERMISSION_CHANGED` event when an administrator modifies a user's role. Quorumtrace records the reported activity but does not perform the permission change.


### FR-02: Event Ordering and Commitment

The system shall maintain a single, globally ordered sequence of committed audit events.

The system shall:

1. Assign each committed event a unique, monotonically increasing ledger sequence number.
2. Establish a definitive order for events submitted concurrently by different clients.
3. Preserve the sequence numbers, contents, and relative ordering of committed events.
4. Return a successful acknowledgement only after an event has been committed, applied to the ledger, and made available for retrieval.
5. Include the event identifier and assigned sequence number in successful acknowledgements.
6. Ensure that uncommitted events are never represented to clients as committed.

Ledger ordering shall reflect the order established by Quorumtrace, which may differ from the chronological order of the underlying activities reported by client applications.

**Example:** A user service and a payment service submit audit events concurrently. Quorumtrace commits them at sequence numbers 41 and 42, respectively. Both events retain their assigned positions regardless of subsequent submissions.
