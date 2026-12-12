## Functional Requirements

### FR-01: Audit Event Submission

The system shall allow authorised client applications and services to submit audit events to a single, append-only ledger.

Each submitted event shall contain:

- **Event ID:** A client-provided identifier that uniquely identifies an event within its source.
- **Source:** A unique identifier of the originating application or service within the deployment.
- **Event type:** An application-defined classification of the recorded activity.
- **Payload:** Event-specific information supplied by the client.

Each submitted event may additionally contain:

- **Occurrence timestamp:** A client-reported timestamp indicating when the underlying activity occurred.

Each committed event shall additionally contain system-assigned metadata:

- **Ledger sequence number:** A unique position within the committed ledger.
- **Ledger-recorded timestamp:** A system-assigned timestamp indicating when the event was recorded by Quorumtrace.

The system shall:

1. Validate submitted events against required fields and input constraints.
2. Accept application-defined event types without requiring predefined classifications.
3. Reject malformed, incomplete, or unauthorised submissions without modifying the committed ledger.
4. Preserve submitted event field values and exact payload contents once committed.
5. Ensure that clients are authorised to submit events under their declared source.
6. Ensure that source identifiers are unique within the deployment and are never reassigned to a different originating application or service.
7. Preserve client-reported occurrence timestamps without treating them as independently verified evidence of when the underlying activity occurred.
8. Assign and preserve a ledger-recorded timestamp for each committed event.
9. Ensure that repeated submissions of an already committed event do not alter its original system-assigned metadata.

Quorumtrace shall not execute or independently validate the underlying business operations reported by client applications.

Neither the occurrence timestamp nor the ledger-recorded timestamp shall determine the authoritative ordering of committed events or constitute independently verified evidence of real-world time.

Clients are responsible for ensuring that submitted event information is appropriate for immutable storage, including minimising sensitive and unnecessary personal information.

Committed event information shall not be selectively modified, redacted, or erased through supported system interfaces. Corrections shall be represented by subsequent audit events rather than modifications to existing records.

**Example:** A user management service submits a `PERMISSION_CHANGED` event when an administrator modifies a user's role. The payload may include the previous and updated permissions. The occurrence timestamp indicates when the change reportedly occurred, while the ledger-recorded timestamp indicates when Quorumtrace recorded the event. Quorumtrace preserves the reported activity but does not perform or independently validate the permission change.


### FR-02: Event Ordering and Commitment

The system shall maintain a single, globally ordered sequence of committed audit events.

An event shall be considered committed when its inclusion and position in the ledger have been irrevocably established within the supported failure model. Applying a committed event shall make its established contents and position part of the retrievable ledger state.

The system shall:

1. Assign each committed event a globally unique, strictly monotonically increasing, and contiguous ledger sequence number, starting from 1.
2. Establish a definitive order for events submitted concurrently by different clients.
3. Preserve the sequence numbers, contents, system-assigned metadata, and relative ordering of committed events throughout the lifetime of the ledger.
4. Return a successful acknowledgement only after an event has been committed, applied to the ledger, and made available for retrieval in accordance with the defined read consistency guarantees.
5. Include the source, event ID, and assigned sequence number in successful acknowledgements.
6. Ensure that uncommitted events are never represented to clients as committed.
7. Ensure that sequence numbers assigned to committed events are never reassigned to another event.
8. Reject new event commitments if sequence number exhaustion would otherwise violate uniqueness or ordering guarantees.
9. Ensure that rejected submissions, repeated submissions of already committed events, and internal system operations do not introduce gaps in the committed ledger sequence.
10. Preserve committed events under failures covered by the defined durability guarantees.
11. Distinguish successful commitment, definitive rejection, and indeterminate submission outcomes.
12. Prevent definitive rejection from being reported when the commitment outcome of the corresponding submission attempt cannot be established.

Submission outcomes shall have the following meanings:

- **Successful commitment:** The submitted event has been committed to the ledger, irrespective of the subsequent availability of its applied state, acknowledgement, or cryptographic receipt.
- **Definitive rejection:** The corresponding submission attempt has not created and shall not subsequently create a new committed ledger entry.
- **Indeterminate outcome:** The commitment outcome of the corresponding submission attempt cannot be established.

The commitment outcome of an event shall be distinguished from its application status and the availability and delivery of its acknowledgement and cryptographic receipt. Failure to apply a committed event or generate or deliver its acknowledgement or receipt shall not invalidate or reverse its established commitment.

A definitive rejection of a submission attempt shall not imply that an earlier attempt involving the same event identity was unsuccessful.

The absence of a successful acknowledgement, including a timeout or communication failure, shall not imply that an event has failed to commit.

Ledger sequence numbers shall represent positions within the committed audit ledger, independently of internal consensus or storage identifiers.

Ledger ordering shall reflect the order established by Quorumtrace, which may differ from the chronological order of the underlying activities reported by client applications.

