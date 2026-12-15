---
okf_version: "0.2"
---

# Product specifications

* [Overview](overview.md) - What KS Expense Manager is for, the platforms it runs on and its tech stack.
* [Build plan](plan.md) - What KS Expense Manager does, how it stores and formats money, the libraries it uses, and the staged roadmap from a minimal first version.
* [Build plan v2](plan-v2.md) - Unified double-entry-lite ledger (Accounts, Cards, EMIs, IOUs), Monthly/Financial-Year insights, Room v4 `MIGRATION_3_4`, mandatory Class A SQLCipher encryption, and shared `ks-utility` AppLock (`D58`, approved spec; implementation paused).
* [Per-platform optimization plan](plan-per-platform.md) - How the one KS Expense Manager build, the Android phone app, is made the best it can be on Android, with an audit of the build today and what changes, keeping dependencies to the minimum.
* [Google Play](google-play.md) - What KS Expense Manager needs on Google Play, what is ready in the repository, and the steps the owner does in the Play Console.
* [App updates](app-updates.md) - How KS Expense Manager tells the user how to get a newer version without any network access, following the suite's app-update behaviour within its offline rule.

# Policies

* [Constraints](constraints.md) - The constraints every change to KS Expense Manager must keep.
* [Dependencies](dependencies.md) - Third-party dependencies are kept to the minimum; the order of preference and what must be reported for each new one.
