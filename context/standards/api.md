# API standards

- **STD-API-01** Use OpenAPI 3.1 contracts in `contracts/`.
- **STD-API-02** Stubs are callable Python functions; paths describe the intended service boundary, not a running HTTP deployment.
- **STD-API-03** Use stable opaque string IDs and JSON objects with snake_case properties.
- **STD-API-04** Represent money as nonnegative integer USD cents and timestamps as UTC ISO 8601.
- **STD-API-05** Document success and error responses.
- **STD-API-06** Missing resources map to 404, malformed inputs to 400, and business-rule conflicts to 409 when an HTTP adapter is added.
- **STD-API-07** Do not turn dependency errors into successful responses.
- **STD-API-08** Payout creation must be idempotent by claim ID.
- **STD-API-09** Version breaking contract changes explicitly.
- **STD-API-10** Events require a JSON Schema, event ID, event type, timestamp, and resource ID.
- **STD-API-11** Do not include unnecessary customer data in events.
