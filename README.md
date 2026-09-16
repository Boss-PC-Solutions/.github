# .github

Org-wide community health defaults for **Boss PC Solutions**.

There is no code here. Every file in this repository is a document GitHub serves on behalf of the
org's *other* repositories when those repositories don't carry their own copy.

## What's here

| File | What it covers |
|---|---|
| [SECURITY.md](SECURITY.md) | How to report a vulnerability, what's in and out of scope, which versions are supported |
| [SUPPORT.md](SUPPORT.md) | Where to get help, and how to file a useful bug report |
| [CONTRIBUTING.md](CONTRIBUTING.md) | What contribution is possible given the source repos are private, and what actually helps |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Expected conduct, and how reports are handled |

They apply to **every repository the organization owns** — the products (BalanceTrax, InvestTrax),
their public release repos, the site repos and the infrastructure repo.

## Why this repository is public

GitHub requires it. From the
[documentation](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file):

> You can add default community health files to a repository called `.github`. The `.github`
> repository must be public. GitHub will use and display default files for any repository owned by
> the account, regardless of the destination repository's visibility, that does not have its own
> file of that type.

Only the **source** repository's visibility is constrained. The destination's is not — so these
defaults reach the private product repos as well as the public ones. That is verifiable per repo via
`GET /repos/{owner}/{repo}/community/profile`.

Nothing private is exposed by this being public. The repository holds these documents and nothing
else, and the documents are meant to be read by people outside the org — a `SECURITY.md` a
researcher cannot reach is useless.

## How a repository overrides a default

Add the file to that repository. Its own copy always wins. Within a repository GitHub looks in this
order:

1. `.github/`
2. the repository root
3. `docs/`

So a product with genuinely different support or security guidance carries its own file rather than
being special-cased here.

## What this repository cannot do

**It does not share GitHub Actions workflows.** A `.github/workflows/` directory here would run only
in *this* repository — workflows are not among the file types other repositories inherit, and nothing
about the name `.github` changes that.

Sharing CI logic needs either a **reusable workflow** (`on: workflow_call`, referenced as
`owner/repo/.github/workflows/file.yml@ref`) or a **composite action**, in a repository the caller is
allowed to read. Both products deliberately use a *copied* composite action instead, because a
reusable workflow reports its check as `<caller-job>/<called-job>` — which would stop matching the
`build-and-test` and `build-macos` contexts required on `main`, leaving pull requests waiting on a
check that never arrives.

## Not currently present

A `profile/README.md` would render on the organization's public profile page at
[github.com/Boss-PC-Solutions](https://github.com/Boss-PC-Solutions). This root `README.md` does not
— it only describes the repository itself, which is what you are reading.
