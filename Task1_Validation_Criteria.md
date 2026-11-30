# Task 1: Define Software Quality Validation Criteria

Measurable validation criteria for the **Digital Oral History Archive**:

| Quality attribute | Validation criterion | Expected result |
| :--- | :--- | :--- |
| Functional correctness | Verify that interview submission and publication workflows validate required metadata fields (`title`, `interviewee_name`, `recording_date`, `interviewer_name`, `summary`) and block incomplete records. | Incomplete records are rejected with clear validation error messages (HTTP 400) and are never saved to the database or published. |
| Security | Verify that an interview cannot be marked `published` unless an active, signed `permission_granted = true` consent record exists for that interviewee. | Attempts to publish an interview without interviewee permission are blocked (HTTP 403) and logged as denied authorization events. |
| Security | Verify that public search and retrieval endpoints filter out `private`, `draft`, and `pending_review` interviews for unauthenticated or non-admin users. | Public search queries return only records with `visibility = public` and `permission_granted = true`; zero private interviews appear. |
| Performance | Verify search query execution time across an archive dataset of 50,000 indexed interview records under simulated concurrent load (50 simultaneous search users). | 95th percentile (`p95`) search response time is less than or equal to 500 ms with a 0% error rate. |
| Reliability | Verify that core backend and API regression test suites pass automatically after every code change before merge or deployment. | 100% of automated unit, integration, and API regression tests pass with zero unhandled exceptions or regressions. |
| Maintainability | Verify that new and modified code meets static analysis, linting, and code coverage thresholds in CI. | Static analysis reports zero critical/high severity issues, linting passes with zero errors, and test coverage on modified modules is at least 80%. |
