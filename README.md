# Issue #456 smoke evidence

Screenshots and the generated smoke report for
[Shadow-Azure/ai-eval-platform#456](https://github.com/Shadow-Azure/ai-eval-platform/issues/456).

The run is synthetic (10 cases: 4 resolved, 6 unresolved, 5 of the unresolved
cases are infrastructure failures). It reproduces the `progress.resolve_rate`
double count on `origin/main` and verifies the fixed overview plus the new
execution-valid basis.

Open `smoke-report.html` locally for the full report.
