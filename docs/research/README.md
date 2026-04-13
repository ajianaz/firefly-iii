# Firefly III - Research Documentation

Dokumentasi riset arsitektur project Firefly III untuk keperluan refactoring dan penambahan RBAC per account/wallet.

## Daftar Dokumen

| # | File | Topik |
|---|------|-------|
| 01 | [01-overview.md](01-overview.md) | Project overview, tech stack, directory structure, design patterns |
| 02 | [02-database-models-relations.md](02-database-models-relations.md) | 51 model, relationships, enums, pivot tables, ER map |
| 03 | [03-api-architecture.md](03-api-architecture.md) | API routes, controllers, middleware, transformers, auth |
| 04 | [04-auth-rbac.md](04-auth-rbac.md) | Auth guards, two-tier role system, user groups, enforcement |
| 05 | [05-refactor-notes-rbac-wallet.md](05-refactor-notes-rbac-wallet.md) | Gap analysis, RBAC per account proposal, phased strategy |

## Temuan Kunci

- **UserGroup** adalah unit scoping utama — semua data milik group, bukan user langsung
- **RBAC sudah ada** di level group (22 permissions), tapi **belum ada di level account**
- **Account saat ini single-owner** (`user_id`), tidak ada sharing mechanism
- **Tidak ada Laravel Policies** — authorization manual via traits
- **Tidak ada API scopes** — token OAuth full access ke semua data group

## Proposal Refactor: RBAC per Wallet

1. Tabel baru `account_members` (account_id, user_id, account_role)
2. Enum `AccountRoleEnum`: VIEWER, REPORTER, CONTRIBUTOR, MANAGER, CO_OWNER, OWNER
3. Laravel Policies untuk Account dan Transaction
4. Phase implementation: Foundation → Authorization → Scoping → API Scopes → Notifications
