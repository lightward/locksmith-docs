---
description: How Locksmith and SparkLayer fit together on a B2B or wholesale store
---

# SparkLayer

[SparkLayer](https://apps.shopify.com/sparklayer) is a B2B and wholesale app for Shopify. Many stores run it alongside Locksmith, and the two do different jobs. Knowing which app draws what is usually the quickest way to find where a problem lives.

{% hint style="info" %}
**Note**: SparkLayer is made by a separate team. For help with SparkLayer's own features, see [SparkLayer's docs](https://docs.sparklayer.io/) and their support.
{% endhint %}

## Who does what

**SparkLayer** handles the B2B side of buying: wholesale prices and price lists, its own product cards, cart and quick-order screens, and its B2B Catalogs app, which can hide products by customer type.

**Locksmith** decides who can open a page, collection or product, usually by customer tag. It can also hide locked content from collections, search and navigation menus, and hide your theme's prices and buy buttons while the product pages stay open. Its [checkout validation](../tutorials/more/setting-up-checkout-validation-with-locksmith.md) adds a check at checkout itself.

So if products are visible but their prices are hidden, or show "Unavailable", that's usually SparkLayer. If a whole page asks the visitor to sign in, that's usually Locksmith. Both apps can show an "access denied" page (SparkLayer's B2B Catalogs does for hidden products), so if you're not sure which one is refusing, compare what's on the page with the message set on your Locksmith lock.

## Common setups

* **Wholesale-only products, hidden from retail customers.** Lock those products (or a collection of them) with a key for your B2B customer tag, and turn on "Hide from lists" (and "Hide from navigation menus", if menu links should go too). See [hiding products from lists](../tutorials/more/hiding-products-and-other-content-from-lists-in-your-online-store.md) and [hiding navigation links](../tutorials/more/hiding-navigation-links-for-locked-resources.md).
* **Retail-only products, hidden from wholesale customers.** Lock them with the same customer tag key, [inverted](../keys/more/inverting-conditions-in-locksmith.md), so the lock opens for everyone _except_ customers with that tag.
* **Products sold to both.** If a product sits inside a locked wholesale collection but should stay open to everyone, give it a lock of its own that permits everyone. See [excluding content from locks](../keys/more/excluding-content-from-locks.md).
* **A separate collection for each customer group.** One lock per collection, each with a key for that group's tag.

## Prices and buy buttons

Locksmith's price and buy-button hiding works on the elements your theme draws. SparkLayer's own product cards, cart and quick-order screens are drawn by SparkLayer, so Locksmith's hiding (including "Hide from lists") doesn't reach them on its own. They need extra theme code, or SparkLayer's own settings for what each customer group can see and buy. If you'd like us to look at the theme side, [write to us](mailto:team@uselocksmith.com).

## Signing in

Customer accounts, registration and approval stay with Shopify and SparkLayer. Locksmith reads the tag a customer ends up with (for example `b2b`), so a customer gets in once they're signed in and tagged. This works with [Shopify's new customer accounts](../shopifys-new-customer-accounts-and-locksmith.md).

When you test, use a [fresh private browsing window](../tutorials/more/how-to-use-a-private-browsing-session.md) each time, signed in as a test customer with the right tags.

## Limits worth knowing

* Locksmith's locks work in the Online Store channel only.
* Hiding something on the page isn't the same as removing it from the store. Locked products can still be reachable through [Shopify's public JSON API](../faqs/more/can-locksmith-lock-shopifys-public-json-api-for-my-online-store.md), and a hidden price can still appear in the page source, through SEO markup or analytics tools.
* To stop a purchase, not just hide a page, use [checkout validation](../tutorials/more/setting-up-checkout-validation-with-locksmith.md), which requires a customer tag for products with a given product tag.
