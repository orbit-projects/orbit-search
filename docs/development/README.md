# Orbit Search: development

This package declares Python `>=3.11,<3.15` support. A declared interpreter range is not evidence
that each version has passed hosted CI.

## Local checks

From this repository root:

```bash
python -m pip install -e '.[dev]'
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

The contract test suite is self-contained and does not require Core or a search service. Provider
adapter repositories should add integration tests against their own supported service versions and
keep credentials and service endpoints out of committed test configuration.

## Contract changes

Keep query values provider-neutral and bounded. Add validation tests for invalid types, boundary
values, nested payload limits, serialization, and safe error messages when changing public models.
Document changes to query semantics, cursor behavior, result immutability, dependency keys, or limits
in the README and the relevant architecture and operations guides. Avoid promising ranking,
consistency, retry, lifecycle, or security guarantees that the protocol does not define.

Run the repository documentation validator from the Orbit Core checkout when available. Report the
exact interpreter and tool versions used; local checks do not certify hosted CI or a release.

## Release readiness

Before publishing, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for public query/result/store models, license, typing
marker, and dependency metadata. Verify clean installation on CPython 3.11–3.14 without a search
vendor SDK, transport, or service dependency.

Review the contract's bounded input and result guarantees. Check text/query values, explicit field
paths, scalar filters, opaque cursors, page-size maximum of 100, finite scores, and source-document
JSON limit of 1 MiB. Preserve detached immutable result payloads and JSON-compatible copies from
`model_dump()`. Keep provider query languages out of shared models and ensure public operation
errors contain bounded messages and explicit retry hints without credentials, response bodies, or
raw SDK details.

Review adapter compatibility without promoting provider behavior to the contract. Ranking,
consistency, retry, lifecycle, pagination details, and security configuration remain adapter-owned
and must be documented against each supported service. Confirm adapters use parameterized provider
APIs and preserve documented cursor semantics; do not claim all providers rank or paginate
identically.

Separate self-contained model/contract tests and hosted CI from provider evidence. Any release
claim about query translation, ranking, consistency, pagination, or failure mapping should name the
adapter, service/version, index/mapping, and query scenarios exercised. A provider-neutral contract
suite cannot establish backend behavior; report unverified adapters explicitly.