**Example:** A user service and a payment service submit audit events concurrently. Quorumtrace commits them at sequence numbers 41 and 42, respectively. A subsequent rejected submission does not consume a ledger sequence number. The next distinct event successfully committed receives sequence number 43. If its acknowledgement is lost, the event remains committed despite the client being unable to determine the submission outcome.

### FR-03: Idempotent Event Submission (safely retry an event submission)

The system shall support idempotent audit event submissions, ensuring that repeated submissions of the same logical event do not create duplicate entries in the committed ledger.

An event shall be uniquely identified within the ledger by the ordered pair consisting of its source and client-provided event ID.

Different sources may use identical event IDs without creating an identity conflict.

Two submissions with the same event identity shall be considered identical when all client-submitted event fields have equal values, including the presence and value of optional fields, and their payloads contain identical byte sequences.

System-assigned metadata, authentication credentials, and transport-specific information shall not participate in event information equivalence comparisons.

The system shall:

1. Ensure that no two committed ledger entries share the same combination of source and event ID.
2. Allow clients to safely retry submissions following timeouts, communication failures, or indeterminate submission outcomes.
3. Return the original commitment information, including the source, event ID, and assigned sequence number, when an already committed event is resubmitted with identical event information by an appropriately authorised client.
4. Reject submissions that reuse the identity of an already committed event with different event information without modifying the committed ledger.
5. Preserve idempotency under concurrent submissions, leadership changes, and system recovery within the supported failure model.
6. Allow distinct events with different identities to be committed even when their event types and payloads are identical.
7. Ensure that committed event identities remain reserved throughout the lifetime of the ledger, without expiration.
8. Validate current authentication and authorisation for every submission attempt, including retries.
9. Prevent unauthorised retries from disclosing the existence, contents, or commitment information of previously submitted events.
10. Preserve the original committed event and its system-assigned metadata regardless of subsequent submission attempts or changes to client authorisation.

A definitively rejected submission shall not permanently reserve an event identity unless that identity has been committed through another submission.

Event identity uniqueness shall be deterministic and shall not depend solely on probabilistic collision resistance.

Clients shall use the same event identity and event information when retrying a submission and shall assign different event identities to distinct logical events.

Quorumtrace shall not infer semantic equivalence between different application-defined payload representations.

Idempotency shall not override authentication or authorisation requirements.

**Example:** A payment service submits a `PAYMENT_COMPLETED` event with event ID `evt-001`, which Quorumtrace commits at sequence number 43. A network failure prevents the acknowledgement from reaching the payment service. The service retries the submission using the same event identity and event information. If the service remains appropriately authorised, Quorumtrace returns the original commitment information with sequence number 43 without appending a duplicate ledger entry.


### FR-04: Audit Event Retrieval

The system shall allow authorised clients to retrieve individual committed audit events from the ledger.

The system shall:

1. Support event retrieval by the combination of source and event ID.
2. Support event retrieval by ledger sequence number.
3. Return the complete committed event information and its associated system-assigned metadata.
4. Ensure that retrieval through either identification method returns the same committed record.
5. Prevent uncommitted events from being exposed as committed records.
6. Return indistinguishable response semantics for nonexistent events and events the requesting client is not authorised to retrieve, without disclosing protected event information.
7. Ensure that event retrieval does not modify the committed ledger.
8. Provide linearizable individual event retrieval within the supported failure model.
9. Ensure that a retrieval request identifying a previously acknowledged event, initiated after its successful acknowledgement, returns the committed event or reports an applicable retrieval failure or unavailability, rather than definitive nonexistence, provided the requesting client remains authorised to access the event.
10. Report retrieval unavailability rather than return a stale or incorrect result when the required consistency guarantee cannot be satisfied.
11. Distinguish successful event retrieval from successful cryptographic integrity verification.
12. Explicitly report known integrity violations affecting a requested record or its associated historical scope, subject to the requesting client's authorisation to access the corresponding integrity information.
13. Prevent records affected by known integrity violations from being presented as successfully retrieved, trustworthy committed records.
14. Allow appropriately authorised investigators to examine suspect records for forensic purposes, provided their integrity status is explicitly communicated.

Successful event retrieval shall not, by itself, constitute successful cryptographic integrity verification.

The absence of a known integrity violation shall not imply that the retrieved record has been independently verified.

Temporary unavailability or inability to establish the existence of an event shall not be represented as definitive nonexistence.

**Example:** An authorised client retrieves an event using the source `payment-service` and event ID `evt-001`. The system returns the same committed record that would be returned when retrieving the event by its assigned sequence number 43. A node that has not yet applied event 43 shall not incorrectly report that the event does not exist. If an integrity violation affecting the record is already known, the system shall explicitly report that condition.


### FR-05: Historical Event Retrieval

The system shall allow authorised clients to retrieve ordered collections of committed audit events from the ledger.

The system shall:

