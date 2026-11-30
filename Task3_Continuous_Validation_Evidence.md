# Task 3: Generate Continuous Validation Evidence

Evidence generated, signed/tagged with run metadata, and archived as CI build artifacts on every pipeline execution:

| Evidence required | Information to be recorded |
| :--- | :--- |
| Validation test results | Total test cases executed, number of tests passed, number of tests failed, skipped count, test execution duration, and machine-readable test reports (`junit.xml` / `report.json`). |
| Quality check outcomes | Pass/fail status for each quality criterion (`Functional correctness`, `Security`, `Performance`, `Reliability`, `Maintainability`), key metrics (such as `p95` search latency in ms, private-leak count, and test coverage percentage), and threshold comparisons. |
| Failed validation conditions | Specific failed test names or check IDs, failure assertions or error stack traces, offending request payloads or query parameters, and exact timestamps when failures occurred. |
| Software version | Git commit SHA (`git rev-parse HEAD`), branch name, pull request or tag identifier, and built container image digest or release version tag. |
| Pipeline execution status | Overall CI workflow status (`SUCCESS`, `FAILED`, or `CANCELLED`), stage-by-stage outcomes (build, unit/integration tests, security checks, performance benchmark), pipeline run ID, and execution timestamp. |
| Validation report | Consolidated human-readable summary report (`validation-summary.md` or `.html`) linking test logs, performance metrics, coverage reports, and a clear release readiness decision (whether the build is safe to promote or must be blocked). |
