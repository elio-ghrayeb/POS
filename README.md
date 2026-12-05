# Elio POS

Elio POS is a single-register browser preview for stores and restaurants. It handles staffed checkout, product inventory, dine-in and takeaway tickets, refunds, and end-of-day reconciliation. The entire application is in [`index.html`](index.html) and runs without a build step or backend.

## Quick start

1. Download [`index.html`](index.html) from GitHub using **Download raw file**, then open it in a current version of Microsoft Edge or Chrome.
2. On a fresh register, sign in as the preview administrator with code **`100`** and password **`100`**. The admin panel opens automatically. To replace this password, select **Edit** on the Administrator account.
3. Open **Admin panel → Register setup** and enter your business name and sales tax rate. Enter `0` if you do not collect sales tax. The register uses USD and applies one rate to taxable items after discounts. Mark exempt products in **Inventory**.
4. Use **Inventory** to add products, prices, categories, opening stock, and optional barcodes or SKUs. Use **Admin panel → Add server** to assign each employee a unique numeric code and password.
5. Run a test sale, print its receipt, record a refund, and verify the inventory and drawer totals.

For step-by-step shift instructions, see the [Operator Guide](Operator%20Guide.md).

## Staff access

| Role | Access |
| --- | --- |
| Administrator | Create, edit, enable, and disable server accounts. Review sales by employee and date, see all held tickets, manage products and stock, record refunds, apply discounts, add custom items, reconcile the drawer, and manage register backups. |
| Server | Ring up orders, hold and resume their own tickets, send orders to the kitchen, record payments, and print the current receipt. Sales and tickets are attributed to the signed-in employee. |

Each server’s unfinished order stays separate in the current browser tab. Staff passwords are salted and hashed in browser storage. The preview enforces permissions in the browser.

## Shift workflows

- **Retail checkout** — Search by name or category, or focus the search field and scan a barcode using a scanner that types the code followed by Enter. The register rechecks stock when payment is recorded and saves the receipt and stock deductions together.
- **Restaurant orders** — Select **Dine-in** or **Takeaway**. Add a table number for dine-in or a name for takeaway. Use **Hold** to park an order and **Tickets** to resume it. **Send to kitchen** creates a printable ticket. Changes can be sent as a numbered revision for the kitchen to replace the previous copy.
- **Payments and receipts** — Enter the cash received or select **Exact cash**. For card or mobile, complete the transaction on the external terminal, then record the approved transaction reference in the POS. Use the browser print dialog for customer receipts and kitchen tickets.
- **Refunds and inventory** — Record a full refund from **Orders** after returning the money. Enter the reason and choose whether to put the items back into stock. Inventory counts record an adjustment reason. View the movement history from **Register setup**.
- **Daily close** — Pick a business date, review sales and refunds by payment method, and enter the opening float and counted drawer cash to record any difference. Dates follow the device’s local time. Export sales and refunds as CSV for reconciliation.

## Storage, upgrades, and backups

Sales, inventory, staff accounts, and register settings are stored in IndexedDB for the browser profile and origin. Use the same browser profile and origin when upgrading an existing installation. The current app upgrades the previous IndexedDB schema in place.

Download a JSON backup from **Admin panel → Register setup** regularly. Backups include staff account records and should be kept in a restricted location. Use **Restore a register backup on this device** to move or recover a register. Restore replaces the saved register data in the current profile. Clearing browser site data or using a different profile can make existing records unavailable until you restore a backup.

## Deployment scope

This repository contains a downloadable preview for one register. It has no shared database, live deployment, or integrated payment processing. A production or multi-register deployment needs server-side authentication and authorization, a central database with managed backups, and a payment integration if the POS will initiate transactions. Replace the default admin password before service and verify the receipt, tax, printer, and terminal setup for your business.