1. Support retrieval of committed events within a specified ledger sequence range.
2. Support retrieval of the complete committed ledger history for clients authorised to access the entire ledger.
3. Support filtering historical events by source and event type.
4. Support bounded retrieval of historical events across multiple requests.
5. Return events in ascending ledger sequence order while preserving their original contents and associated system-assigned metadata.
6. Establish a fixed upper sequence boundary through a linearizable observation of the committed ledger when a historical retrieval operation begins.
7. Establish the authorisation scope when a historical retrieval operation begins and preserve the established retrieval boundary, retrieval criteria, and authorisation scope throughout the operation. Subsequent event commitments and permission grants shall not expand the established retrieval scope.
8. Ensure that events matching the established retrieval criteria are neither omitted nor duplicated when advancing through successive batches, provided the operation completes successfully and its authorisation scope remains unchanged.
9. Ensure that retrying a previously requested batch does not change its retrieval boundary or logical contents, provided the operation remains valid and authorised and the corresponding records remain retrievable.
10. Restrict historical retrieval to records the requesting client is authorised to access.
11. Revalidate authorisation for successive retrieval requests and terminate the retrieval operation if authorisation changes invalidate its established access scope.
12. Distinguish complete historical retrieval from filtered or access-restricted retrieval without disclosing unauthorised event information.
13. Ensure that historical retrieval does not modify the committed ledger.
14. Report retrieval failure or unavailability rather than return incomplete or inconsistent results as successfully completed historical retrieval.
15. Distinguish successful historical retrieval from successful cryptographic integrity verification.
16. Explicitly report known integrity violations affecting the requested historical scope, subject to the requesting client's authorisation to access the corresponding integrity information.
17. Prevent historical retrieval affected by known integrity violations from being represented as successfully completed, trustworthy historical retrieval.
18. Allow appropriately authorised investigators to examine suspect historical records for forensic purposes, provided their integrity status and any known limitations are explicitly communicated.
19. Explicitly report when an interrupted historical retrieval operation can no longer be continued under its originally established retrieval conditions.

For explicitly bounded retrieval, the effective upper sequence boundary shall not exceed either the requested upper boundary or the committed ledger boundary established when the operation begins.

The global committed ledger sequence shall remain contiguous. Filtered and access-restricted retrieval results may contain non-contiguous sequence numbers without implying that the underlying ledger contains gaps.

Completeness guarantees for historical retrieval shall apply to the established retrieval criteria and authorisation scope. They shall not, by themselves, constitute cryptographic proof of filtered-result completeness.

Successful historical retrieval shall not imply that the returned records have been independently verified.

Historical retrieval shall not take precedence over current authorisation requirements.

**Example:** An auditor initiates retrieval of a ledger containing 10,000 committed events. While retrieval is underway, another 500 events are committed. The original retrieval operation remains bounded by sequence number 10,000. If the auditor's access is revoked before retrieval completes, subsequent requests shall not disclose additional unauthorised records. If a known integrity violation affects the requested history, the system shall report that condition rather than silently present the affected history as trustworthy.

### FR-06: Ledger Integrity Verification (detect tampering)

The system shall provide mechanisms for verifying the cryptographic integrity of committed audit events and their established ordering.

A trusted integrity reference is authenticated cryptographic evidence that binds a specific ledger identity and historical scope to an established commitment to that history, whose authenticity and integrity can be established under the applicable trust assumptions.

The system shall distinguish between:

- **Internal consistency verification:** Establishing whether stored history is consistent with its associated internal integrity information.
- **Trusted-reference verification:** Establishing whether stored history is consistent with an authenticated trusted integrity reference.
- **Independent verification:** Establishing whether stored history is consistent with trusted evidence without relying on the correctness or trustworthiness of the Quorumtrace infrastructure being verified.

These verification categories are not mutually exclusive. Internal consistency and trusted-reference verification describe the basis of verification, while independent verification describes the trust relationship between the verifier and the infrastructure being examined.

The system shall:

1. Maintain cryptographic integrity information associated with the committed ledger history as new events are committed.
2. Support verification of the integrity of committed ledger history against a trusted integrity reference.
3. Enable detection of unauthorised modifications, deletions, insertions, reordering, and truncation within the history covered by the trusted integrity reference.
4. Identify the ledger identity, historical scope, integrity properties, verification categories, applicable integrity references, and trust assumptions associated with a verification operation.
5. Distinguish between successful, failed, and indeterminate integrity verification outcomes.
6. Prevent successful verification from being reported when the information required to establish the requested integrity properties is unavailable or cannot be authenticated where authentication is required.
7. Ensure that integrity verification does not modify committed audit events or their established ordering.
8. Support on-demand and automated background verification of committed ledger history.
9. Ensure that automated background verification progressively covers committed ledger history, including records that are not routinely accessed.
10. Make detected integrity violations and indeterminate verification outcomes available to the security alerting and reporting capability.
11. Distinguish history covered by a trusted integrity reference from subsequently committed history not yet covered by that reference.
12. Prevent internal consistency verification alone from being represented as independent verification of historical integrity.
13. Prevent history outside the established scope of a trusted integrity reference from being represented as successfully verified against that reference.
14. Establish and preserve a fixed historical scope throughout each verification operation, regardless of subsequent event commitments.
15. Preserve the selected integrity references throughout each verification operation when verification requires such references.
16. Support integrity verification of individual committed events, contiguous historical sequence ranges, and complete committed ledger history within the scope supported by the applicable integrity evidence.
17. Distinguish verification of individual event inclusion from verification of historical completeness and ordering.
18. Prevent successful verification from being represented as proof of ledger freshness or completeness beyond the established scope of the applicable integrity reference.
19. Make known integrity violations available to event retrieval and historical retrieval capabilities so that affected records are not silently presented as trustworthy.

