# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Document local workspace installation because `orbit-search` is not available on public PyPI.
- Define a provider-neutral asynchronous search contract with bounded text queries, explicit field
  paths, exact-match filters, opaque cursors, and immutable JSON results.
- Keep provider query languages, ranking, consistency, retries, lifecycle, and SDK behavior in
  separately installed adapters; the capability includes no search service client.
