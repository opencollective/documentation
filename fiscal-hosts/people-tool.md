---
description: >-
  The People tool is a fiscal host directory of individuals who interacted with
  your organization, with account details, KYC status, and financial history.
icon: users
---

# People Tool

The People tool lists individuals who have interacted with your fiscal host or organization: collective admins, contributors, expense submitters, and payees. Use it to review roles, KYC status, and financial activity in one place.

## Who can access it

The **People** section appears in the dashboard sidebar for accounts with money management (fiscal hosts and self-hosted organizations). It is not available for individual accounts or accountant-only roles.

Navigate to **Dashboard > People**.

## The People list

The page title is **People**, with the description "People that interacted with your organization."

### View tabs

Preset filters at the top of the list:

* **All**
* **Collective Admins**
* **Financial Contributors**
* **Expense Submitters**
* **Payees**
* **Blocked** - accounts blocked by your fiscal host. See [Blocking an Account](managing-your-collectives/blocking-an-account.md)

### Filters and sorting

Use the filter bar to narrow results:

* **Search** by name or email
* **Relation Type** - admin, contributor, expense submitter, payee, and other roles
* **Account** - filter by a specific hosted collective
* **Total Contributed** and **Total Expended** - amount ranges, with an optional **year** (All time, or one of the last 10 years). Each filter can use a different year, for example contributed in 2024 and received in 2025. Accounts with no activity in the selected year count as zero. When sorting by total contributed or total expended, the year of the matching filter is used.
* **Missing information** - show accounts missing any of the selected fields:
  * **Legal name**
  * **Address**
  * **Country of incorporation**
  * **US Tax Form for {year}** (current and previous year) - accounts required to file a US tax form for that year that have not submitted one. Any received US tax form counts as filed. Only shown to hosts with the Tax Forms feature enabled.
* **Sort** by name, date created, total contributed, or total expended

### Columns

| Column              | Description                                           |
| ------------------- | ----------------------------------------------------- |
| Account             | Avatar, display name, and legal name                  |
| Email               | Email address with copy button                        |
| KYC                 | Verification status (when KYC is enabled)             |
| Country             | Location                                              |
| Roles               | Relationship badges (admin, contributor, payee, etc.) |
| Total Expenses      | Amount and count of expenses                          |
| Total Contributions | Amount and count of contributions                     |

### Row actions

Click the row actions menu to:

* **View All Expenses** - opens the expense list filtered to this person
* **View All Contributions** - opens Incoming Contributions filtered to this person
* **View All Transactions** - opens host transactions filtered to this person
* **Submit Manual KYC Verification** - available for individuals when KYC is enabled
* **Block / Unblock** - stop an individual or organization from contributing or submitting expenses to your fiscal host. See [Blocking an Account](managing-your-collectives/blocking-an-account.md)

Click a row to open the account detail page.

### Export

Self-hosted organizations (not fiscal hosts) see an **Export Contributors** button that downloads a CSV of contributor data.

## Account detail

Clicking a person opens their account detail at **Dashboard > People > {account}**.

### Header

The header shows account type, KYC status, tax form status, and counts of rejected or spam expenses. Actions include **View Profile**, **Copy URL** and, for individuals and organizations, **Request information**.

### Requesting missing information

Fiscal host admins can use **Request information** to email an individual or organization and ask them to add or correct their **legal name** and/or **address**. This is only possible for accounts that have at least one transaction with your fiscal host.

The request modal:

* shows the account's current legal name and address, and preselects what is missing or invalid (for example, a legal name shorter than 5 characters, or a location with only a country and no address);
* lets you pick which parts of the address need to be corrected;
* lets you add an optional message (up to 1,000 characters), included in the email;
* warns you when an earlier request from your fiscal host has not been fulfilled yet.

The email goes to the individual, or to each admin of the organization, with a link to their profile settings. You can send one request per account every 24 hours. Requests appear in the activity log as **Contributor information requested**.

### Overview tab

* **Details** - legal name, display name, email, location, social links
* **Platform Activity** - join date, first and latest interaction, roles
* **Administrators / Admin of** - linked admin accounts
* **Financial metrics** - amounts received from and disbursed to this person over time
* **Recently Received / Recently Disbursed** - preview of recent transactions

### Money Movement tab

Full transaction history with date, amount, search, accounting category, and hosted account filters.

Click a contribution row to open the contribution drawer. From there, host admins can manage that person's contributions without leaving the People tool:

* **Update payment method** - for active recurring contributions
* **Update contribution amount**
* **Update platform tip amount** - when the contribution is eligible for platform tips
* **Resume contribution** - for paused recurring contributions
* **Cancel contribution**
* **View transactions** - jump to the related ledger entries
* **Add received funds / Expire** - for pending contributions, such as expected funds

These actions mirror what is available on the Incoming Contributions page, but scoped to the person you are reviewing.

### Managed Disbursements tab

For individuals, shows expenses this person approved, paid, or rejected. Filter by Approved, Paid, or Rejected.

### Activities tab

Paginated activity feed for this person relative to your organization.

### KYC tab

When KYC is enabled, shows verification history and a button to submit a new manual verification. See [Know Your Customer (KYC)](know-your-customer-kyc.md).

## Related documentation

* [Know Your Customer (KYC)](know-your-customer-kyc.md)
* [Dashboard Navigation](dashboard-navigation.md)
* [Blocking an Account](managing-your-collectives/blocking-an-account.md)
* [Vendors](managing-your-collectives/vendors.md) - separate vendor directory for organizations. The **Platform Organizations** tab of the Vendors dashboard supports the same **Missing information** filter and year option on the amount filters.