A detected integrity violation shall not be considered resolved until the affected integrity properties have been successfully re-established within the affected historical scope using sufficient applicable verification evidence and trust assumptions. Resolution of an integrity violation shall not invalidate the historical record of its detection.

A successful integrity verification outcome shall indicate that the examined records satisfy the properties being verified against the applicable integrity evidence.

A failed integrity verification outcome shall indicate that the examined history contradicts the applicable integrity evidence or demonstrably violates the integrity property being verified.

An indeterminate integrity verification outcome shall indicate that insufficient data, integrity evidence, or trust information is available to establish the requested integrity property.

When a verification operation evaluates multiple integrity properties or historical scopes, the system shall report the outcome associated with each requested property and scope.

Overall verification shall be reported as successful only when all requested integrity properties have been established within their requested historical scopes, failed when at least one requested integrity property has demonstrably failed, and indeterminate when no requested property has demonstrably failed but at least one remains unestablished.

Successful integrity verification shall not establish the truthfulness of the underlying activities reported by client applications.

Verification of individual events or filtered collections shall not, by itself, establish the completeness of the underlying ledger history or the completeness of a filtered retrieval result.

Independent verification guarantees shall depend on the availability and authenticity of trusted evidence outside the compromised trust boundary.

Integrity guarantees shall be subject to the defined threat model and cryptographic assumptions.

**Example:** An auditor initiates verification of committed history covering sequence numbers 1 to 10,000 against an established trusted integrity reference. While verification is underway, another 500 events are committed. The verification scope and selected reference remain unchanged. If an attacker has modified a historical event within the established scope, verification detects the inconsistency and reports failure. Events outside the scope of the selected reference shall not be represented as independently verified against it.


### FR-07: Security Alerting and Reporting

The system shall provide security alerting and reporting capabilities to notify authorised operators and monitoring systems of detected integrity violations and security-relevant failures.

The system shall:

1. Automatically generate security notifications upon detecting ledger integrity violations.
2. Report security-relevant failures, including failed or indeterminate integrity verification operations.
3. Distinguish detected integrity violations from conditions in which integrity could not be established.
4. Include the detection time, nature of the detected condition, affected ledger identity, affected historical scope, and relevant verification information, where available.
5. Provide machine-readable security notifications to support integration with external monitoring and incident response systems.
6. Restrict access to security reports and notifications to authorised recipients.
7. Ensure that security alerting and reporting do not modify existing committed audit events or their established ordering.
8. Durably preserve security notification records and pending delivery information within the supported failure model.
9. Preserve undelivered notifications across system restarts and recoverable failures.
10. Provide at-least-once delivery of durably recorded security notifications when the configured notification destination and necessary system components become available, subject to the supported failure model.
11. Assign each security notification a stable, unique identifier to support identification and deduplication of repeated deliveries.
12. Support grouping of repeated detections of the same security condition while preserving relevant information, including the initial detection time, most recent detection time, and occurrence count.
13. Control notification generation and delivery rates without silently discarding distinct detected integrity violations.
14. Report notification delivery failures and retain undelivered notifications for subsequent delivery within the supported failure model.
15. Ensure that generation and delivery of integrity violation notifications do not depend exclusively on successful event commitment to the affected audit ledger.
16. Prevent notifications from being represented as successfully delivered before receipt has been confirmed by the configured notification destination.
17. Make security reports and relevant verification evidence available to authorised external systems for independent retention and incident investigation.

Security notifications shall report detected conditions without attributing them to malicious activity unless sufficient evidence exists to support such attribution.

Security notification delivery may occur more than once. Repeated deliveries of the same notification shall preserve its notification identity.

Updates to previously reported security conditions shall be distinguishable from repeated deliveries of unchanged notification information.

Durable notification records shall survive failures within the supported failure model. Delivery shall require eventual availability of the notification destination and the system components necessary to complete delivery.

Notification delivery confirmation shall not be interpreted as evidence that a human operator has reviewed or responded to the notification.

Internal alerting mechanisms shall not be assumed trustworthy when the infrastructure responsible for detection, notification generation, or delivery has been compromised beyond the supported threat model.

**Example:** During automated background verification, Quorumtrace detects an inconsistency between committed ledger history and a trusted integrity reference. The system durably records a security notification identifying the affected historical scope and verification failure. If the external monitoring system is temporarily unavailable, Quorumtrace retains the pending notification and retries delivery. Repeated detections of the same condition may be grouped without discarding the original detection information.

### FR-08: Event Receipts and Verification Evidence (return cryptographically signed receipts to clients)

