---
type: Plan
title: KS Expense Manager v2 — Unified Ledger, Cards, EMIs, IOUs & Class A Security
description: Complete v2 specification upgrading Room DB v3 to v4 (MIGRATION_3_4), preventing double-counting across Credit Cards/EMIs/IOUs, enforcing Class A SQLCipher encryption, extracting ks-vault AppLockGuard into ks-utility, and preserving zero-network MIT compliance.
tags: [plan, expense-manager, room, sqlcipher, applock, ks-utility, credit-card, emi, iou]
status: approved-spec
---

# Specification: `ks-expense-manager` (v2)

- **Repository:** `kumasumit/ks-expense-manager` (shared AppLock module in `kumasumit/ks-utility`, extracted from `ks-vault`)
- **Platform:** Android Phone (`minSdk = 26`, `compileSdk = 37`, `targetSdk = 37`), `applicationId = "com.ks.expense"` (`com.ks.expense.debug` / `.dev` for non-PROD)
- **Privacy & License:** MIT License; 100% offline-first; **zero `INTERNET` permission** enforced by Gradle `CheckNoInternet` on merged manifests; `android:allowBackup="false"`; zero ads, analytics, or crash-reporting SDKs.
- **Localization & Currency:** Generated exclusively from `mobile/android/src/main/lang/en.json` and `mobile/android/src/main/lang/hi.json` via `ks-utility`'s `lang.mjs` (Latin digits via `Intl` / `Locale`); default currency `"INR"` (`₹`), multi-currency preserved (`amount_minor: Long`, `currency: String`).

---

## 1. Tech Stack & Approved Dependencies (Minimal Additions)

Preserves existing Kotlin, Jetpack Compose Material 3, Room 2.8.5 (KSP), `kotlinx-serialization-core`, and `ks-utility` (`includeBuild("ks-utility/kotlin")`), plus three owner-approved additions (`D58`):

| Artifact (in `gradle/libs.versions.toml`) | Reason | Note |
|---|---|---|
| `net.zetetic:sqlcipher-android` | Class A SQLite database encryption at rest (mandatory per `KS-Suite/specs/architecture-standards.md`) | Paired with `AndroidKeystoreKeyWrapper` |
| `androidx.biometric:biometric` | Native `BiometricPrompt` overlay for PIN / Pattern unlock | Same library already used in `ks-vault` |
| `androidx.work:work-runtime-ktx` | Offline daily WorkManager checks for due Credit Card bills, EMIs, and IOUs | Zero network constraints |

**Explicitly Omitted (YAGNI / Minimal APK):** No `NavigationCompose` (use lightweight Compose state enum/sealed tab state) and no `DataStore` (reuse existing settings store + Keystore-wrapped `EncryptedPrefs` / JSON config, keeping APK < 5 MB).

---

## 2. Room Database v4 Schema & Non-Destructive Upgrade (`MIGRATION_3_4`)

`ks-expense-manager` `android-v0.5.4` is currently on **Room version 3** (`category`, `expense`, `budget`, `recurring_rule` in `schemas/1.json..3.json`). Version 2 upgrades to **Room version 4** with `exportSchema = true` and a transactional `MIGRATION_3_4` + `MigrationTest`:

1. Create `accounts`, `credit_card_meta`, `emi_plans`, and `transactions` tables.
2. Seed default primary account (`id = "cash_default"`, `name = "Cash / Primary"`, `type = "CASH"`, `opening_balance_minor = 0`, `currency = "INR"`).
3. Migrate all legacy `expense` rows (and preserve `category`, `budget`, `recurring_rule` and `ks-tv-launcher` CSV import compatibility) into `transactions` with `tx_type = 'EXPENSE'`, `counts_toward_spend = 1`, `account_id = 'cash_default'`, deriving `year_month` and `financial_year` from `occurred_at` in the device `ZoneId`.
4. Drop legacy `expense` only after row-count verification in the migration transaction (or mark deprecated cleanly inside the transaction).

