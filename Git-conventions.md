## Branches

We work with the following branches:
* Master
* Development: used for main development, changes on the dev branch undergo reviews before merging with master
* (QA branch which contains code for automation testing)
* Working branches : used to develop single features/solve bugs 
## Working Branch naming

Branches are named using the following template: 
```
<feat/fix>/<issueNr>/<short>-<description>
``` 
* `<feat/fix>` is used to indicate whether the branch is about a new feature or fixing a bug (should be consistent with the labels of the issue) 
* `<issueNr>` is used to indicate which Issue should be solved on this branch 
* `<short>-<desription>` is used to summarize the changes to be done on this branch
 
Example: feat/38/prevent-duplicates.
* Be careful with capitalization in the prefix before the / due to the way branches are stored in Git.

## Commit Messages

Towards a structured commit history we agree on following commit message guideline:

```
<type>: <subject> in [<scope>]
```

The `type` field should be one of following:

| Tag        |Description |
| ---------- | ----------- |
| **ADD**    | An interface, class, function or whatever has been extended. (Other guidelines might use **feat** here, which is not necessarily applicable to *"low-level commits"*.) |
| **FEAT**   | Finishing a working version of some feature |
| **FIX**    | Denotes obviously ... a bug fix |
| **REF**    | Code parts have been refactored without changing the external API (no features, no fixes); NOTE:  [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) favours **refactor** instead. |
| **UI**     | Changes only affecting the UI. Does not fit in here perfectly but I do like the emoji for that use case ;) |
| **DOC**    | Only documentation |
| **TEST**   | Adding or correcting test cases |
| **CI**     | Changes regarding CI/CD configuration or setup |
| **STYLE**  | Changes that do not affect the semantic of the code (white-spaces, indents, formatting, semi-colons, etc) |

The `subject` contains a succinct description of the change:
- use the imperative, present tens
- Capitalize the type
- Do not use a period at the end

`scope` is some kind of a tag denoting the most affected classes, e.g. `[AActions|AShortutBrowser]`