The system shall provide cryptographically authenticated event receipts and verification evidence that authorised clients can independently retain and verify.

An event receipt shall bind the following information:

- **Ledger identity:** The unique identity of the ledger in which the event was committed.
- **Event identity:** The combination of the source and client-provided event ID.
- **Ledger sequence number:** The assigned position of the committed event.
- **Event commitment:** Cryptographic evidence binding the complete committed event information and its system-assigned metadata.
- **Authentication evidence:** Cryptographic information establishing the authenticity of the receipt.
- **Verification metadata:** Information identifying the cryptographic mechanisms and trust material required to verify the receipt.

The system shall:

1. Provide a cryptographically authenticated commitment receipt as part of a successful event submission acknowledgement.
2. Ensure that receipts attest only to events that have been successfully committed and applied to the ledger.
3. Cryptographically bind each receipt to the corresponding ledger identity, event identity, ledger sequence number, and complete committed event information.
4. Allow authorised clients to retrieve receipts and applicable verification evidence for previously committed events.
5. Ensure that repeated submissions and receipt requests refer to the original committed event and its assigned ledger position without creating additional ledger entries.
6. Allow clients to retain receipts and verification evidence independently of Quorumtrace.
7. Support verification of receipt authenticity and event contents without requiring communication with Quorumtrace, provided the necessary evidence and trusted verification material are available.
8. Provide cryptographic evidence supporting verification of individual event inclusion within an established ledger history.
9. Provide cryptographic evidence supporting verification of historical sequence ranges, completeness, ordering, and append-only consistency within the scope of the applicable trusted integrity reference.
10. Support verification of authorised individual events and collections without requiring disclosure of unauthorised event contents.
11. Distinguish commitment receipts issued by Quorumtrace from verification evidence anchored to independently witnessed historical commitments.
12. Allow authorised clients to obtain updated verification evidence as subsequent trusted integrity references become available, without modifying the original committed event.
13. Explicitly identify the integrity properties and historical scope supported by the supplied verification evidence.
14. Report unavailable or insufficient verification evidence without representing the corresponding integrity properties as established.
15. Restrict receipt generation, retrieval, and verification evidence disclosure according to applicable authentication and authorisation requirements. Authorisation to submit an event shall include authorisation to receive its corresponding commitment receipt as part of a successful acknowledgement, including upon an identical authorised retry, without requiring separate historical receipt retrieval permissions.
16. Provide the public verification material necessary to authenticate receipts and verification evidence without exposing private cryptographic key material.
17. Preserve the verifiability of previously issued receipts and historical verification evidence across supported cryptographic key rotations and algorithm migrations, subject to the defined cryptographic assumptions.
18. Make detected inconsistencies involving receipts and verification evidence available to the security alerting and reporting capability.
19. Ensure that receipt generation and verification evidence retrieval do not modify committed audit events or their established ordering.

Ordinary event commitment and receipt issuance shall not depend on the availability of independent checkpoint witnesses.

If an event has been committed but its receipt cannot be generated or returned, the system shall not represent that condition as a definitive rejection of the committed event. Authorised clients shall be able to retrieve the corresponding receipt when the required capabilities become available.

An authenticated commitment receipt shall establish that Quorumtrace has made a cryptographically authenticated assertion concerning the commitment of an event. It shall not, by itself, establish independently witnessed inclusion or the consistency of the complete ledger history.

Verification of individual event inclusion shall not, by itself, establish the completeness of a filtered or access-restricted retrieval result.

Preservation of historical verifiability shall not imply continued trust in compromised cryptographic keys or mechanisms. Successful cryptographic validation alone shall not establish authenticity when the applicable trust assumptions no longer hold. Historical verification shall explicitly communicate limitations arising from known cryptographic compromises.

Receipt and verification evidence guarantees shall be subject to the defined threat model, cryptographic assumptions, and availability of trusted verification material.

**Example:** A payment service submits a `PAYMENT_COMPLETED` event, which Quorumtrace commits at sequence number 43. Quorumtrace returns a cryptographically authenticated receipt binding the event information to its ledger identity and assigned position. The payment service retains the receipt independently. Once an independently witnessed checkpoint covering event 43 becomes available, the service obtains additional verification evidence. If the historical event is subsequently altered, the retained receipt and applicable verification evidence allow the discrepancy to be established without relying exclusively on the Quorumtrace infrastructure being examined.

### FR-09: Independent Checkpoint Witnessing (let external witnesses attest to ledger history)

The system shall support independent checkpoint witnessing to establish trustworthy cryptographic evidence of committed ledger history outside the administrative and cryptographic trust boundaries of Quorumtrace.

A checkpoint shall bind the following information:

- **Ledger identity:** The unique identity of the ledger represented by the checkpoint.
- **Historical boundary:** The highest committed ledger sequence number covered by the checkpoint.
- **Historical commitment:** A cryptographic commitment representing the complete ordered ledger history up to and including the historical boundary.
- **Authentication evidence:** Cryptographic information establishing the authenticity of the checkpoint.
- **Verification metadata:** Information identifying the cryptographic mechanisms and trust material required to verify the checkpoint.