### Unified Double-Entry-Lite Ledger (`TxType` Matrix)

Every balance is **derived deterministically by indexed SQL `SUM`** over `opening_balance_minor + transactions` (never a mutable cached `balance` column, preventing drift on edit/delete):

| `TxType` | Source -> Target | `countsTowardSpend` | Effect on Account Balances & Analytics |
|---|---|---|---|
| `EXPENSE` | `BANK_UPI` / `CASH` / `CREDIT_CARD` -> `null` | `true` | Reduces Cash/Bank or increases Card debt; adds to Monthly/Yearly Spend on swipe date |
| `CARD_REFUND` | `null` -> `CREDIT_CARD` | `true` (negative offset) | Reduces Card debt; offsets Monthly/Yearly Spend |
| `INCOME` | `null` -> `BANK_UPI` / `CASH` | `false` | Increases Bank/Cash inflow; excluded from Spend |
| `TRANSFER` | `Account A` -> `Account B` | `false` | Moves funds between own accounts; Spend neutral |
| `IOU_LENT` | `BANK_UPI` / `CASH` -> `PERSON_IOU` | `false` | Deducts Bank/Cash; increases "To Collect" receivable |
| `IOU_REPAID` | `PERSON_IOU` -> `BANK_UPI` / `CASH` | `false` | Reduces "To Collect"; restores Bank/Cash |
| `IOU_BORROWED` | `PERSON_IOU` -> `BANK_UPI` / `CASH` | `false` | Increases Bank/Cash; increases "You Owe" payable |
| `IOU_REPAID_BY_ME` | `BANK_UPI` / `CASH` -> `PERSON_IOU` | `false` | Deducts Bank/Cash; reduces "You Owe" payable |
| `IOU_WRITEOFF` | `PERSON_IOU` -> `null` | `true` | Converts unrecovered loan into Loss/Gift Spend |
| `CARD_BILL` | `BANK_UPI` / `CASH` -> `CREDIT_CARD` | `false` | Reduces Bank/Cash & Card unpaid due; **never** double-counted as Spend |
| `EMI_PAYMENT` | `BANK_UPI` / `CREDIT_CARD` -> `null` | `true` | Increments `paid_months`; counts once toward Monthly/Yearly Spend AND Credit Card bill (never log an upfront `EXPENSE` for an EMI purchase) |

### Room Entities (v4)

