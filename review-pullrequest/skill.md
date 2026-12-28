---
description: Review the pull request provided as an argument.
disable-model-invocation: true
---

Review the pull request provided as $ARGUMENTS.
and output the result file in Japanese.

1. Review the pull request using the provided URL.

2. Determine whether it is ready to be merged or if changes are required ("Request changes").

3. Please label your points as either MUST or SHOULD or BETTER or NITS.

4. Output the results in Japanese to `/Users/tetsuro.sano/Desktop/temp/{REPO_NAME}/{PR_NUMBER}.md`.
if directory does not exist, create it.