The system shall:

1. Generate cryptographically authenticated checkpoints representing committed ledger history.
2. Ensure that each checkpoint covers a complete and contiguous prefix of committed ledger history.
3. Support checkpoint witnessing by multiple independently operated and authorised witnesses.
4. Support independent witnesses maintaining their own cryptographic identities, signing credentials, and persistent verification state outside the trust boundary of Quorumtrace.
5. Provide independent witnesses with the information necessary to authenticate checkpoints and verify their append-only consistency with previously accepted checkpoints.
6. Ensure that an independent witness establishes the authenticity and applicable historical consistency of a checkpoint before issuing an attestation.
7. Prevent an independent witness from accepting a checkpoint that contradicts previously accepted historical commitments.
8. Support cryptographically authenticated witness attestations binding the witness identity to the corresponding checkpoint.
9. Support configurable witness acceptance policies defining the independent witness attestations required for a checkpoint to be considered independently witnessed.
10. Verify witness attestations against the applicable trusted witness identities, verification material, and configured witness acceptance policy.
11. Prevent checkpoints from being represented as independently witnessed unless the applicable witness acceptance policy has been satisfied.
12. Support automated checkpoint generation and independent witnessing as committed ledger history grows.
13. Distinguish independently witnessed historical records from subsequently committed records not yet covered by an independently witnessed checkpoint.
14. Ensure that ordinary event commitment and receipt issuance remain independent of checkpoint witness availability.
15. Support resumption of checkpoint witnessing following temporary witness unavailability while preserving consistency with previously accepted checkpoints.
16. Support independent witnesses durably preserving accepted checkpoint evidence and the verification state necessary to validate subsequent checkpoints.
17. Make independently witnessed checkpoints and their associated attestations available to authorised clients and external verification systems.
18. Support checkpoint witnessing and consistency verification without requiring disclosure of committed audit event payloads to independent witnesses.
19. Report conflicting checkpoints, invalid witness attestations, witnessing failures, and violations of configured checkpoint freshness requirements through the security alerting and reporting capability.
20. Ensure that checkpoint generation, witnessing, and attestation retrieval do not modify committed audit events or their established ordering.

Independent witnesses shall operate within trust domains that are sufficiently independent of Quorumtrace according to the defined threat model. Separate processes or physical infrastructure alone shall not establish administrative or cryptographic independence.

Witness acceptance policies shall prevent conflicting historical commitments for the same ledger from independently satisfying the applicable acceptance policy within the defined threat model. Policies that cannot provide this guarantee shall not be used to establish independently witnessed status.

Changes to witness identities, cryptographic credentials, or witness acceptance policies, where supported, shall preserve continuity with previously established independently witnessed historical commitments. Such changes shall not permit conflicting historical commitments to satisfy successive witness acceptance policies within the defined threat model.

Initial checkpoint acceptance shall be distinguished from verification of continuity with previously established historical commitments. Acceptance of an initial checkpoint shall not, by itself, establish consistency with earlier historical commitments for which sufficient trusted verification evidence is unavailable.

An independently witnessed checkpoint shall establish cryptographic evidence of committed ledger history within its historical boundary. It shall not establish the integrity, completeness, or freshness of subsequently committed history.

Independent checkpoint witnessing shall not establish the truthfulness or legitimacy of the underlying business activities represented by committed audit events.

Independent witnesses shall not be required to retain complete copies of the audit ledger. Checkpoint evidence alone shall not be considered sufficient for historical data recovery.

Checkpoint generation and witnessing shall not establish a historical retention boundary. All previously committed audit events shall remain subject to the established immutability and historical preservation requirements.

Independent witnessing guarantees shall be subject to the defined threat model, cryptographic assumptions, configured witness acceptance policy, and availability of trustworthy independently retained evidence.

**Example:** Quorumtrace generates a checkpoint covering committed audit events 1 through 10,000. Authorised independent witnesses authenticate the checkpoint, verify its consistency with previously accepted history, durably retain the relevant evidence, and issue cryptographically authenticated attestations. Once the configured witness acceptance policy is satisfied, the checkpoint is considered independently witnessed. If an attacker subsequently modifies event 43 and reconstructs Quorumtrace's internal cryptographic information, the altered history can be detected through verification against the surviving independently witnessed checkpoint.

### FR-10: Independent Historical Verification (verify ledger history without trusting Quorumtrace)

The system shall enable authorised external parties to independently verify committed ledger history using cryptographic verification evidence and independently established trust material, without relying on the correctness, integrity, or availability of Quorumtrace.

The system shall:

