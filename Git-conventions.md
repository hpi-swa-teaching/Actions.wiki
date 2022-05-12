## Branch naming

Branches are named using the following template: <feat/fix>/\<issueNr>-\<short>-\<description>-\<or>-\<title>. <feat/fix> is used to indicate whether the branch is about a new feature or fixing a bug (should be consistent with the labels of the issue). Example: feat/38-prevent-duplicates.

Some notes on the matter:
* Be careful with capitalization in the prefix before the / due to the way branches are stored in Git. This [post](https://stackoverflow.com/a/15372154) provides a nice explanation on Git's way to store branches explaining potential problems when capitalizing the branch prefix differently.

## Commit Messages

Towards a structured commit history we agree on following commit message guideline:

```
<type>: [<scope>] <subject> {body}
```

### Header message

The `subject` contains a succinct description of the change:
- use the imperative, present tens
- Capitalize the first letter
- Do not use a period at the end

The `type` field should be one of following (use either the Tag or the Emoji):

| Tag        | Emoji            | Emoji-Code         | Description |
| ---------- | ---------------- | ------------------ | ----------- |
| **add**    | :sparkles:       | `:sparkles:`       | An interface, class, function or whatever has been extended. (Other guidelines might use **feat** here, which is not necessarily applicable to *"low-level commits"*.) |
| **wip**    | :construction:   | `:construction:`   | Potentially a commit breaking some functionality. Work in progress |
| **feat**   | :boom:           | `:boom:`           | Finishing a working version of some feature |
| **fix**    | :bug:            | `:bug:`            | Denotes obviously ... a bug fix |
| **ref**    | :hammer:         | `:hammer:`         | Code parts have been refactored without changing the external API (no features, no fixes); NOTE:  [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) favours **refactor** instead. |
| **ui**     | :lipstick:       | `:lipstick:`       | Changes only affecting the UI. Does not fit in here perfectly but I do like the emoji for that use case ;) |
| **doc**    | :books:          | `:books:`          | Only documentation |
| **test**   | :rotating_light: | `:rotating_light:` | Adding or correcting test cases |
| **build**  | :alien:          | `:alien:`          | Denoting any changes that affect the build system (or dependencies?) |
| **ci**     | :rocket:         | `:rocket:`         | Changes regarding CI/CD configuration or setup |
| **style**  | :art:            | `:art:`            | Changes that do not affect the semantic of the code (white-spaces, indents, formatting, semi-colons, etc) |

If you are using Visual Studio Code, you may want to use the Gitmoji extension by Vtrois. In order to use emojis above, paste the content of [this file](files/gitmojiConfig.txt) into your VS Code preferences (File -> Preferences -> Settings -> Extensions -> Gitmoji -> Edit in settings.json).

`scope` is some kind of a tag denoting the most affected component, e.g. `[ui|theme]`, `[backend|db]`, `[docker]`, '[changelog]`. The set of expressive scope tags is very project-dependend.

RFC:
- Do we need `type` **perf**: A commit that (hopefully) improves performance
- Do we need `type` **revert**: Reserved for `git revert`s
- Should we make `scope` optional
- Should we follow `Conventional Commit` and write `<type>(<scope>):` in the header?

### Body message

Just as in the subject, use the imperative, present tense: "change" not "changed" nor "changes". The body should include the motivation for the change and contrast this with previous behaviour.
