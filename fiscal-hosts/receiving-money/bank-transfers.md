---
description: >-
  With manual bank transfers, contributors can send money directly to a Fiscal
  Host's bank account without using a payment processor.
icon: money-bill-transfer
---

# Bank Transfers

Hosts can set up manual bank transfers in order to receive money directly in their bank accounts (via bank transfer).&#x20;

You can enable manual bank transfers by completing the following instructions:

1. Navigate to your Fiscal Host Dashboard > Settings > Receiving Money
2. Under Manual Payments > Bank Transfers, click “Add bank details”
3. Follow the directions on the page to add a **Bank Account Name**, your bank account details and the instructions that will be emailed to contributors when they initiate a manual bank payment.&#x20;

### Payment reference

Each bank transfer method has a **Payment reference** template: the reference contributors are asked to include with their transfer. It defaults to `{contributionId}` (the unique numeric ID of the contribution) and can be up to 140 characters long. You can use these variables in it:

* `{contributionId}`: the unique numeric ID of the contribution
* `{amount}`: the contribution amount
* `{collective}`: the slug (short URL name) of the Collective receiving the funds

For example, `{collective} donation {contributionId}` gives a reference such as `example-collective donation 76400`. The dialog shows a preview of the resolved reference, and a warning (saving is not blocked) when it contains characters outside the SEPA character set, which some banks reject.

In your instructions, use `{reference}` to show the resolved payment reference. `{collective}` is always the Collective's slug, in the instructions and in pending contribution emails as well.

The reference is stored on the contribution: you can search incoming contributions by payment reference and see it in the contribution details.

Financial Contributors will then be able to select this bank transfer option as a payment method. It is listed under the Bank Account Name you entered (for example, "Bank Transfer (EUR)"). After completing the donation, they will automatically be emailed the instructions you specified outlining how to manually complete the transaction, this includes a unique transaction identifier (order reference).

They then proceed to make the payment, using the payment reference.

### EPC QR code (EUR SEPA)

When your bank account has **IBAN and BIC** configured and the contribution is in **EUR**, contributors also see a **Scan to pay** EPC QR code on the contribution success page. The emailed instructions contain the text instructions only.

The QR code encodes payee, IBAN, BIC, amount, and order reference for compatible European banking apps. Scanning pre-fills a SEPA credit transfer in many mobile banking apps.

EPC QR codes appear only for EUR transfers when IBAN and BIC are present. If the payment reference is longer than 140 characters, no QR code is shown and contributors are asked to enter the reference manually. Other currencies or incomplete bank details show text instructions only.

This contribution shows up in your Dashboard under **Incoming Money > Incomplete Contributions**, with the **Pending** status. It shows the amount, the contributor, and the unique ID code (order#).

Once the money has been received in the Host's bank account, an admin of the Host will be able to match the transactions and click **Add received funds** (or **Mark as completed** on the contribution page). The funds will be added to the collective's budget and the contributor will automatically receive a receipt by email.&#x20;

If a pending transfer is cancelled, click **Expire** (or **Mark as expired** on the contribution page) to mark it as expired. Otherwise it will automatically expire two months after it was created. Expired contributions can still be found under the **Expired** tab of Incomplete Contributions. <br>