1. Provide authorised external parties with the historical records and cryptographic evidence necessary to perform independent verification.
2. Support independent verification of individual committed events, contiguous historical sequence ranges, and complete ledger history within the scope of the applicable trusted integrity reference.
3. Support independent verification of receipt authenticity, event inclusion, historical integrity, completeness, ordering, and append-only consistency.
4. Support authentication of independently witnessed checkpoints and their associated witness attestations against independently established trusted witness identities and verification material.
5. Enable external verifiers to evaluate witness attestations against independently established witness acceptance policies.
6. Require the trust anchors and verification policies necessary for independent verification to be established independently of the Quorumtrace infrastructure being examined. Verification material and policy information obtained through that infrastructure shall not be trusted unless their authenticity, authority, and applicability can be established using independently trusted information.
7. Support offline verification when the necessary historical records, cryptographic evidence, and trusted verification material are available.
8. Distinguish successful, failed, and indeterminate independent verification outcomes.
9. Identify the ledger identity, requested and verified historical scopes, integrity properties, applicable trusted integrity references, witness acceptance policies, and trust assumptions associated with each verification result.
10. Prevent successful verification from being reported when the evidence necessary to establish the requested integrity properties is unavailable, insufficient, or cannot be authenticated.
11. Support machine-readable verification results for integration with external auditing, monitoring, and incident response systems.
12. Restrict retrieval of historical records and verification evidence according to applicable authentication and authorisation requirements.
13. Preserve independent historical verifiability across supported cryptographic key rotations and algorithm migrations, subject to the defined cryptographic assumptions.
14. Ensure that independent verification does not modify committed audit events or their established ordering.

Independent verification shall not require communication with Quorumtrace once the necessary records, evidence, and trusted verification material have been obtained.

Offline verification shall not establish the current validity of cryptographic credentials or verification policies beyond the scope supported by the available trusted evidence. Verification results shall communicate limitations arising from unavailable or outdated trust information where such limitations affect the requested integrity properties.

Authorisation shall govern access to historical records and verification evidence. Verification of independently retained information shall not require subsequent authorisation from Quorumtrace.

Successful independent verification shall establish only the integrity properties supported by the applicable evidence. It shall not establish the freshness or completeness of ledger history beyond the verified historical scope, the completeness of filtered retrieval results based solely on individual inclusion evidence, or the truthfulness of the underlying business activities.

Independent verification shall not report successful verification of a requested historical scope or integrity property solely on the basis of successful verification of a narrower historical scope, a different integrity property, or a different ledger. Verification results shall distinguish established integrity properties and historical scopes from those that remain unestablished.

Independent historical verification shall remain subject to the defined threat model, cryptographic assumptions, trustworthiness of the external verifier, and availability of trustworthy historical evidence.

**Example:** An authorised external auditor retrieves committed audit events 1 through 10,000, the corresponding cryptographic verification evidence, and an independently witnessed checkpoint covering those events. Using independently established trusted witness identities and verification material, the auditor verifies the authenticity, integrity, completeness, and ordering of the retrieved history without relying on a verification result supplied by Quorumtrace. The auditor may subsequently repeat the verification offline, even if Quorumtrace becomes unavailable or compromised.

### FR-11: Authentication and Authorisation

The system shall authenticate requesting principals and enforce authorisation across all protected system operations.

A principal is an identifiable entity capable of interacting with Quorumtrace, including client applications, auditors, operators, administrators, and independent witnesses.

The system shall:

1. Authenticate principals before permitting access to protected system operations.
2. Support independently scoped permissions for event submission, event retrieval, historical retrieval, verification evidence access, checkpoint witnessing, security reporting, and administrative operations.
3. Ensure that principals can submit audit events only under sources they are authorised to represent.
4. Prevent unauthorised access to event contents, metadata, receipts, verification evidence, and other protected system information.
5. Support the provisioning, rotation, expiration, and revocation of authentication credentials.
6. Support granting, modifying, and revoking principal permissions.
7. Preserve principal and source identities independently of changes to authentication credentials and permissions.
8. Enforce current authentication and authorisation requirements across all protected requests, including repeated submissions and subsequent historical retrieval requests. Prevent outdated authentication or authorisation information from permitting protected operations when its continued validity cannot be established.
9. Prevent new event commitments when the necessary authentication credentials or authorisation permissions have become invalid, expired, or revoked before commitment, while preserving events committed before such changes became effective.
10. Prevent protected operations from proceeding when the required authentication or authorisation cannot be established.
11. Record security-relevant administrative activities, including changes to principal identities, credentials, and permissions, without exposing secret credential material.
12. Ensure that administrative privileges cannot override the immutability, ordering, or historical preservation guarantees of committed audit events through supported system interfaces.

Changes to authentication credentials and authorisation permissions shall not modify previously committed audit events, their associated metadata, or their established identities.

The effective ordering of authentication and authorisation changes relative to event commitments shall be unambiguous. The system shall not represent a revocation as effective unless the corresponding access restrictions can be enforced within the supported failure model.

The system shall distinguish authentication failure, authorisation denial, and inability to establish authorisation, without disclosing protected information.

Revocation of access shall not invalidate previously obtained cryptographic verification evidence or prevent independent verification of legitimately retained information.

Authentication and authorisation guarantees shall be subject to the defined threat model and supported failure model.

