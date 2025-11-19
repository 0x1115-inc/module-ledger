[Home] / [Technical] / [Entities]

---
# Entities

## Introduction
This document provides an overview of entities within the context of ledger accounting module. Entities represent distinct objects or concepts that are relevant to the accounting system. 

## Key Entities

### Assets
Assets represent for resources type entities that hold value and are owned by an individual or organization. Examples of asset entities include Cash, Accounts Receivable, and Inventory.

```puml
interface IAsset {
    +getId(): UUID
    +getCode(): String
    +getType(): AssetType
    +getPrecision(): Int
  }

class AssetEntity {
    +id: UUID
    +code: String
    +type: AssetType
    +name: String
    +precision: Int
}
enum AssetType {
    FIAT
    CRYPTO
    COMMODITY
}
```

### Accounts
Accounts are fundamental entities in the accounting system. They categorize financial transactions and help in organizing the ledger. Common account types include:
- **Assets**: Resources owned by the entity (e.g., Cash, Accounts Receivable).
- **Liabilities**: Obligations owed to others (e.g., Accounts Payable, Loans).
- **Equity**: Owner's interest in the entity (e.g., Common Stock, Retained Earnings).
- **Revenue**: Income generated from business activities (e.g., Sales, Service Income).
- **Expenses**: Costs incurred in the process of earning revenue (e.g., Rent, Utilities).

```puml
interface ILedgerAccount {
    +getId(): UUID
    +getOwnerId(): UUID
    +getOwnerType(): OwnerType
    +getAssetCode(): String
    +getAccountType(): LedgerAccountType
}

enum OwnerType {
    USER
    ORGANIZATION
}

enum LedgerAccountType {
    ASSET
    LIABILITY
    EQUITY
    REVENUE
    EXPENSE
}

class LedgerAccountEntity {
    +id: UUID
    +owner_type: OwnerType
    +owner_id: UUID
    +asset_id: UUID
    +account_type: LedgerAccountType
    +created_at: DateTime
}
```

### Transactions
Transactions represent financial events that affect accounts. Each transaction involves at least two accounts, following the double-entry bookkeeping principle of debits and credits.

```puml
interface ILedgerTransaction {
    +getId(): UUID
    +getType(): LedgerTransactionType
    +getReferenceType(): String
    +getReferenceId(): UUID
}

class LedgerTransactionType {
    +id: UUID
    +code: String
    +name: String
}

class LedgerTransactionEntity {
    +id: UUID
    +type: LedgerTransactionType
    +reference_type: String
    +reference_id: UUID
    +status: LedgerTransactionStatus
    +created_at: DateTime
}

enum LedgerTransactionStatus {
    PENDING
    COMPLETED
    FAILED
}
```

### Entries
Entries are the individual records of debits and credits associated with a transaction. Each entry specifies the account affected, the amount, and whether it is a debit or credit.

```puml
interface ILedgerEntry {
    +getId(): UUID
    +getTransactionId(): UUID
    +getAccountId(): UUID
    +getDirection(): EntryDirection
    +getAmount(): Decimal
  }

class LedgerEntryEntity {
    +id: UUID
    +ledger_account_id: UUID
    +transaction_id: UUID
    +direction: EntryDirection
    +amount: Decimal
    +created_at: DateTime
}

enum EntryDirection {
    DEBIT
    CREDIT
}
```

### Balance Snapshot
A balance snapshot captures the state of an account or a set of accounts at a specific point in time. It is useful for generating reports and analyzing financial health.

```puml
interface IBalance {
    +getAccountId(): UUID
    +getAvailable(): Decimal
    +getLocked(): Decimal
  }

class BalanceSnapshotEntity {
    +id: UUID
    +ledger_account_id: UUID
    +available_balance: Decimal
    +locked_balance: Decimal
    +updated_at: DateTime
}
```


## Relationships Between Entities
- **Transactions and Accounts**: Each transaction affects multiple accounts through entries.
- **Entries and Accounts**: Each entry is linked to a specific account, indicating whether it is a debit or credit.
- **Balance Snapshots and Accounts**: Balance snapshots summarize the balances of accounts at a given time.


## Reference
- [UML Diagrams for Accounting Systems](https://www.uml-diagrams.org/accounting-system.html)
- [Double Entry Bookkeeping](double-entry.md)   