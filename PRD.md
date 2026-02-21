RD — BudgetFam Desktop

Version: 1.0
Target platform: Windows 10/11 (x64)
Runtime: Electrobun
Database: SQLite (local file)
UI: React + TypeScript
Charts: Apache ECharts
Excel import: SheetJS
Architecture: local-first, offline-first

1. Objectif produit

Application desktop locale de gestion de budget familial avec :

comptes utilisateurs locaux multiples

budgets individuels et partagés

import Excel transactions

visualisation analytique

stockage local persistant

fonctionnement offline complet

Contraintes :

aucune dépendance cloud

aucune connexion internet requise

deterministic behavior

zero data loss guarantee

2. Architecture système
2.1 Overview
Electrobun Main Process
│
├── SQLite Database Engine
├── File System Access
├── RPC Bridge
│
Renderer (React UI)
│
├── Pages
├── Components
├── Charts (ECharts)
└── Excel Import Parser

Communication via RPC typé.

2.2 File structure
BudgetFam/
│
├── main/
│   ├── main.ts
│   ├── database.ts
│   ├── rpc.ts
│   └── config.ts
│
├── renderer/
│   ├── app/
│   ├── pages/
│   ├── components/
│   ├── charts/
│   ├── services/
│   └── types/
│
├── shared/
│   ├── types.ts
│   └── schema.ts
│
└── data/
    └── budgetfam.db

Database path configurable.

Default path:

%USERPROFILE%\Documents\BudgetFam\budgetfam.db
3. Database schema (SQLite)

Strict schema. No dynamic columns.

3.1 users
users
------

id TEXT PRIMARY KEY
name TEXT NOT NULL
created_at INTEGER NOT NULL
is_active INTEGER NOT NULL
3.2 accounts

Financial accounts (bank, cash, etc)

accounts
--------

id TEXT PRIMARY KEY
user_id TEXT NOT NULL
name TEXT NOT NULL
type TEXT NOT NULL
created_at INTEGER NOT NULL

FOREIGN KEY(user_id) REFERENCES users(id)

type enum:

checking
savings
cash
shared
3.3 categories
categories
----------

id TEXT PRIMARY KEY
name TEXT NOT NULL
parent_id TEXT NULL
created_at INTEGER NOT NULL

Hierarchical categories supported.

Example:

Food
  ├─ Groceries
  └─ Restaurant
3.4 transactions

Core financial table.

transactions
------------

id TEXT PRIMARY KEY
account_id TEXT NOT NULL
user_id TEXT NOT NULL

date INTEGER NOT NULL
amount REAL NOT NULL

category_id TEXT NULL

description TEXT NULL

import_hash TEXT NULL

created_at INTEGER NOT NULL

amount rules:

positive = income
negative = expense
3.5 projects (shared budgets)

Example: vacation, renovation

projects
--------

id TEXT PRIMARY KEY
name TEXT NOT NULL
created_at INTEGER NOT NULL
3.6 project_members
project_members
---------------

project_id TEXT NOT NULL
user_id TEXT NOT NULL

PRIMARY KEY(project_id, user_id)
3.7 project_transactions
project_transactions
--------------------

project_id TEXT NOT NULL
transaction_id TEXT NOT NULL

PRIMARY KEY(project_id, transaction_id)
4. Excel import system

Library: SheetJS

Supported formats:

.xlsx
.xls
.csv
4.1 Import pipeline

Steps:

user selects file

parse rows

normalize rows

detect duplicates

insert transactions

4.2 Expected columns (flexible mapping)

Minimum required:

date
amount
description

Optional:

category
account
4.3 Duplicate detection

Hash formula:

hash = sha256(date + amount + description)

Stored in:

transactions.import_hash

If exists → skip

Deterministic behavior.

5. Core features
5.1 User management

Capabilities:

create user

select active user

deactivate user

Constraints:

no deletion (soft deactivate only)

5.2 Account management

User can:

create account

assign account type

view balance

Balance computed dynamically:

SUM(transactions.amount)
GROUP BY account_id

No cached balance.

5.3 Transaction management

User can:

create transaction

edit transaction

delete transaction

All operations atomic.

5.4 Shared project budgets

User can:

create project

add members

attach transactions

Project balance:

SUM(project_transactions.amount)
6. UI pages
6.1 Dashboard page

Purpose:

global overview

KPIs:

Total balance
Monthly income
Monthly expenses
Net monthly savings

Charts:

Monthly balance evolution
Expenses by category
Income vs expenses

Library:

ECharts

6.2 Transactions page

Table view:

Columns:

date
description
category
account
amount

Features:

sort
filter
search
edit
delete

Pagination required.

6.3 Accounts page

Displays:

account list
balance per account
6.4 Projects page

Displays:

projects
members
budget
expenses
remaining budget
6.5 Import page

User flow:

Select file
Preview rows
Confirm import
Import report

Report includes:

rows imported
rows skipped
errors
7. RPC API (main → renderer)

Deterministic RPC interface.

Users
createUser(name)
getUsers()
setActiveUser(userId)
Accounts
createAccount(userId, name, type)
getAccounts(userId)
Transactions
createTransaction(tx)
updateTransaction(tx)
deleteTransaction(txId)
getTransactions(filters)
Import
importExcel(fileBuffer)
Projects
createProject(name)
addProjectMember(projectId, userId)
attachTransaction(projectId, transactionId)
8. Determinism requirements

Mandatory:

no randomness

no implicit ordering

all queries ordered explicitly

Example:

ORDER BY date DESC, id DESC
9. Performance requirements

Target dataset:

100,000 transactions

Performance targets:

dashboard load < 300 ms
transaction query < 200 ms
import 10,000 rows < 2 seconds

Indexes required:

transactions(user_id)
transactions(account_id)
transactions(date)
transactions(import_hash)
10. Error handling

Never crash renderer.

Errors handled via:

RPC error return

Example:

{
  success: false,
  error: "DUPLICATE_TRANSACTION"
}
11. Security model

Local only.

No network.

Data protected by:

OS file permissions.

Optional future:

database encryption.

12. Build requirements

Target output:

single executable Windows

Electrobun build.

Includes:

renderer bundle
main bundle
database init
13. Future extensibility (not in v1)

Reserved features:

recurring transactions
bank API sync
multi-device sync
export Excel
budget limits
notifications

Not implemented in v1.

14. Definition of done

App is complete when:

user can create accounts

user can import Excel

transactions persist after restart

dashboard displays correct analytics

shared projects functional

no crashes

15. Implementation priority order

Agents must implement in this exact order:

SQLite schema

RPC layer

User system

Account system

Transaction system

Excel import

Dashboard analytics

Projects system

UI polish

Packaging

16. Strict technical constraints

Agents MUST:

use TypeScript everywhere

use SQLite only

use ECharts only

use SheetJS only

use Electrobun only

Agents MUST NOT:

use three.js

use cloud services

use network calls

use random UUID generators without deterministic fallback