# Data standards

- **STD-DATA-01** The owning component is authoritative for each glossary term.
- **STD-DATA-02** Identify reads, writes, derived data, and replicated records when tracing a requirement.
- **STD-DATA-03** Specify freshness and reconciliation for any copy of another component's data.
- **STD-DATA-04** Propose cross-component database contracts explicitly rather than assuming internal tables are stable interfaces.
- **STD-DATA-05** Use parameterized SQL, explicit migrations, and foreign keys where applicable.
- **STD-DATA-06** Use synthetic fixtures only.
- **STD-DATA-07** Store money as integer USD cents, not floating point.
- **STD-DATA-08** Never silently substitute a zero amount for missing policy or payment data.
- **STD-DATA-09** Document retention and deletion before production use.