```kotlin
enum class AccountType { BANK_UPI, CASH, CREDIT_CARD, PERSON_IOU }
enum class TxType {
    EXPENSE, CARD_REFUND, INCOME, TRANSFER,
    IOU_LENT, IOU_REPAID, IOU_BORROWED, IOU_REPAID_BY_ME, IOU_WRITEOFF,
    CARD_BILL, EMI_PAYMENT
}
enum class EmiStatus { ACTIVE, COMPLETED, FORECLOSED }

@Entity(tableName = "accounts")
data class AccountEntity(
    @PrimaryKey val id: String,
    val name: String,
    val type: AccountType,
    val currency: String = "INR",
    @ColumnInfo(name = "opening_balance_minor") val openingBalanceMinor: Long = 0L,
    @ColumnInfo(name = "contact_note") val contactNote: String? = null,
    @ColumnInfo(name = "is_archived") val isArchived: Boolean = false,
    @ColumnInfo(name = "created_at_epoch_ms") val createdAtEpochMs: Long,
)

@Entity(
    tableName = "credit_card_meta",
    foreignKeys = [ForeignKey(entity = AccountEntity::class, parentColumns = ["id"], childColumns = ["account_id"], onDelete = ForeignKey.CASCADE)],
)
data class CreditCardMetaEntity(
    @PrimaryKey @ColumnInfo(name = "account_id") val accountId: String,
    @ColumnInfo(name = "credit_limit_minor") val creditLimitMinor: Long,
    @ColumnInfo(name = "statement_day") val statementDay: Int, // clamped 1..28
    @ColumnInfo(name = "due_day") val dueDay: Int,             // clamped 1..28 (rolls to next month if <= statementDay)
)

@Entity(
    tableName = "emi_plans",
    indices = [Index("source_account_id"), Index("status")],
)
data class EmiPlanEntity(
    @PrimaryKey val id: String,
    val title: String,
    @ColumnInfo(name = "source_account_id") val sourceAccountId: String,
    val currency: String = "INR",
    @ColumnInfo(name = "principal_minor") val principalMinor: Long,
    @ColumnInfo(name = "annual_interest_bps") val annualInterestBps: Int,
    @ColumnInfo(name = "emi_amount_minor") val emiAmountMinor: Long,
    @ColumnInfo(name = "total_months") val totalMonths: Int,
    @ColumnInfo(name = "paid_months") val paidMonths: Int,
    @ColumnInfo(name = "debit_day") val debitDay: Int, // clamped 1..28
    @ColumnInfo(name = "next_due_epoch_day") val nextDueEpochDay: Long,
    @ColumnInfo(name = "auto_log_on_due") val autoLogOnDue: Boolean = false,
    val status: EmiStatus = EmiStatus.ACTIVE,
)

@Entity(
    tableName = "transactions",
    indices = [
        Index("epoch_day"), Index("year_month"), Index("financial_year"),
        Index("account_id"), Index("target_account_id"), Index("category_id"),
        Index("counts_toward_spend"), Index("currency"),
    ],
)
data class TransactionEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "tx_type") val txType: TxType,
    @ColumnInfo(name = "amount_minor") val amountMinor: Long,
    val currency: String = "INR",
    @ColumnInfo(name = "account_id") val accountId: String,
    @ColumnInfo(name = "target_account_id") val targetAccountId: String? = null,
    @ColumnInfo(name = "category_id") val categoryId: Long? = null,
    @ColumnInfo(name = "emi_plan_id") val emiPlanId: String? = null,
    @ColumnInfo(name = "counts_toward_spend") val countsTowardSpend: Boolean,
    @ColumnInfo(name = "occurred_at_ms") val occurredAtMs: Long,
    @ColumnInfo(name = "epoch_day") val epochDay: Long,
    @ColumnInfo(name = "year_month") val yearMonth: String,         // Derived ONLY by TransactionRepository: "YYYY-MM"
    @ColumnInfo(name = "financial_year") val financialYear: String, // Derived ONLY by TransactionRepository: "FY2026-27"
    val note: String? = null,
    @ColumnInfo(name = "created_at_epoch_ms") val createdAtEpochMs: Long,
)
```

`TransactionRepository` alone computes `(epochDay, yearMonth, financialYear)` from `occurredAtMs` and `ZoneId.systemDefault()` on both **insert and update**, so edited dates never leave stale monthly/FY analytics buckets.

---

## 3. Domain Calculation Rules (Pure Kotlin, 100% JVM Tested)

1. **Credit Card Billing Cycle (`CreditCardCycleEngine`):**
   - Resolve `lastClose` using `min(statementDay, month.lengthOfMonth())` relative to `today`.
   - Resolve `nextDueDate`: if `dueDay <= statementDay`, due date lies in **`lastClose.plusMonths(1)`**; otherwise same month as `lastClose`.
   - `allChargesUpToClose = sum(EXPENSE + EMI_PAYMENT on card where epochDay <= lastClose)`
   - `allCreditsAndBills = sum(CARD_BILL + CARD_REFUND on card across all time)`
   - **`billedUnpaidDue = max(0L, allChargesUpToClose - allCreditsAndBills)`** (preserves unpaid carry-over across cycles).
   - `totalCardOutstanding = max(0L, allChargesAllTime - allCreditsAndBills)`
   - `unbilledSpend = max(0L, totalCardOutstanding - billedUnpaidDue)`
   - `blockedEmiPrincipal = sum(remainingPrincipalMinor for ACTIVE EMIs whose sourceAccountId == card.id)`
   - **`creditUtilizationPct = ((totalCardOutstanding + blockedEmiPrincipal) * 100.0) / creditLimitMinor`**
