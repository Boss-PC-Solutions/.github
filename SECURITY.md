# Security policy

This policy covers every Boss PC Solutions product, including **BalanceTrax** and **InvestTrax**.

## Reporting a vulnerability

Email **info@bosspc.com** with `SECURITY` in the subject line.

**Please do not open a public issue for a security problem.** The issue trackers on the release
repositories are public, so filing there discloses the problem to everyone before there is a fix.
Email is the right channel even if you are not sure the thing you found counts.

Useful things to include, to whatever extent you have them:

- Which product and version. Both apps show this in **Help → About**, and it is also in the
  installed file name.
- Your operating system and version.
- What an attacker could do with it, and what access they would need first.
- Steps to reproduce, or a proof of concept.

You will get an acknowledgement. If a report needs a fix, we will tell you when it ships and credit
you in the release notes unless you would rather stay anonymous.

This is a small operation, not a company with a security team on rotation — expect a human reply
rather than an instant automated triage.

## What is in scope

The desktop applications, their installers and updaters, and the published release artifacts.

Please note two deliberate design decisions before reporting them as findings:

- **Neither product asks for bank or brokerage credentials, and neither connects to a financial
  institution.** This is a product principle rather than a missing feature. "The app does not
  aggregate accounts automatically" is not a vulnerability.
- **Data is stored locally and encrypted at rest**, with a key tied to your user account on your
  machine. On Windows, both products protect the key with Windows DPAPI. On a Mac, BalanceTrax keeps it
  in the macOS Keychain, while InvestTrax relies on file permissions that let only your user account
  read it. There is no server holding your data and no account to create.

Anything that defeats the at-rest encryption, extracts the key, tampers with an update or installer,
or lets one user on a shared machine read another's data is squarely in scope and worth reporting.

## What is out of scope

- Findings that require an attacker to already have administrator rights on the machine, or physical
  access to an unlocked session.
- Vulnerabilities in the .NET runtime or third-party libraries with no demonstrated impact on our
  products — please report those upstream.
- Reports generated wholesale by an automated scanner with no analysis of whether the finding is
  reachable in our code.
- Missing security headers or similar findings on the marketing site at `bosspc.com`, which serves
  static pages and holds no user data.

## Supported versions

The **most recent release of each product** is the supported one. Fixes ship in a new release rather
than as patches to older versions.

| Product | Releases |
|---|---|
| BalanceTrax | [Boss-PC-Solutions/BalanceTrax-releases](https://github.com/Boss-PC-Solutions/BalanceTrax-releases/releases) |
| InvestTrax | [Boss-PC-Solutions/InvestTrax-releases](https://github.com/Boss-PC-Solutions/InvestTrax-releases/releases) |

Pre-releases (tags carrying `-beta` or `-rc`) are for testing. Report problems in them the same way,
but they are not what a fix is measured against.
