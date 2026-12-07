# An abort is not green

**2026-10-14** · verification

"13/13 checks passing" kept being quoted. It was true once. Then a commit added an import to a file that was supposed to be pure logic, which pulled the whole app into Node, and the check script aborted before running a single case. Nobody noticed.

Rules now:

- numbers only from a run after the change, in the current session, with the output quoted
- logic models import nothing from the runtime, so plain Node can test them
- a check that did not run is reported as "did not run", never as passed
