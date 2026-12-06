=== HDWebmobile Frequently Bought Together ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: frequently bought together, upsell, cross sell, product recommendations, related products
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Boost average order value with a Frequently Bought Together widget that adds several products to the cart in one click via the Store API.

== Description ==

HDWebmobile Frequently Bought Together shows a widget on the product page with the current product plus a few companion products you choose, each with its own checkbox and a running total. Shoppers can uncheck anything they don't want, then add everything left checked to their cart with a single click — no repeated "Add to cart" clicks, and no page reload. Under the hood, that single click sends one WooCommerce Store API batch request rather than looping several add-to-cart calls, keeping the Mini-Cart block's total accurate and in sync immediately.

= Key Features =
* One click adds every checked item to the cart via a single Store API batch request — not a series of separate add-to-cart calls
* Checkbox totals recalculate instantly in the browser, no AJAX round trip needed just to update the price
* Mini-Cart block updates immediately after adding, with no page reload
* Admin picker reuses WooCommerce's own product search field (the same one used for Upsells/Cross-sells), so it's instantly familiar
* A dedicated Gutenberg block for placing the widget on block-based single-product templates, alongside the classic hook that covers classic themes automatically
* Works for guests and logged-in shoppers alike

= Scope & Limitations =
* Simple products only — both the product the widget appears on and the companion products it suggests must be simple products. Variable, grouped, and external products can't be picked as companions, and the widget doesn't appear on their own pages either, since an "Add all to cart" click needs a concrete product with no variation to resolve
* Manual curation only — you pick up to 4 companion products per product yourself; there's no automatic "customers who bought this also bought" suggestion engine based on order history in this version
* No bundle-discount pricing — every item is added at its normal price; if you want a bundle with its own discounted price, see our HDWebmobile Mix & Match Bundles plugin instead

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-frequently-bought-together/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-frequently-bought-together/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-frequently-bought-together` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit a simple product, open the new "Frequently Bought Together" tab in Product Data, and pick up to 4 companion products.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Products are added through WooCommerce's Store API and the Mini-Cart block updates without a page reload. It also works with the classic cart.

= Will it work with my theme? =
Classic themes get the widget automatically on the product page. On block themes, add the plugin's own block to your single-product template.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Open a simple product for editing =
Go to **Products** and open any *simple* product (the tab only appears for simple products, since companions must be simple products too — see Limitations).

= 2. Pick companion products =
Click the new **Frequently Bought Together** tab under Product Data (Screenshot 1). Search and select up to 4 products to suggest alongside this one. The search only offers other simple products — variable, grouped, and external products won't appear, since the widget's one-click "Add all to cart" needs a concrete product with no variation to choose. Click **Update** to save.

= 3. What shoppers see =
On that product's page, a "Frequently Bought Together" widget appears automatically below the Add to Cart button (Screenshot 2), showing the current product plus your chosen companions, each with a checkbox (all checked by default) and its price, and a running total.

= 4. Add the block to a block-based single-product template (optional) =
If your theme uses the block-based Single Product template, you can also insert the **Frequently Bought Together** block (WooCommerce category) directly into it via the Site Editor for more control over its placement — it renders the same widget, driven by the same product data.

= 5. Add everything to cart in one click =
Shoppers can uncheck anything they don't want — the total updates instantly (Screenshot 3). Clicking **Add N to Cart** adds every checked item to the real WooCommerce cart in a single request; the Mini-Cart block updates immediately with no page reload (Screenshot 4).

== Screenshots ==

1. The "Frequently Bought Together" tab in Product Data, picking companion products.
2. The widget on a real product page, with the anchor product and its companions.
3. Unchecking a companion product updates the running total instantly.
4. The Mini-Cart updating immediately after adding all checked items to the cart.

== Changelog ==

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: single-batch-request add-to-cart, admin companion-product picker reusing WooCommerce's own product search, Gutenberg block for the single-product template, classic-theme support via the classic add-to-cart hook.
