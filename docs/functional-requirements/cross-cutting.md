# Cross-Cutting Requirements

## Authentication and Ownership

- `AUTH-OWN-01` The system MUST enforce resource ownership so that a signed-in user can access only their own saved scenarios and active/recent run status data.
- `AUTH-OWN-02` The system MUST reject unauthenticated requests to protected API endpoints with an authentication error.

## Validation and Safety

- `SIM-VAL-01` The system MUST validate scenario configuration against the canonical schema and allowed value ranges before creating a run.
- `SIM-VAL-02` The system MUST reject configurations that target external hosts or contain arbitrary executable commands.

## Isolation and Cleanup

- `DOC-ISO-01` The system MUST execute each simulation in isolated runtime resources (containers/network) with no access to host secrets or unrelated user data.
- `DOC-ISO-02` The system MUST attempt cleanup of run-owned runtime resources on every terminal run state (`completed`, `failed`, `timed_out`, `cancelled`).

## Sanitization

- `CAP-SAN-01` The system MUST sanitize captured and derived data before persistence or return to the client by removing secrets, tokens, credentials, private keys/certificates, and unnecessary sensitive headers.
- `CAP-SAN-02` The system MUST NOT expose raw unsanitized traces to the frontend.

## Availability and Local Operation

- `NFR-REL-01` The platform MUST support local operation on Windows with Docker Desktop (Linux container backend) and on native Linux with Docker Engine.
- `NFR-REL-02` The system MUST preserve run-state consistency across backend restart by reconciling active runs and orphaned runtime resources.

## Related

- [Security and privacy](../engineering/security-and-privacy.md)
- [Quality attributes](../architecture/quality-attributes.md)
