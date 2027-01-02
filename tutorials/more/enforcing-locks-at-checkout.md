---
description: >-
  Have Shopify refuse to sell a locked product to anyone who doesn't hold one
  of the lock's keys, and learn which keys checkout can check.
---

# Enforcing locks at checkout

Locksmith's locks protect the pages of your Online Store. Checkout enforcement carries a lock through to checkout itself: when it's on for a lock, Shopify refuses to sell the products that lock protects to any buyer who doesn't hold one of its keys, however the cart was put together. That covers direct-to-checkout links, cart permalinks, and bots that never load your theme.

Checkout enforcement is enabled once for your store, then turned on lock by lock. A lock without it is not enforced at checkout at all.

{% hint style="warning" %}
**Read this before turning it on.** Checkout enforcement currently works with a small subset of key conditions: customer tag, customer signed in or not, and customer email. Checkout only enforces a lock when **every** key on it uses those conditions. See [Keys that work at checkout](enforcing-locks-at-checkout.md#keys-that-work-at-checkout) below.
{% endhint %}

## Enabling it for your store

1. Open the **Locksmith** app from your Shopify admin and click **Settings**.
2. Scroll to **Checkout Validation** and check **Enable checkout validation**.
3. Click **Save**.
4. Locksmith asks for permission to manage its checkout validation. Click **Grant access** at the top of the page and approve the request.

This doesn't enforce anything by itself. It adds the **Enforce at checkout** setting to your product locks.

If your store has checkout validations created by Locksmith's original (v1) checkout validation, they are removed once the permission is granted.

If you later turn **Enable checkout validation** off, no lock is enforced at checkout. Each lock keeps its **Enforce at checkout** setting, and is enforced again if you turn it back on.

## Turning it on for a lock

1. Open the lock.
2. In the lock's settings, under **At checkout…**, check **Enforce at checkout**.
3. Locksmith asks you to confirm, because this reaches beyond your Online Store (see below). Click **Enforce at checkout**.
4. Click **Save**.

Locksmith creates the checkout validation for you, then updates your products in the background. On a large catalog that can take a few minutes. In **Settings**, the **Checkout Validation** card shows **Active in checkout**, when your products were last synced, and the locks set to enforce at checkout.

Nothing is enforced at checkout until you've approved the permission request above.

If the checkbox is disabled, the note under it says why.

{% hint style="info" %}
Don't see the **At checkout…** section? Check that **Enable checkout validation** is on in Settings. If your store still uses Locksmith's legacy Checkout Validations, see [Moving from Checkout Validations](enforcing-locks-at-checkout.md#moving-from-checkout-validations) below. The section also isn't shown on locks with nothing to buy behind them, such as page and blog locks.
{% endhint %}

### Beyond your Online Store

Checkout enforcement happens in Shopify's checkout, not in your theme, so it isn't limited to your Online Store. A buyer who reaches Shopify's checkout from another sales channel needs one of the lock's keys too.

### What Shopify doesn't support

Shopify lists some kinds of sale as [not supported for checkout validation](https://shopify.dev/docs/api/functions/latest/cart-and-checkout-validation), which is what enforcing a lock at checkout uses:

* Pre-orders and "try before you buy", when they're sold through a [purchase option](https://shopify.dev/docs/apps/build/purchase-options/deferred)
* Subscriptions (Shopify says "recurring orders")
* Point of Sale
* Edits to an existing order

Don't rely on **Enforce at checkout** for these. If you use a pre-order app, ask its developer whether it sells through a purchase option or as an ordinary purchase.

## Which locks can be enforced

Checkout enforcement works for locks on:

* products
* collections, when the lock is set to protect the products in the collection
* products by tag
* products by vendor
* the entire store

Variant locks and custom Liquid locks can't be enforced at checkout. Their setting is shown disabled, with the reason.

If more than one enforced lock covers a product, the buyer needs a key for each of them, just as on your Online Store.

## Keys that work at checkout

Checkout enforcement currently works with a small subset of Locksmith's key conditions:

| Condition                 | In the lock editor                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------ |
| Customer tag              | **if the customer is tagged with…**                                                              |
| Customer signed in or not | **if the customer is signed in**                                                                 |
| Customer email            | **if the customer has a certain email address**, or **if the customer's email address contains…** |

Each of these also works inverted ("unless the customer…"), using the condition's **Invert** checkbox.

Every key on the lock has to use only these conditions. Keys work the way they do on your Online Store: a buyer needs any one of the lock's keys, and has to meet every condition in that key.

A few things to know about them:

* **Tag and email conditions need a signed-in buyer.** Checkout reads them from the buyer's customer account. A buyer checking out as a guest doesn't pass them, even after typing a matching email address into checkout.
* **Inverted conditions let guests through.** A guest isn't signed in and has no customer tags or account email, so a guest passes "unless the customer is signed in", "unless the customer is tagged with…" and the inverted email conditions.
* **Customer tags match in any letter case at checkout.** There, `Wholesale` and `wholesale` are the same tag.
* **A lock with no keys lets nobody buy.** While it's enforced at checkout, its products can't be purchased by anyone.

Checkout can't check anything else. That includes passcodes, secret links, the visitor's location, past purchases, newsletter signups, and email addresses from an input list. A lock with a key like that can't be enforced at checkout. It still works as usual on your Online Store.

On a lock with **Enforce at checkout** turned on, the list of key conditions marks these "(not supported at checkout)".

### Adding another kind of key later

If you add a key checkout can't check to a lock that's enforced there, checkout enforcement for that lock is **paused**: anyone who reaches checkout can buy its products. Locksmith warns you in the lock editor, and asks you to confirm when you save. The lock keeps its **Enforce at checkout** setting, and is enforced again once you remove that key.

A lock is also paused when it has more keys than checkout can hold for one product, when your enforced locks together check more than 100 different customer tags, or when a collection lock no longer protects the products in its collections.

Paused locks are listed in **Settings**, under **Checkout Validation**, with the reason.

### Keys that open every lock

A key set to open all other locks on a product does the same at checkout, even when its own lock isn't enforced there. If checkout can't check that key, it doesn't enforce any lock on the products that key's lock protects.

On a variant lock or a custom Liquid lock, a key like that doesn't open anything at checkout.

## The message customers see

When checkout refuses a product, the buyer sees "You do not have access to purchase", followed by the product's name. To change the wording:

1. In Locksmith, click **Settings**.
2. Scroll to **Checkout Validation**.
3. Enter your own **Error message**, up to 500 characters. Use `{{products}}` where the product names should appear.
4. Click **Save**.

The same card has **Block checkout if app experiences a problem**. With it off, a purchase goes through if Locksmith's check can't run. With it on, the purchase is stopped until the check runs cleanly.

## Moving from Checkout Validations

Checkout enforcement replaces Locksmith's legacy [Checkout Validations](setting-up-checkout-validation-with-locksmith.md), the tag rules of the form "products tagged X require customer tag Y".

If your store already uses legacy Checkout Validations, nothing changes until you choose to migrate. Your rules keep working, and you can keep editing and adding them. The two can't run together, though: locks can't be enforced at checkout until you've migrated.

To migrate:

1. In Locksmith, click **Settings** and scroll to **Checkout Validations**.
2. Click **Migrate to lock-level checkout validation**.
3. Read what the migration does, then click **Remove rules and migrate**.

Things to know first:

* Migrating removes your rules. You will need to edit your locks accordingly to maintain checkout enforcement coverage: migrating doesn't create or change any lock, and nothing is enforced at checkout until you turn it on for a lock.
* The rules stop applying once you migrate. Until a lock on those products is enforced at checkout, anyone can buy them at checkout.
* Legacy Checkout Validations can't be added again afterwards. Removing every rule and saving your settings moves your store over in the same way.
* If one of your rules blocks checkout when the app experiences a problem, **Block checkout if app experiences a problem** starts out on. You can change it in Settings afterwards.

To get the same result as a rule after migrating:

1. In **Settings**, check that **Enable checkout validation** is on.
2. Create a lock on the same products. A "products by tag" lock covers the same products as a rule's product tag. See [Locking products by tag](locking-products-by-tag.md).
3. Give the lock a key that requires the customer tag.
4. Turn on **Enforce at checkout** for that lock.

Unlike a rule, the lock also protects those products on your Online Store.

## Testing

Use a private browsing session to try a purchase as a customer who shouldn't have access, and confirm checkout refuses it. Then sign in as a customer who holds one of the lock's keys and try again.

[how-to-use-a-private-browsing-session.md](how-to-use-a-private-browsing-session.md "mention")
