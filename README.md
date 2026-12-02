# Broker Client Onboarding

An Odoo 19 Community module that refuses live-account funding until KYC is approved, and writes every decision to a log nobody can edit.

## Overview and key features

The installable addon is `broker_client_onboarding`. It depends only on `base`, `mail`, and `contacts`. Accounting is not required. Balances live on the trading account and come from settled money movements.

- Trader and introducing-broker profiles, demo and live trading accounts, and risk levels that cap leverage and how much money can move.
- KYC needs an approved identity document and an approved proof of address, both in date. The person who uploaded a document cannot approve it. Expired documents suspend live accounts.
- A deposit or withdrawal can be submitted only on an active live account whose owner has approved KYC. The request is checked against the single-transaction cap, the available balance, and the daily withdrawal limit.
- Amounts above the risk level's second-approval threshold need two approvals: Compliance, then a Finance Manager. The requester cannot approve their own request, and the same person cannot approve twice.
- Every submit, review, approval, rejection, expiry, completion, and cancellation is written to `broker.approval.log`. Rows cannot be edited or deleted, including by the administrator.
- A settled deposit accrues an introducing-broker commission. A per-lot plan accrues when a trade is recorded on a live account.

## System architecture and tech stack

| Piece | Choice |
| --- | --- |
| Application | Odoo 19 Community, Python, XML |
| Data | PostgreSQL 15 |
| Local run | Docker Compose, images `odoo:19.0` and `postgres:15` |
| Access | Back Office, Compliance Officer, Finance Manager, Broker Administrator |

## Visual preview

The module README walks a demo database screen by screen: an approved trader, one still in review, one rejected, a funded live account, a deposit waiting on a second approval, and the approval log. Those form views are the screenshots worth adding here.

## Local setup and installation

From this directory:

```bash
docker compose up -d
```

Open http://localhost:8069, create a database with Demo data ticked, and install **Broker Client Onboarding** from Apps.

The database user and password in `compose.yaml` are the local Odoo defaults (`odoo` / `odoo`). Do not reuse them anywhere else.

On an existing Odoo 19 install:

```bash
odoo-bin -d brokerage --addons-path=/path/to/odoo/addons,/path/to/broker-client-onboarding -i broker_client_onboarding --with-demo
```

Odoo 19 does not load demo data unless you pass `--with-demo`.

Tests:

```bash
odoo-bin -d test_db --addons-path=/path/to/odoo/addons,/path/to/broker-client-onboarding -i broker_client_onboarding --test-enable --stop-after-init
```

Roles, menus, and the click-through of the sample clients are in [broker_client_onboarding/README.md](broker_client_onboarding/README.md).
