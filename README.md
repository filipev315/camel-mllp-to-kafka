# Health Interop Showcase

A set of small, focused projects you can push to GitHub to demonstrate hands-on skills for an Interoperability Engineer role (HL7 v2, FHIR, Camel, Kafka, Spring Boot, RNDS-style flows, CI/CD, and Observability).

## Projects
- `camel-mllp-to-kafka` — Apache Camel route that accepts HL7 v2 over MLLP and pushes canonical events to Kafka with AA/AE/AR ACKs and DLQ.
- `fhir-proxy-spring` — Spring Boot + HAPI client that validates resources against profiles and forwards to a FHIR server (HAPI JPA Server).
- `v2-to-fhir-mapper` — Mapping library (Java) + JUnit tests converting ADT/ORU to FHIR Patient/Encounter/DiagnosticReport/Observation/DocumentReference.
- `rnds-mock` — Mock RNDS-like FHIR API with OAuth2 token endpoint (FastAPI). Useful for local e2e flows.
- `observability` — Prometheus + Grafana minimal setup and example dashboard JSON to monitor p95 latency, ACK rates, and DLQ size.
- `ci-cd-templates` — GitHub Actions workflows, FHIR validation script, and basic security scans.

> Tip: You can split these into separate repos OR keep them in a single monorepo using the folders here.
