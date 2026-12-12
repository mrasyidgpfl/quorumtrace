## Glossary

This document establishes the terminology used throughout Quorumtrace's
technical documentation. Definitions describe the meaning of concepts
rather than prescribing system behaviour or implementation mechanisms.

Unqualified use of *commitment* refers to event commitment. Cryptographic
senses of the term are always explicitly qualified.

### Ledger and Audit Events

#### Deployment

An operational instance of Quorumtrace within which source identities
are defined.

#### Audit Event

A record of an activity reported by a client application or service.

#### Ledger

The append-only, globally ordered sequence of audit events whose
positions have been irrevocably established under a single ledger
identity, within the supported failure model.

#### Ledger Identity

The unique identifier of a ledger.

#### Source

The unique identifier of an application or service originating audit
events within a Quorumtrace deployment.

#### Event ID

A client-provided identifier of an audit event within its source.

#### Event Identity

The ordered pair consisting of the source and client-provided event ID.

#### Event Type

An application-defined classification of the activity represented by
an audit event.

#### Payload

The event-specific information supplied by a client as part of an
audit event.

#### Occurrence Timestamp

A client-reported timestamp of when the underlying activity occurred,
not independently verified by Quorumtrace.

#### Ledger-Recorded Timestamp

A system-assigned timestamp established as part of an audit event's
commitment, indicating when Quorumtrace recorded the event.

#### Ledger Sequence Number

The authoritative numerical position of a committed event within
the ledger.

#### System-Assigned Metadata

Information assigned by Quorumtrace to a committed audit event,
including its ledger sequence number and ledger-recorded timestamp.

### Commitment and Historical State

#### Event Commitment

The irrevocable establishment of an audit event's inclusion and
position within the ledger, subject to the supported failure model.

#### Committed Event

An audit event included in the ledger.

#### Applied Event

A committed event whose contents and position have been incorporated
into the retrievable ledger state.

#### Committed Ledger Boundary

The highest ledger sequence number among committed events, or zero
if no events have been committed.

#### Historical Scope

The portion of a ledger's history addressed by a retrieval,
verification, witnessing, or recovery operation.

#### Historical Boundary

The upper ledger sequence limit of a specified historical scope.

#### Ledger Prefix

The complete, contiguous, and ordered ledger history up to and
including a specified historical boundary, with boundary zero
representing an empty prefix.

#### Stored History

The persisted representation of ledger history held by Quorumtrace
infrastructure, which may be incomplete, corrupted, or inconsistent
with the authoritative ledger.

### Submission Outcomes

#### Successful Commitment

A submission outcome in which the submission attempt is accepted and
the submitted event is committed, either through that attempt or through
another attempt with the same event identity and identical event
information. This outcome holds irrespective of the event's application
status or the availability and delivery of its acknowledgement or receipt.

#### Definitive Rejection

A submission outcome in which the submission attempt is refused, and
has not created and cannot subsequently create a new committed ledger
entry.

#### Indeterminate Submission Outcome

A submission outcome in which neither successful commitment nor
definitive rejection can be established for the corresponding
submission attempt.

#### Successful Acknowledgement

A response to an event submission reporting successful commitment.

### Cryptographic Integrity and Verification

#### Cryptographic Commitment

Cryptographic information binding specified data to a verifiable
representation, such that inconsistencies between the data and
the commitment can be detected under the applicable cryptographic
assumptions.

#### Cryptographic Event Commitment

A cryptographic commitment binding the complete client-submitted event
information and system-assigned metadata of a committed audit event.

#### Historical Commitment

A cryptographic commitment representing a specified scope of ordered
ledger history.

#### Event Receipt

Cryptographically authenticated evidence of Quorumtrace's assertion
that a specific audit event has been committed at a particular
position within a specified ledger.

#### Verification Evidence

Cryptographic information used to establish specified integrity
properties of audit events or ledger history.

#### Verification Material

Cryptographic material and associated information required to
authenticate and evaluate verification evidence.

#### Trusted Integrity Reference

Authenticated cryptographic evidence binding a specified ledger
identity and historical scope to a historical commitment, whose
authenticity and integrity can be established under the applicable
trust assumptions.

#### Event Inclusion

The presence of a specific audit event at its assigned position
within a specified ledger history.

#### Historical Completeness

The property that a specified historical scope contains all
committed audit events belonging to that scope.

#### Historical Ordering

The property that each audit event within a specified historical
scope occupies its originally assigned ledger position.

#### Append-Only Consistency

The property that a subsequent ledger history preserves an earlier
ledger history as an unchanged prefix.

#### Integrity Violation

A demonstrable inconsistency between stored history and applicable
verification evidence, or a demonstrable failure of a required
integrity property, within a specified historical scope.

#### Internal Consistency Verification

Establishing whether stored history is consistent with its
associated internal integrity information.

#### Trusted-Reference Verification

Establishing whether stored history is consistent with an
authenticated trusted integrity reference.

#### Independent Verification

Establishing whether requested verification properties hold without
relying on the correctness or trustworthiness of the Quorumtrace
infrastructure being verified.

Independence describes the verifier's trust relationship with the
infrastructure being verified and may apply to internal consistency
or trusted-reference verification.

### Verification Outcomes

#### Successful Verification

A verification outcome in which the requested property has been
established within the requested verification scope.

#### Failed Verification

A verification outcome in which the examined information contradicts
applicable verification evidence or demonstrably fails to satisfy
the requested property.

#### Indeterminate Verification

A verification outcome in which the available information,
verification evidence, or trust information is insufficient to
establish whether the requested property holds.

### Checkpoints and Independent Witnessing

#### Checkpoint

A cryptographically authenticated representation of a ledger prefix,
binding the ledger identity, its historical boundary, and its
historical commitment.

#### Independent Witness

An entity operating within a sufficiently independent trust domain,
according to the defined threat model, that evaluates checkpoints
and issues cryptographically authenticated attestations.

#### Witness Attestation

A cryptographically authenticated assertion issued by an independent
witness and bound to a specific checkpoint.

#### Witness Acceptance Policy

The criteria defining which independent witness attestations are
required for a checkpoint to be considered independently witnessed.

#### Independently Witnessed Checkpoint

A checkpoint whose associated witness attestations satisfy the
applicable witness acceptance policy.

### Identity, Authorisation, and Trust

#### Principal

An identifiable entity capable of interacting with Quorumtrace,
including source applications, auditors, investigators, operators,
administrators, and independent witnesses.

#### Client

A principal that submits audit events or retrieves audit events,
event receipts, or verification evidence.

#### Authentication Credential

Information used to establish the identity of a requesting principal.

#### Authorisation Scope

The set of operations a principal is permitted to perform and
the protected information it is permitted to access.

#### Trust Domain

An administrative or cryptographic boundary within which components
or entities share applicable trust assumptions.

#### Trust Anchor

Information accepted as trustworthy and used as a basis for
authenticating other verification material or evidence.

#### Trust Assumptions

The assumptions concerning the trustworthiness of entities,
infrastructure, cryptographic material, and verification mechanisms
under which a security or integrity guarantee holds.

### Failure and Recovery

#### Supported Failure Model

The defined assumptions concerning the types and conditions of
system failures under which specified system guarantees apply.

#### Threat Model

The defined assumptions concerning adversarial capabilities,
compromised components, and trust boundaries under which specified
security guarantees apply.

#### Historical Recovery

The restoration of previously committed ledger history from surviving
historical data and applicable verification evidence.

#### Derived System State

System state derived or reconstructed from authoritative information
rather than constituting the original logical committed ledger history.