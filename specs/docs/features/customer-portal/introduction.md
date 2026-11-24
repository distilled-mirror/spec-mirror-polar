> ## Documentation Index
> Fetch the complete documentation index at: https://polar.sh/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Customer Portal

> The self-service destination for your customers

The Customer Portal is a hosted, self-service page where your customers can manage everything related to their relationship with your business — without having to email your support team.

![](https://mintcdn.com/polar/Ut0vPUvE1pIdMcH2/assets/features/customer-portal/overview.light.png?fit=max\&auto=format\&n=Ut0vPUvE1pIdMcH2\&q=85\&s=20c5b716cad34eae8c8826867b5ca193)

## What customers can do

From the Customer Portal, your customers can:

* View their **active subscriptions** and past **purchase history**
* **Download and edit invoices** (e.g. add a company name, VAT number, or billing address)
* **Download payment receipts** for every paid order, with the payment method and any refunds
* **Access benefits** they're entitled to — license keys, file downloads, Discord access, etc.
* **Cancel active subscriptions** on their own
* **Update their default payment method** — the primary way for customers to recover from failed payments
* Optionally, do more — change their email address, switch subscription plans, manage seats, pause and resume subscriptions, view metered usage, and so on — depending on which toggles you enable under [Settings](https://polar.sh/docs/features/customer-portal/settings.md)

## Why it matters

The Customer Portal isn't just a convenience feature — it's a critical piece of your billing stack:

* **Failed payment recovery.** When a subscription renewal fails, the portal is where customers update their card so they don't lose access. Because Polar is PCI-compliant, you never have to handle card details yourself.
* **Self-service cancellations.** Some jurisdictions (notably California under the [Automatic Renewal Law](https://oag.ca.gov/consumers/auto-renewing-subscriptions)) legally require customers to be able to cancel a subscription the same way they signed up. The Customer Portal satisfies that requirement out of the box.
* **Invoice and receipt access.** Customers retrieve and edit their invoices, and download a receipt for any paid order, without pulling you into a support thread.

## Next steps

> [card] [Navigate customers to the portal](https://polar.sh/docs/features/customer-portal/navigate-customers.md)
>
> Use the default portal URL, generate authenticated links, or rely on the
> emails Polar already sends.

> [card] [Customer portal settings](https://polar.sh/docs/features/customer-portal/settings.md)
>
> Configure what your customers can do from the portal under Settings → Customer Portal.

> [card] [Customer Portal API](https://polar.sh/docs/api-reference/current/customer_portal/get-customer.md)
>
> Build your own portal experience on top of the Customer Portal API.

## FAQ

> [accordion] Can I disable the Customer Portal completely?
>
> **No.** The Customer Portal is always available for your customers, and it
> can't be turned off.
>
> This is a deliberate design decision. The portal is how we guarantee that
> your customers can always:
>
> * **Access their invoices and payment receipts** for tax and bookkeeping.
> * **Cancel their subscriptions on their own**, which is legally required in
>   some jurisdictions (for example California's [Automatic Renewal Law](https://oag.ca.gov/consumers/auto-renewing-subscriptions),
>   which requires that customers be able to cancel the same way they signed
>   up).
> * **Update their payment method in a PCI-compliant way**, so they can
>   recover from failed renewals without you having to handle card details.
>
> You can, however, [fine-tune what customers can do](https://polar.sh/docs/features/customer-portal/settings.md)
> from the portal — for example, disabling subscription plan changes or email
> edits.

> [accordion] Can I customize the look and feel of the Customer Portal?
>
> Not the hosted portal at `polar.sh/<your-org-slug>/portal` — it's
> intentionally consistent across all Polar organizations.
>
> If you need a branded experience, you can build your own portal on top of
> the [Customer Portal API](https://polar.sh/docs/api-reference/current/customer_portal/get-customer.md),
> which covers the day-to-day actions: viewing subscriptions and orders,
> downloading invoices and receipts, managing payment methods, managing
> benefits and seats, and reading meter usage.
>
> > [!NOTE]
> >
> > Customers can recover from failed payments in a custom portal too. The
> > [Embedded Payment Method](https://polar.sh/docs/features/checkout/embed-payment-method.md) flow
> > adds a card without card details touching your servers, and makes it the
> > default unless you pass `setAsDefault: false`. To switch the default to a
> > card the customer already saved, call
> > [`PATCH /v1/customer-portal/customers/me`](https://polar.sh/docs/api-reference/current/customer_portal/update-customer)
> > with `default_payment_method_id`. Either way, Polar retries past-due
> > orders as soon as the default payment method changes.

> [accordion] How do customers sign in to the portal?
>
> By default, customers authenticate with the email address they used to
> purchase or subscribe — Polar emails them a one-time code to confirm.
>
> You can also skip the email step entirely by generating a pre-authenticated
> link from your own application. See [Navigate customers to the portal](https://polar.sh/docs/features/customer-portal/navigate-customers.md)
> for details.

> [accordion] Do I need to send customers a link to the portal myself?
>
> You don't have to. Polar already includes a link to the Customer Portal in
> the transactional emails it sends — order confirmations, subscription
> renewal notices, failed payment alerts, and more.
>
> You may still want to link to it from your own app for convenience, but
> it's not required for customers to be able to reach it.

> [accordion] What happens if a customer's payment method fails?
>
> The customer receives an email from Polar letting them know, with a link to
> the Customer Portal where they can update their default payment method.
> Once they do, Polar automatically retries the charge.
>
> This self-service flow is the primary way customers recover from failed
> renewals — keep it in mind when you're thinking about churn.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
