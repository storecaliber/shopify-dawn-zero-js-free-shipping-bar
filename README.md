# Shopify Dawn & Horizon Zero-JS Free Shipping Progress Bar

A lightweight, **0 KB JavaScript** free shipping progress bar for **Shopify Dawn (v16.2+)**, **Horizon**, and modern Online Store 2.0 cart drawers—built with pure Liquid, scoped CSS, and Shopify's native **Section Rendering API**.

- **Full Step-by-Step Guide & Edge Cases:** [Shopify Free Shipping Progress Bar Without App (Dawn & Horizon)](https://storecaliber.com/shopify-free-shipping-progress-bar/)
- **Visual Snippet Generator:** [Shopify Free Shipping Bar Liquid Generator](https://storecaliber.com/free-tools/shopify-free-shipping-bar-generator/)
- **More Free Shopify Engineering Tools:** [StoreCaliber Free Tools](https://storecaliber.com/free-tools/)

## Why Zero-JS?

| Metric | Third-Party Shipping Bar App | StoreCaliber Native Liquid |
| :--- | :--- | :--- |
| **JavaScript Payload** | 85 KB – 240 KB | **0 KB** |
| **Extra HTTP Requests** | 3 – 7 per page load | **0** |
| **Cumulative Layout Shift (CLS)** | Common | **0.000** |
| **Recurring App Cost** | $10 – $30 / month | **$0 forever** |

## Quick Installation

1. **Match Your Backend Rule:** Configure a free shipping rate in **Settings → Shipping and delivery** (or an Automatic Free Shipping Discount) matching your threshold.
2. **Add Theme Settings:** Add the `sc_enable_shipping_bar` and `sc_shipping_threshold` settings block to `config/settings_schema.json`.
3. **Create Snippet:** Add `snippets/sc-shipping-bar.liquid` using `cart.total_price` math.
4. **Render in Cart Drawer:** Inside `snippets/cart-drawer.liquid`, add `{%- render 'sc-shipping-bar' -%}` directly below `.drawer__header`.

## License

MIT License — free to use on personal and client Shopify stores. Maintained by [StoreCaliber](https://storecaliber.com/).
