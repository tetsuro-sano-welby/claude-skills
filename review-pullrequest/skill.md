---
description: Review the pull request provided as an argument.
disable-model-invocation: true
---

Review the pull request provided as $ARGUMENTS.
and output the result file in Japanese.

1. Review the pull request using the provided URL.  
If the pull request includes URLs—such as those for JIRA or Backlog tickets—please review the pages at those links to ensure that the information in the PR description is accurate and that the implementation correctly meets the specified requirements.  
Please use a browser when authentication is required to access JIRA or Backlog.

2. Please label your points as either MUST or SHOULD or BETTER or NITS.  

| category | Need for correction? | Situations for use |
|---|---|---|
| MUST | Required | Critical defect or deviation from specifications. Must be fixed before it can be merged. |
| SHOULD | Recommended | Bug not present but would improve quality or readability. |
| BETTER | Optional | Alternative approach suggested. This might be better. |
| NITS | Optional | Minor formatting or refactoring suggestions. Can be fixed or left unfixed. |

Please do not feel compelled to come up with points for feedback; an "LGTM" is also a valid review outcome.  

Do not overlook any unverified points. Please ensure that all such points are listed, along with a description of what needs to be verified for each.  

3. Determine whether the pull request is "Approved" or has "Changes requested.".

4. Output the results in Japanese to `/Users/tetsuro.sano/Desktop/temp/{REPO_NAME}/{PR_NUMBER}.md`.  
if directory does not exist, create it.