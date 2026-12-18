---
description: >-
  Fiscal Hosts can block a person or organization from contributing, submitting
  expenses and being paid through expenses, without freezing the Collectives
  they are involved in.
icon: ban
---

# Blocking an Account

Blocking lets a Fiscal Host stop a specific person or organization from doing business with it, for example after fraud, abuse or a dispute. Unlike [freezing a Collective](freezing-a-collective.md), which limits what a Collective can do, a block applies to the **account** (a person or an organization), wherever it acts under your Fiscal Host.

Blocks are private to your Fiscal Host. Other Fiscal Hosts are not affected, and the account is not told about the block unless you choose to notify it.

## What a block does

A blocked account cannot, for your Fiscal Host:

* Make contributions, or start new ones
* Submit expenses, or be named as the payee of a new expense, including drafts and invitations to submit an expense
* Edit its existing expenses, or the expenses where it is the payee (it can still comment). The exception is the charges of virtual cards: the cardholder can still add receipts and details to a charge that already happened
* Change its existing recurring contributions (it can still cancel them)
* Apply to your Fiscal Host, or create a Collective, Fund, Project or Event under it
* Request or be assigned a virtual card issued by your Fiscal Host

The block follows the person. It covers their individual profile, their [incognito](../../giving-to-collectives/contributing.md) profiles (including ones created later), and the Events and Projects of the accounts that are blocked. If a blocked person tries to act through an organization they administer, they are refused too, even if the organization itself is not blocked.

The refusal message does not say that a block is the reason: blocked users see "This fiscal host cannot accept this transaction" (or "application", when applying).

{% hint style="info" %}
Your own work as a host admin is not blocked. You can still:

* Approve, pay or reject **existing** expenses of a blocked account. A red [Security Check](../expense-payment/understanding-security-checks.md) tells you the payee or submitter is blocked, and shows the reason. It is a warning, not a stop, so you can still pay what the account is owed
* Record contributions on behalf of a blocked account (added funds, pending contributions). You are warned first, and the contribution is noted in the activity log
* Move contributions and expenses between your Collectives. You cannot move one **to** a blocked account
{% endhint %}

Recurring contributions that would be charged to a blocked account, and recurring expenses it would receive, are skipped silently. After you unblock the account, they are not charged retroactively: the next contribution is charged on schedule. Recurring expenses resume without creating the missed ones.

### PayPal subscriptions and virtual cards

Some things continue outside the platform unless you act, so the block dialog offers two options when the account has any:

* **Pause their PayPal subscriptions** - pauses the active PayPal subscriptions to your Fiscal Host. PayPal emails the contributor, and their contributions show as paused until you unblock them. Otherwise PayPal keeps charging them.
* **Freeze their virtual cards** - pauses the virtual cards your Fiscal Host issued to them. The admins of the Collective are emailed about frozen cards. Otherwise they can keep spending.

Both options are only shown when there is something to pause, and both are ticked by default. Unblocking resumes what the block paused. Cards that you or someone else paused manually afterwards stay paused.

## Block an account

1. Make sure your profile is set to your Fiscal Host admin account
2. Go to your Fiscal Host Dashboard > **People** (organizations are also listed in the **Platform Organizations** tab of **Vendors**)
3. Click the three dots at the end of the row of the person or organization, and choose **Block**
4. Review the accounts listed under **Also block related accounts**. For a person, these are the organizations they administer. For an organization, they are its admins. They are ticked by default: untick the ones that should not be blocked
5. Write the **Reason**. It is only visible to your Fiscal Host admins
6. Choose what to do with PayPal subscriptions and virtual cards, if offered
7. Optionally, tick **Notify by email** and write the message to send (see below)
8. Click **Block**

When it is done, a notification summarizes how many accounts were blocked and how many PayPal subscriptions and virtual cards were paused or frozen. If something could not be paused or frozen, the dialog stays open and lists it, so you can handle it manually from PayPal or the Virtual Cards page.

A few more things to know:

* Related accounts are saved at the time you block. Admins or organizations added later are not blocked automatically, but a blocked person is still refused when acting for them.
* If you pick an incognito profile, the person behind it is blocked. This is only possible for profiles that contributed to your Fiscal Host.
* A block that would include your Fiscal Host or one of its admins is refused.
* If your Fiscal Host requires two-factor authentication, you are asked for a code. Accounts with 2FA enabled are asked once per session.

### Notifying the account

Blocks are silent by default. If you tick **Notify by email**, the account (or the admins, for an organization) receives an email with your message and an explanation of what a block means. The reason is never shared, and neither are the related accounts. They are emailed again if you unblock them. Silent blocks are lifted silently.

## Find blocked accounts

* In **People**, use the **Blocked** tab or filter to list blocked accounts, including those that have no activity with your Fiscal Host
* A **Blocked** badge, with the reason and who blocked the account and when, is shown on the account page, and when you hover over an avatar
* Expenses show the Security Check described above. The drawer of a Fiscal Host application warns you when an admin of the applicant is blocked. Approving the application stays possible
* Blocks and unblocks are recorded in the activity log of the account and of your Fiscal Host, visible to host admins only

## Unblock an account

1. Open the row menu of a blocked account in **People** and choose **Unblock**. If the account was blocked together with another one, unblock the account that was picked originally: its block applies to the related accounts as well
2. Click **Unblock**

This lifts the block on the account and on the accounts that were blocked with it, and resumes the PayPal subscriptions and virtual cards that the block paused.

If some could not be resumed, the dialog says how many, and keeps them paused. Click **Try again** to resume what is left, or resume them manually from PayPal or the Virtual Cards page.

## Frequently asked questions

**Is the blocked user told?** Only if you choose to notify them. They do see the generic refusal when they try to contribute or submit.

**Can I see the reason later?** Yes, any admin of your Fiscal Host can, on the account page, the avatar hover card and the security check of an expense. Collective admins and the blocked account cannot.

**Can a blocked account be merged into another one?** No. Accounts blocked by any Fiscal Host cannot be merged, and neither can your own host while it has blocks in place.

**What is the difference with banning or freezing?** Freezing applies to a Collective hosted by you. Blocking applies to a person or organization, for your Fiscal Host only. Banning is a platform-wide action decided by Open Collective.
