---
description: >-
  Use Stripe to receive payments via credit card, debit card, SEPA, ACH direct
  debit, Apple Pay and Google Pay.
icon: stripe-s
---

# Stripe

Once Stripe has been connected successfully, financial contributors can donate via credit or debit card, SEPA, ACH direct debit, Apple Pay and Google Pay. The money will flow through to your bank account via Stripe and Open Collective will automatically process these transactions and credit the amount to the correct balance on the platform.

How to connect to Stripe:

1. Go to your Fiscal Host Dashboard > Settings > Receiving Money
2. Click “Connect Stripe”
3. Select the account you'd like to connect. You will need to be an admin of this account
4. Stripe will guide you through their connection process&#x20;

{% hint style="warning" %}
Make sure your Stripe account is correctly configured to make live charges. Without this contributors will not be able to make payments.&#x20;
{% endhint %}

## Platform Tips on Stripe contributions

When a contributor adds a [Platform Tip](../../giving-to-collectives/platform-tips.md), the tip is usually taken at payment time as a Stripe application fee, so only the contribution reaches your Stripe balance.

Stripe doesn't allow platforms based outside of Brazil to collect application fees from Brazilian connected accounts. If your Stripe account is based in Brazil (BRL), or if your Fiscal Host has opted out of direct collection, the full payment, tip included, lands in your Stripe balance. The tip is then collected through the monthly [Platform Settlement](../platform-settlements.md#stripe-contributions-where-the-tip-is-not-collected-automatically) expense.

## Currencies Enabled by Stripe

Donation amounts will be denominated in the currency of the Fiscal Host’s Stripe Account, which can be set up in the following currencies:&#x20;

* Argentine Peso - ARS
* Australian Dollar - AUD
* Bangladeshi Taka - BDT
* Bulgarian Lev - BGN
* Brazilian Real - BRL
* Canadian Dollar - CAD
* Swiss Franc - CHF
* Czech Koruna - CZK
* Danish Krone - DKK
* Euro - EUR
* Pound Sterling - GBP
* Hong Kong Dollar - HKD
* Croatian Kuna - HRK
* Hungarian Forint - HUF
* Indian Rupee - INR
* Icelandic Króna - ISK
* Japanese Yen - JPY
* Mexican Peso - MXN
* Malaysian Ringgit - MYR
* Nigerian Naira - NGN
* Norwegian Krone - NOK
* Nepalese Rupee - NPR
* New Zealand Dollar- NZD
* Poland złoty - PLN
* Romanian Leu - RON
* Swedish Krona - SEK
* Singapore Dollar - SGD
* Ukrainian Hryvnia - UAH
* United States Dollar - USD
* Uruguayan Peso - UYU
* South African Rand - ZAR

If you'd like to change the currency on your Fiscal Host, please check the primary currency of the Stripe account. If this doesn't work or you're having issues, please[ contact us](https://opencollective.com/contact).

{% hint style="warning" %}
For a comprehensive list of currencies supported by Stripe, and the various terms and conditions of using each, [please visit Stripe’s documentation.](https://docs.stripe.com/currencies)
{% endhint %}
