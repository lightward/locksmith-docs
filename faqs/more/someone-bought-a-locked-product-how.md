---
description: >-
  Why a locked product can still end up in a cart or an order, and what
  closes that path.
---

# Someone bought a locked product. How?

Locksmith's locks work on the pages of your Online Store: when someone visits a locked page, Locksmith decides what they see. That's where its protection lives.

A cart and a checkout don't always go through those pages. A few ways a product can reach checkout without anyone visiting its locked page:

* **Cart permalinks and "Buy Now" links**, which go straight to checkout.
* **Ajax cart requests** (`/cart/add.js`) made with a product's variant ID, which Shopify serves without your theme.
* **Shopify's public product data** (like `/products/<handle>.json`), which can reveal a variant ID to someone who knows where to look. See [Can Locksmith lock Shopify's public JSON API?](can-locksmith-lock-shopifys-public-json-api-for-my-online-store.md)
* **A cart built before access changed.** Locksmith checks a page when it's visited, not what's already in the cart. Something added while a key was open stays in the cart.
* **Other sales channels and apps**, which don't render your theme.

Hiding prices and add-to-cart buttons changes what the page shows. It doesn't stop any of the routes above.

### What closes the path

**Checkout enforcement.** Locksmith can carry a lock through to Shopify's checkout itself. When **Enforce at checkout** is on for a lock, Shopify refuses to sell the products it protects to any buyer who doesn't hold one of its keys, however the cart was built. (Shopify decides which surfaces run checkout rules; point of sale, for one, doesn't.) [Enforcing locks at checkout](../../tutorials/more/enforcing-locks-at-checkout.md)

It works with a small set of key conditions: customer tag, customer signed in or not, and customer email. A lock is enforced at checkout only when every one of its keys uses those. Tag and email conditions are read from the buyer's customer account, so to let only certain buyers through, those buyers need to sign in. (Inverted conditions work the other way round: a guest passes them. The guide has the details.)

**If your lock uses a passcode, a secret link, or another key condition checkout can't check**, that lock can't be enforced at checkout. It still protects its pages on your Online Store. [Customer auto-tagging](how-do-i-know-which-customers-have-used-a-certain-key.md) can at least show you which signed-in customers opened it, by adding a tag of your choice to their account.

**If your buyers don't have accounts**, the storefront lock is the protection, and the routes above stay open. An app that reviews or cancels orders after they're placed can catch what gets through. Our [usage agreement](../../policies/usage-agreement.md) has more on what Locksmith can and can't cover.

### Testing it

Test in a [fresh private browsing window](../../tutorials/more/how-to-use-a-private-browsing-session.md), not signed in, and try the route you're worried about directly. If an order goes through that shouldn't have, write to us with the order number and how it was placed, and we'll look at it with you.
