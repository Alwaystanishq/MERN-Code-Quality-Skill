# Backend quality

## Express and API boundaries

- Treat body, params, query, headers, cookies, and uploads as untrusted. Validate and normalize at the route boundary.
- Authenticate before protected data access. Authorize ownership, role, or tenant scope for every resource operation.
- Keep controllers thin: parse input, call domain/data logic, and return the documented response. Reuse shared error middleware.
- Use intentional status codes and stable JSON response shapes. Never return stack traces, database internals, or token details.
- Paginate collections, cap requested limits, and whitelist sort/filter fields. Never pass raw client objects into MongoDB filters, projections, or updates.
- Keep CORS origin, credential, and cookie settings compatible with the deployment model; do not use permissive credentials settings as a shortcut.

## MongoDB and Mongoose

- Model data invariants with schema constraints: required fields, types, enums, ranges, defaults, and query-backed indexes.
- Validate identifiers before querying. Scope reads, writes, and deletes by owner or tenant when applicable.
- Whitelist mutable fields and run update validators if that is the established application convention. Never spread a request body into an update.
- Select only required fields. Exclude hashes, reset tokens, internal flags, and sensitive metadata from responses.
- Use `lean()` for compatible read-only queries. Avoid N+1 queries and unbounded `populate()`.
- Add indexes only for real query patterns and account for their deployment/migration impact.
- Use an atomic operation or transaction when a failure between multiple writes would leave business data inconsistent.

## Authentication and errors

- Hash passwords with the existing password library; never store or return plaintext passwords.
- Keep secrets in environment configuration and do not commit `.env` files.
- For sensitive cookies, choose `httpOnly`, `secure`, `sameSite`, path, and expiry settings that match the deployment model. Check CORS and CSRF controls together for cross-site cookies.
- Return generic authentication failures when specificity would reveal account or credential details.
- Convert expected failures consistently: invalid input, missing resource, authentication/authorization, duplicate keys, and upstream/database failures.
- Keep server logs useful but free of sensitive values.
- For retryable create/payment-like operations, follow the repository's idempotency convention; do not silently create duplicates on retries.
