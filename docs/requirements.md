# Requirements

## 1. Functional Requirements

### FR-01: Audit Event Submission

The system shall allow authorised client applications and services to submit audit events to a single, append-only ledger.

Each submitted event shall contain:

- **Event ID:** A client-provided identifier that uniquely identifies an event within its source.
- **Source:** A unique identifier of the originating application or service within the deployment.
- **Event type:** An application-defined classification of the recorded activity.
- **Payload:** Event-specific information supplied by the client.

The system shall:

1. Validate submitted events against required fields and input constraints.
2. Accept application-defined event types without requiring predefined classifications.
3. Reject malformed, incomplete, or unauthorised submissions without modifying the committed ledger.
4. Preserve submitted event information once committed.
5. Ensure that clients are authorised to submit events under their declared source.
6. Ensure that source identifiers are unique within the deployment and are never reassigned to a different originating application or service.

Quorumtrace shall not execute or independently validate the underlying business operations reported by client applications.

**Example:** A user management service submits a `PERMISSION_CHANGED` event when an administrator modifies a user's role. Quorumtrace records the reported activity but does not perform the permission change.


### FR-02: Event Ordering and Commitment

The system shall maintain a single, globally ordered sequence of committed audit events.

The system shall:

1. Assign each committed event a globally unique, strictly monotonically increasing ledger sequence number.
2. Establish a definitive order for events submitted concurrently by different clients.
3. Preserve the sequence numbers, contents, and relative ordering of committed events.
4. Return a successful acknowledgement only after an event has been committed, applied to the ledger, and made available for retrieval.
5. Include the source, event ID, and assigned sequence number in successful acknowledgements.
6. Ensure that uncommitted events are never represented to clients as committed.
7. Ensure that previously assigned sequence numbers are never reassigned to another event.
8. Prevent sequence number exhaustion or overflow from violating uniqueness or ordering guarantees.

Ledger ordering shall reflect the order established by Quorumtrace, which may differ from the chronological order of the underlying activities reported by client applications.

**Example:** A user service and a payment service submit audit events concurrently. Quorumtrace commits them at sequence numbers 41 and 42, respectively. Both events retain their assigned positions regardless of subsequent submissions.


### FR-03: Idempotent Event Submission

The system shall support idempotent audit event submissions, ensuring that repeated submissions of the same logical event do not create duplicate entries in the committed ledger.

An event shall be uniquely identified within the ledger by the ordered pair consisting of its source and client-provided event ID.

Different sources may use identical event IDs without creating an identity conflict.

The system shall:

1. Ensure that no two committed ledger entries share the same combination of source and event ID.
2. Allow clients to safely retry submissions following timeouts, communication failures, or unsuccessful acknowledgements.
3. Return the original commitment information, including the source, event ID, and assigned sequence number, when an already committed event is resubmitted with identical event information.
4. Reject submissions that reuse an existing event identity with different event information without modifying the committed ledger.
5. Preserve idempotency under concurrent submissions, leadership changes, and system recovery within the supported failure model.
6. Allow distinct events with different identities to be committed even when their event types and payloads are identical.
7. Ensure that committed event identities remain reserved throughout the lifetime of the ledger.

Event identity uniqueness shall be deterministic and shall not depend solely on probabilistic collision resistance.

Clients shall use the same event identity when retrying a submission and shall assign different event identities to distinct logical events.

**Example:** A payment service submits a `PAYMENT_COMPLETED` event with event ID `evt-001`, which Quorumtrace commits at sequence number 43. A network failure prevents the acknowledgement from reaching the payment service. The service retries the submission using the same event ID and event information. Quorumtrace returns the original commitment information with sequence number 43 without appending a duplicate ledger entry.