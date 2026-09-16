# Contributing

Applies to every Boss PC Solutions product, including **BalanceTrax** and **InvestTrax**.

## The honest position on code

**Pull requests are not currently accepted, because the source repositories are private.** That is
not a judgement on anyone's patch — there is simply nowhere for an outside contributor to open one.
If that changes, this file changes with it.

So the useful contribution is not code. It is telling us what is wrong, what is confusing, and what
is missing.

## What genuinely helps

### Bug reports

The single most valuable thing. **Use the in-app reporter if you can** — both products have one, and
it attaches the version, your operating system and the relevant diagnostics automatically, which is
usually the difference between a bug that can be reproduced and one that cannot.

Otherwise open an issue on the product's release repository:

- [BalanceTrax-releases/issues](https://github.com/Boss-PC-Solutions/BalanceTrax-releases/issues)
- [InvestTrax-releases/issues](https://github.com/Boss-PC-Solutions/InvestTrax-releases/issues)

A good report has the version (**Help → About**), your OS, what you expected, what happened, and the
steps that produce it. A screenshot of the screen that looks wrong is worth several paragraphs.

**Do not attach your real budget or portfolio file, a backup of it, or a screenshot showing account
numbers or balances you would rather not publish.** Those trackers are public. Nothing that can be
diagnosed requires them — if a problem looks specific to your own data, say so and we will work out
what is safe to share.

### Feature requests

Say what you are trying to accomplish, not only the control you want added. The underlying goal is
what gets designed against, and it is often satisfied better by something other than the thing
originally asked for.

Both products publish their roadmaps, and both have an explicit list of things that are deliberately
not planned — worth a look first, because a request already on it will get a link rather than a
decision.

### Documentation corrections

If the docs describe something that does not match the app, that is a bug in the docs and worth
reporting the same way. Wrong documentation is more damaging than missing documentation.

## Two product principles that shape what gets accepted

These come up often enough to state up front:

- **Neither product asks for bank or brokerage credentials, and neither will connect to a financial
  institution to pull transactions.** This is a deliberate position, not a feature that has not been
  built yet. Requests for automatic account aggregation will be declined on principle.
- **Both are local-first and encrypted at rest**, with no account to create and no server holding
  your data. Features that would require centralising your financial data are measured against that,
  and usually lose.

## Security

Not here, and not in a public issue. See [SECURITY.md](SECURITY.md) — email **info@bosspc.com** with
`SECURITY` in the subject.

## Conduct

Participation is covered by our [Code of Conduct](CODE_OF_CONDUCT.md).

## Where else to look

[SUPPORT.md](SUPPORT.md) has the documentation links and the routes for getting help.
