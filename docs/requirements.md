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


### FR-03: Idempotent Event Submission / (safely retry an event submission)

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

### FR-04: Audit Event Retrieval

The system shall allow authorised clients to retrieve individual committed audit events from the ledger.

The system shall:

1. Support event retrieval by the combination of source and event ID.
2. Support event retrieval by ledger sequence number.
3. Return the complete committed event information and its assigned ledger sequence number.
4. Ensure that retrieval through either identification method returns the same committed record.
5. Prevent uncommitted events from being exposed as committed records.
6. Indicate when a requested event does not exist, without disclosing information to unauthorised clients.
7. Ensure that event retrieval does not modify the committed ledger.

**Example:** An authorised client retrieves an event using the source `payment-service` and event ID `evt-001`. The system returns the same committed record that would be returned when retrieving the event by its assigned sequence number 43.

### FR-05: Historical Event Retrieval

The system shall allow authorised clients to retrieve ordered collections of committed audit events from the ledger.

The system shall:

1. Support retrieval of committed events within a specified ledger sequence range.
2. Support retrieval of the complete committed ledger history.
3. Support filtering historical events by source and event type.
4. Support bounded retrieval of historical events across multiple requests.
5. Return events in ascending ledger sequence order while preserving their original contents and assigned sequence numbers.
6. Establish and preserve a fixed upper sequence boundary throughout a historical retrieval operation.
7. Ensure that events matching the requested retrieval criteria are neither omitted nor duplicated across successive batches.
8. Restrict historical retrieval to records the requesting client is authorised to access.
9. Ensure that historical retrieval does not modify the committed ledger.

**Example:** An auditor initiates retrieval of a ledger containing 10,000 committed events. While retrieval is underway, another 500 events are committed. The original retrieval operation remains bounded by sequence number 10,000, allowing the auditor to retrieve the requested history consistently.

### FR-06: Ledger Integrity Verification

The system shall provide mechanisms for verifying the cryptographic integrity of committed audit events and their established ordering.

The system shall:

1. Maintain cryptographic integrity information associated with the committed ledger history.
2. Support verification of the integrity of committed ledger history against a trusted integrity reference.
3. Enable detection of unauthorised modifications, deletions, insertions, reordering, and truncation within the history covered by the trusted integrity reference.
4. Identify the historical scope covered by an integrity verification operation.
5. Report whether integrity verification has succeeded, failed, or could not be established.
6. Prevent successful integrity verification from being reported when the required integrity information or trusted reference is unavailable.
7. Ensure that integrity verification does not modify committed audit events or their established ordering.
8. Support on-demand and automated background verification of committed ledger history.
9. Make detected integrity violations available to the security alerting and reporting capability.

Successful integrity verification shall establish that the verified history is consistent with its trusted integrity reference. It shall not establish the truthfulness of the underlying activities reported by client applications.

Integrity guarantees shall be subject to the defined threat model and cryptographic assumptions.

**Example:** An attacker modifies the payload of a previously committed audit event directly in persistent storage. An automated background verification operation detects that the modified history is inconsistent with an established trusted integrity reference and reports verification failure.


### FR-07: Security Alerting and Reporting

The system shall provide security alerting and reporting capabilities to notify authorised operators and monitoring systems of detected integrity violations and security-relevant failures.

The system shall:

1. Automatically generate security notifications upon detecting ledger integrity violations.
2. Report security-relevant failures, including unsuccessful or unavailable integrity verification operations.
3. Distinguish detected integrity violations from conditions in which integrity could not be established.
4. Include the detection time, nature of the detected condition, affected historical scope, and relevant verification information, where available.
5. Provide machine-readable security notifications to support integration with external monitoring and incident response systems.
6. Restrict access to security reports and notifications to authorised recipients.
7. Ensure that security alerting and reporting do not modify existing committed audit events or their established ordering.

Security notifications shall report detected conditions without attributing them to malicious activity unless sufficient evidence exists to support such attribution.

Security alerting guarantees shall be subject to the defined threat model and system availability.

**Example:** During automated background verification, Quorumtrace detects an inconsistency between committed ledger history and a trusted integrity reference. The system generates a security notification identifying the affected historical scope and verification failure, allowing an external monitoring system to alert authorised operators.