2. **EMI Amortization & Reminders (`EmiAmortizationEngine`, `EmiAndDueReminderWorker`):**
   - Standard reducing-balance monthly formula when `annualInterestBps > 0`; `ceil(P / n)` when `0`.
   - Daily WorkManager check handles `nextDueEpochDay <= todayEpochDay` across missed-day catch-ups safely without duplicating installments (`emiPlanId + installmentIndex` uniqueness guard).
3. **Safe-to-Spend (`SafeToSpendCalculator`):**
   - `sum(BANK_UPI + CASH current balances) - sum(billedCardDues) - sum(active EMIs due within 30 days on non-card/unbilled cycles)` (grouped per currency, defaulting to INR).

---

## 4. Class A Encryption, Backups & Shared `ks-utility` Lock (`com.ks.utility.applock`)

- **Database Encryption & Migration:** Wrap random 256-bit SQLCipher key via `ks-utility` `AndroidKeystoreKeyWrapper`. On v3 -> v4 upgrade: export verified pre-migration snapshot first -> attach encrypted DB -> copy/verify row counts -> securely delete temporary plaintext DB (`expenses.db` WAL/SHM).
- **Portable Encrypted `.ksbackup` & CSV:** Encrypted backups use `ks-utility` `ChunkedAesGcm` + password KDF (cross-device restore without device Keystore) matching `.ksbackup` (`manifest.json`, encrypted DB, `settings.json`, `checksums.sha256`). Keep CSV export via Storage Access Framework.
- **Shared Lock Module (`ks-utility/kotlin/utility-applock-android` -> `com.ks:utility-applock-android`, package `com.ks.utility.applock`):**
  - Extract and consolidate `ks-vault`'s audited `LockScreens`, `AccessiblePatternPad`, `NoLearningKeyboard`, `Lockout`, and `BiometricGate` so `ks-vault` and `ks-expense-manager` share one audited module (zero custom package prefixes).
  - PIN (4/6-digit), Pattern (3x3, >= 4 nodes), optional `BiometricPrompt`, `FLAG_SECURE`, `ProcessLifecycleOwner` grace (`0s`, `30s`, `60s`, `300s`).
  - **PBKDF2WithHmacSHA256 >= 210,000 iterations** on `Dispatchers.Default`, constant-time `MessageDigest.isEqual`, zeroed `CharArray`/`IntArray`.
  - **Reboot-safe Lockout:** Persist `(bootCount = Settings.Global.BOOT_COUNT, lockoutUntilElapsed, failedAttempts)` through `utility-applock-android`, never a wall-clock time, so neither rebooting nor changing the clock clears an active cooldown.

---

## 5. Phased Execution Plan (For `android-phone` Worker Once Activated)

`ks-expense-manager` stays **paused (`D40`)** until explicitly activated by the owner.
- **Phase 1 (`ks-utility`):** Extract `com.ks:utility-applock-android` from `ks-vault` (with reboot-safe lockout & background KDF tests), add `specs/issues.md` in `ks-expense-manager`.
- **Phase 2 (`ks-expense-manager` Domain + DB):** Implement Room DB v4 (`MIGRATION_3_4` + `MigrationTest`), SQLCipher key wrapping, `CreditCardCycleEngine`, `EmiAmortizationEngine`, `SafeToSpendCalculator`, and 100% JVM unit tests.
- **Phase 3 (`ks-expense-manager` Compose UI + WorkManager + AVD):** Implement LockGate, Home/People/Cards&EMIs/Insights tabs, Quick-Add 2-tap sheet, EN/HI `lang/{en,hi}.json`, `.ksbackup`/CSV export, `EmiAndDueReminderWorker`, and verify via `./scripts/quiet-build.sh ./gradlew :mobile:android:testDebugUnitTest` + headless `scripts/test-android-bg.sh --avd phone`.
