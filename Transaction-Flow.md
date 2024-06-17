### Overview

This document outlines the Transaction management system designed for NimbusPay, detailing the processes involved in cash-in and cash-out transactions within the platform. NimbusPay utilizes a account system to manage funds, ensuring secure and efficient financial operations.

### Cash-In Flow

**Part 1: Movement of Money from External Account to "Parent" Account**

- **Action:** Real-time transfer of funds from an external account to "Parent" account.
- **Logging:** Recorded in the "AcctReceivablesLog" audit table with an INSERT operation.
- **Update:** Reflects an increment in the "Account Receivables" virtual account.

**Part 2: Transfer from "Account Receivables" to "Consumer Account"**

- **Action:** Near real-time transfer from the "Account Receivables" virtual account to the "Consumer Account" virtual account.
- **Logging:** Logged in the "Ledger" audit table with an INSERT operation.
- **Updates:**
  - Decrease in the "Account Receivables" virtual account.
  - Increase in the "Consumer Account" virtual account.
- **Materialized View:** Refreshes the "Available Balance" view to reflect the updated balances.

### Cash-Out Flow

**Part 1: Transfer from "Consumer Account" to "Account Payable"**

- **Action:** Real-time transfer from the "Consumer Account" virtual account to the "Account Payable" virtual account.
- **Logging:** Recorded in the "Ledger" audit table with an INSERT operation.
- **Updates:**
  - Decrease in the "Consumer Account" virtual account.
  - Increase in the "Accounts Payable" virtual account.
- **Materialized View:** Refreshes the "Available Balance" view to reflect the updated balances.

**Part 2: Movement of Money from "Parent" Account to External Account**

- **Action:** Near real-time transfer from GitHub's "Parent" account to an external account.
- **Logging:** Logged in the "AcctPayableLog" audit table with an INSERT operation.
- **Update:** Reflects a decrement in the "Account Payable" virtual account.

### Use Cases

1. **Cash-In Flow:**
   - $500 is transferred from the client's external account to Our account.
   - "AcctReceivablesLog" records the transaction.
   - The "Account Receivables" account increases by $500.
   - Funds are then transferred from "Account Receivables" to the "Consumer Account".
   - "Ledger" logs this transfer.
   - "Account Receivables" decreases by $500, and "Consumer Account" increases by $500.
   - The "Available Balance" materialized view updates to show the adjusted balances.

2. **Cash-Out Flow:**
   - The User decides to withdraw $300 to cover expenses.
   - $300 is transferred from the "Consumer Account" to the "Account Payable".
   - "Ledger" logs the transaction.
   - "Consumer Account" decreases by $300, and "Account Payable" increases by $300.
   - The "Available Balance" materialized view updates accordingly.
   - NimbusPay initiates a transfer of $300 from its "Payble" account to the external bank account.
   - "AcctPayableLog" records this external transfer.
   - The "Account Payable" virtual account decreases by $300.

This cash management system ensures GitHub's financial operations are secure, efficient, and transparent, supporting both inbound payments and outbound withdrawals effectively.