**Example:** A payment service is authorised to submit events under the source `payment-service` but not under `identity-service`. If the payment service attempts to submit an event under `identity-service`, Quorumtrace rejects the submission. If its credentials are subsequently compromised and revoked, further requests using those credentials shall not be authorised. Previously committed events, their assigned sequence numbers, and their cryptographic verification evidence remain unchanged.

### FR-12: Historical Recovery (restore authentic committed ledger history)

The system shall support the recovery of committed audit ledger history following replica failures, persistent storage corruption, infrastructure loss, and detected historical tampering, subject to the availability of sufficient trustworthy historical data and verification evidence.

Historical recovery shall restore previously established ledger history rather than establish replacement history.

The system shall:

1. Support the recovery of committed audit events from surviving replicas and historical backups.
2. Support the creation and retention of historical backups sufficient to facilitate recovery within the supported failure model.
3. Preserve the original ledger identity, event identities, event contents, system-assigned metadata, sequence numbers, and established ordering throughout recovery.
4. Verify recovered historical records against applicable trusted integrity references and other trustworthy recovery evidence.
5. Support verification of recovered history against independently witnessed checkpoints and independently retained verification evidence.
6. Identify missing, corrupted, inconsistent, and unverifiable historical records where sufficient evidence exists.
7. Distinguish complete, partial, failed, and indeterminate historical recovery outcomes.
8. Prevent incomplete or insufficiently verified historical data from being represented as successfully recovered complete ledger history.
9. Preserve the uniqueness and reservation of previously committed event identities and sequence numbers throughout recovery.
10. Prevent historical recovery from introducing fabricated events, reassigning committed sequence numbers, or establishing conflicting replacement history.
11. Preserve the verifiability of previously issued receipts, historical commitments, and independent witness attestations, subject to the defined cryptographic assumptions.
12. Restore the operational state necessary to preserve established commitment, ordering, idempotency, authentication, and authorisation guarantees.
13. Prevent recovery from silently reinstating revoked credentials or superseded authorisation permissions.
14. Restrict historical recovery operations to appropriately authorised principals.
15. Make recovery failures, detected historical inconsistencies, and indeterminate recovery outcomes available to the security alerting and reporting capability.
16. Allow appropriately authorised investigators to examine partially recovered or suspect historical records, provided their integrity status and recovery limitations are explicitly communicated.
17. Prevent normal event commitment from resuming following ledger-wide recovery until the original committed ledger boundary has been reliably established, the authenticity and completeness of previously committed history have been verified, the necessary operational state has been restored, and conflicting commitments by superseded infrastructure have been prevented.

Historical recovery outcomes shall have the following meanings:

- **Complete recovery:** The complete previously committed ledger history has been restored, and its required authenticity, completeness, and ordering properties have been established.
- **Partial recovery:** Some previously committed historical records have been authentically recovered, but the recovered history is demonstrably incomplete.
- **Failed recovery:** The recovery operation has demonstrably failed to restore any authentic historical records from a non-empty historical scope requiring recovery.
- **Indeterminate recovery:** Insufficient trustworthy historical data, verification evidence, or trust information is available to determine whether recovery satisfies the required historical recovery properties.

An indeterminate recovery outcome may include successfully verified historical records. The system shall identify the successfully recovered historical scope and any established recovery limitations.

Complete historical recovery shall not, by itself, imply that all conditions necessary for resuming normal event commitment have been satisfied.

Historical recovery may replace or reconstruct physical storage representations and derived system state, provided that the original logical committed ledger history remains unchanged.

A successfully verified historical prefix shall not, by itself, establish that the complete previously committed ledger history has been recovered.

An independently witnessed checkpoint shall not, by itself, establish the absence of subsequently committed events beyond its historical boundary.

The system shall not infer the original committed ledger boundary solely from the highest surviving sequence number or the latest available independently witnessed checkpoint.

Verification of a partially recovered historical scope shall require sufficient applicable integrity evidence. The existence of a trusted commitment covering a larger historical scope shall not, by itself, establish the authenticity of the recovered portion.

Cryptographic commitments, event receipts, and witness attestations shall not be considered sufficient to reconstruct missing event contents without corresponding historical data.

When previously committed history cannot be completely recovered, the system shall not silently truncate the ledger, reuse previously assigned sequence numbers, or establish replacement history under the original ledger identity.

Historical recovery guarantees shall be subject to the defined failure model, threat model, cryptographic assumptions, and availability of trustworthy historical data and verification evidence.

**Example:** Quorumtrace has committed 10,000 audit events before experiencing cluster-wide infrastructure loss. A surviving historical backup contains events 1 through 8,000, while an independently witnessed checkpoint establishes a historical commitment covering events 1 through 10,000. Quorumtrace restores the available historical records and evaluates them against sufficient applicable verification evidence. If the authenticity of events 1 through 8,000 can be established but events 8,001 through 10,000 cannot be recovered, the system shall report partial historical recovery. It shall not represent the restored history as complete or resume event commitment from sequence number 8,001. Normal event commitment may resume only after the required historical and operational recovery conditions have been satisfied.