# Elio POS

Open [index.html](index.html) in Microsoft Edge or Chrome for a trial. For everyday use, keep the register under one stable browser origin and in one dedicated browser profile. If replacing an existing Elio POS, serve the new file at the same origin and open it in the same profile so it can upgrade the existing database. Moving to another browser or changing the origin requires a register backup and restore from the upgraded app.

## Set up the register

1. On a fresh register, sign in with code **100** and password **100**. The admin panel opens after sign-in. Use these initial credentials only for the preview. The admin account’s **Edit** action can set a different password.
2. Under **Admin panel → Register setup**, enter the business name and your sales tax rate. The register uses USD and applies one rate to taxable products. Use a tax-exempt flag on a product where appropriate. Use **Add server** to assign each server a numeric code, name, and password. Use **Edit** to reset a password or **Disable** to revoke access.
3. Add products under **Inventory**. Set the selling price and opening stock. Add a barcode or SKU if applicable. With the register search field focused, a scanner that types the barcode and sends Enter adds the exact match to the order.
4. Run a sample cash sale, print its receipt, and record a refund. Check inventory and the **Daily close** figures before starting service.

## Run a shift

- **Retail** is the default. For restaurant tickets, select **Dine-in** and enter a table number, or select **Takeaway** and enter a name if needed. Use **Hold** and **Tickets** to park and resume orders. **Send to kitchen** saves a ticket that can be printed from the browser. A changed order produces a revised ticket for the kitchen to replace the previous copy.
- For cash sales, enter the cash tendered or use **Exact cash**. For card and mobile payments, complete the payment on your external terminal, then confirm it on the register and record its reference.
- To refund a sale, find it under **Orders**, choose **Refund**, enter the reason, and confirm that the money has been returned. Choose whether to return items to stock. This workflow records full refunds.
- Use **Daily close** to compare cash, card, and mobile totals. Enter the opening float and the counted drawer cash to record the variance. The date follows the device’s local time. Export sales and refunds as CSV for reconciliation.
- Download a register backup from **Setup** at the end of each shift and keep it somewhere separate from the register. Restore replaces the saved register data in the current profile.

## Deployment scope

This preview is designed for a single register. Browser storage contains sales, inventory, and salted password hashes. The role controls run in the browser. A shared or production deployment requires server-side authentication and authorization, protected storage, and a terminal integration if the POS should initiate payments. Register backups include account records and should be kept in a restricted location. Receipt and kitchen printing use the browser print dialog.
- Each server signs in with their own code and password. The register assigns sales and held tickets to the signed-in server and keeps each server’s unfinished order separate on that browser tab. Admins can see all held tickets and use **Server sales** to review sales and refunds by employee and date.
