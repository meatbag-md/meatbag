# Contributing

MEATBAG.md is one file. It gets funnier when it is recognisable, so add what you really do at work, or what your coworkers do.

## Add a line

A habit, a phrase, a known issue. Something humans really do.

1. Open an issue with the "New habit" template. A one-line change can go straight to a pull request.
2. Fork the repo, make a branch and edit `MEATBAG.md`.
3. Open a pull request. The check runs, the maintainers get a review request, one of them approves and squashes it into `main`.
4. It goes out with the next version.

## Branch names

| Branch | For | Example |
| --- | --- | --- |
| `habit/<short-name>` | a new line or a change to one | `habit/rebase-for-nothing` |
| `fix/<short-name>` | the agent leaves character or does not drop it in real trouble | `fix/codex-real-review` |
| `docs/<short-name>` | README, these rules, templates | `docs/install-codex` |

## Rules for jokes

- About work habits: reviews, estimates, meetings, notifications, lunch. Not about appearance, gender, age, nationality, religion or health.
- No real names without the person's consent.
- One habit, one line. Write it as an instruction to the meatbag: "Approve with lgtm", not "Humans approve with lgtm".
- English in the file. Anyone can switch the language in the header for themselves.
- Keep `## breaking character` as it is. The joke stops when someone is in real trouble.
- No links, secrets or code that runs.

## Who does what

| Who | What they do |
| --- | --- |
| Anyone | Opens issues. Sends pull requests from a fork. |
| Maintainers | Label new issues within a week. Review pull requests. Merge. Cut releases. |

Maintainers are listed in [.github/CODEOWNERS](.github/CODEOWNERS). GitHub asks them for a review on every pull request.

## Labels

| Label | Meaning |
| --- | --- |
| `habit` | A new habit or a change to one |
| `broke` | The agent left character, or did not drop it in real trouble |
| `docs` | README, these rules, templates |
| `needs-triage` | Nobody has looked yet |
| `accepted` | Go ahead, a pull request is welcome |
| `declined` | Not this one, the reason is in the comments |
| `good first issue` | Small and clear |

## Versions and releases

[Semantic versioning](https://semver.org). The version lives in the header of `MEATBAG.md`.

- `1.0.1`, `1.0.2`: new lines and wording fixes.
- `1.1.0`: a new section.
- `2.0.0`: a change that breaks how people install or set it up.

A maintainer releases like this:

1. A pull request named `Release 1.0.1` changes `version` in the header of `MEATBAG.md`.
2. After the merge, Releases → Draft a new release, tag `v1.0.1` on `main`, Generate release notes, Publish.
