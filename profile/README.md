# Boss PC Solutions

Desktop financial software for Windows and macOS that keeps your money on your own machine.

Two products, both built on .NET 10 with a single cross-platform UI, both local-first, and both
encrypted at rest.

---

### 📉 BalanceTrax — *will there be enough in the account on the 15th?*

A weekly cash-flow forecaster. It projects your balance forward from the bills and income you've
entered, week by week, then reconciles each week against your real bank balance as it passes — so
the forecast corrects itself instead of drifting into fiction.

It is not an envelope budgeter and not a retrospective expense tracker. It answers one question, and
it answers it about next month rather than last month.

[Product](https://bosspc.com/balancetrax/) · [Getting started](https://bosspc.com/balancetrax/getting-started.html) · [Docs](https://bosspc.com/balancetrax/docs.html) · [Download](https://github.com/Boss-PC-Solutions/BalanceTrax-releases/releases)

> **Currently in public beta.** Complete and tested, but with less mileage than InvestTrax. Take a
> backup before you import anything you care about.

---

### 📈 InvestTrax — a portfolio tracker with lot-level precision

Tracks holdings to the individual lot, with live prices and tax-ready reporting. Covers rollover,
Roth, traditional and SEP IRAs, 401(k), 403(b) and taxable brokerage accounts, with IRS contribution
limits tracked as you go. Transaction history imports from thirteen brokerages' own CSV exports, or
from a template that takes any broker's.

Optional cloud sync, backed by Azure, keeps devices in step.

[Product](https://bosspc.com/investtrax/) · [Getting started](https://bosspc.com/investtrax/getting-started.html) · [Docs](https://bosspc.com/investtrax/docs.html) · [Download](https://github.com/Boss-PC-Solutions/InvestTrax-releases/releases)

---

## Neither product connects to your bank or your broker

This is a design decision, not a feature that hasn't been built yet.

- **No credentials are ever requested.** BalanceTrax will not link to a bank; InvestTrax does not
  connect to any brokerage, exchange or trading platform. Neither can move money or place a trade,
  because neither has any route to.
- **Your data arrives by a file you exported yourself** — a broker's own CSV, or a fill-in template
  — so you can see exactly what goes in before it does.
- **It's encrypted on disk**, with the key held by Windows DPAPI or the macOS Keychain and tied to
  your user account on your machine.

The trade is real and worth stating: you do the importing. In exchange, there's no aggregator
holding credentials to every account you own.

## Getting help, and reporting problems

- **Bugs and feature requests** → the in-app reporter is best; it attaches your version, OS and
  diagnostics automatically. Otherwise use the issue tracker on the relevant releases repo above.
- **Security** → email `info@bosspc.com` with `SECURITY` in the subject. Please don't open a public
  issue. See [SECURITY.md](https://github.com/Boss-PC-Solutions/.github/blob/main/SECURITY.md).
- **Everything else** → [SUPPORT.md](https://github.com/Boss-PC-Solutions/.github/blob/main/SUPPORT.md), or `info@bosspc.com`.

## About these repositories

The application source is private. What's public here is each product's **releases** repo, where
builds are published and issues are filed, plus this `.github` repo, which supplies org-wide
security, support and contribution policy.

[bosspc.com](https://bosspc.com) · [Privacy](https://bosspc.com/privacy.html)
