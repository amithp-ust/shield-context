# Security standards

- **STD-SEC-01** These are local demonstration stubs, not production-ready services.
- **STD-SEC-02** Production adapters must authenticate callers, authorize access per customer and operation, encrypt transport and regulated data, and use least-privilege service identities.
- **STD-SEC-03** Never deploy these callable stubs directly as public endpoints.
- **STD-SEC-04** Use synthetic identifiers and amounts.
- **STD-SEC-05** Do not commit credentials, production records, or payment instrument data.
- **STD-SEC-06** Do not log full policy or claim payloads.
- **STD-SEC-07** Validate inputs at trust boundaries and propagate errors explicitly.
- **STD-SEC-08** Restrict database access to documented contracts and assess any cross-service data reads.
- **STD-SEC-09** Have Compliance review regulatory applicability and retention before deployment.
