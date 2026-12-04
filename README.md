We need to fix a small regression in the Engineering Companion frontend.

Currently, clicking a link in an assistant response (e.g. a GitLab repository or a Jira issue) opens the destination in the current browser tab, navigating away from the Engineering Companion.

Expected behavior: clicking an external link in an assistant response should open a new browser tab, keeping the current conversation intact.

Please:

* Inspect the existing implementation of message rendering and link handling.
* Check whether this behavior previously existed and identify the cause of the regression, if possible.
* Implement the fix at the appropriate component level, following existing code conventions and security best practices.
* Ensure the fix applies to all external links in assistant responses, not just GitLab or Jira links.
* Preserve internal application navigation.
* Run relevant tests and verify that no regressions are introduced.

Keep the implementation as minimal as possible. Avoid unrelated changes, unnecessary refactoring or new dependencies.

Once completed, provide a summary of the root cause, modified files, implementation choices and test results.

Do not commit, push or deploy anything without my approval.