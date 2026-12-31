# Data policy

Locksmith only accesses what it needs to, and only stores on its servers what it must. We work hard to make securing your content easy, while keeping our systems safe and efficient in the process.

This document contains a summary of what data Locksmith accesses and why, and concludes with a summary of what data Locksmith does and doesn't keep on its servers.

## Accessing your Shopify data

When you install Locksmith for the first time, you'll be prompted to grant access to several areas of your Shopify store, with a screen that looks like this:

![](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5ddd799f2c7d3a7e9ae472fc/images/5f47f192042863444aa0ea91/file-8cOh26uymg.png)

Each of these permissions has a purpose. Let's review them:

### View Shopify account data

This is a required permission for every Shopify app. It allows us to identify your store.

### Manage products

We use this permission to allow you to search for and protect your products and collections, and to keep metafields on them that record which locks apply, hide them from sitemaps when you ask for that, and keep locked products off the Shop channel.

### Manage pages and blogs

We use this permission to allow you to search for and protect your pages, blogs, and blog posts, and to keep a metafield on them that records which locks apply.

### View publications and languages

We use these permissions to see what is published to your Online Store, and which languages your store uses.

### Manage orders

This permission is _only_ requested when you've elected to have Locksmith remove its metadata from your orders – which is only relevant when using certain types of key conditions. For more about this, see [Why is Locksmith adding information to my orders?](../faqs/more/why-is-locksmith-adding-information-to-my-orders.md).

### Manage checkout and payment customizations

These permissions are _only_ requested when you turn on the features that need them: checkout enforcement (or checkout validations), and hiding payment methods.

### View translations

This permission is _only_ requested when your store uses more than one language and has a variant lock. We use it to read the translated names of your product options.

### Manage customers

We use this permission to record access decisions for your customers, to perform auto-tagging (as configured) and to allow our support team to view customer details to help merchants with troubleshooting.

### Manage your Online Store

Locksmith lives in your online store's theme. We use this permission to install, maintain, and remove (at your request) Locksmith's code.

## Storing your Shopify data

### Where Locksmith's data is stored

All of our data is stored on encrypted volumes in the US.

### What Locksmith stores

* We keep a copy of your shop's basic details (name, domain name, owner name, email address, Shopify account type, etc) for basic bookkeeping and support.
* When you uninstall Locksmith, your shop's details and its lock and key configuration are normally kept for 25 days, then scheduled for deletion, which usually happens within a day. Certain stores are instead deleted after two years without activity; see the [privacy policy](privacy.md#data-retention) for these exceptions and for the separate log, error-report and backup retention schedules. After deletion, we keep a record of your shop's Shopify ID, the dates involved, and your free trial's dates.
* Lock and key configuration is stored exclusively on Locksmith's servers. This configuration is used to generate code to be inserted into your shop's theme (see "Manage your Online Store", above), but the configuration itself is stored on our end.
* We may store temporary copies of your theme's files, to make any updates to those files as fast as possible. These copies expire 25 days after they were last used.
* For content protected by [server keys](https://docs.uselocksmith.com/article/206-server-keys) in [version v5](https://docs.uselocksmith.com/article/213-release-notes) exclusively, we may store a temporary copy of the content as viewed by the visitor. This content is never transmitted unencrypted. The temporary copy expires automatically, and is used only to speed up the visitor experience.

### What Locksmith doesn't store

* We do not store any of your customer data. While we may access a customer's account for purposes of applying tags or updating metafields, or for debugging purposes, no customer data is stored on Locksmith's servers.
* We do not store any of your shop's order data. We may access your order data if you've configured Locksmith to do so (see [Why is Locksmith adding information to my orders?](https://docs.uselocksmith.com/article/178-why-is-locksmith-adding-information-to-my-orders)), but no order data is stored on Locksmith's servers.
