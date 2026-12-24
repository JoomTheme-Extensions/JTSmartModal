![JT Smart Modal for Joomla — welcome offer with a copyable coupon](docs/images/jt-smart-modal.svg)

<p align="center">
  <strong><a href="https://github.com/JoomTheme-Extensions/JTSmartModal/releases/download/v2.0.0/mod_jtsmartmodalpro-2.0.0.zip">Download v2.0.0 ZIP</a></strong> &nbsp; · &nbsp;
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="#upgrading-from-pro">Upgrade from Pro</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/JTSmartModal/releases/tag/v2.0.0">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/JTSmartModal/issues">Support</a>
</p>

# JT Smart Modal

Show a welcome offer to guests, announce maintenance on selected pages or let readers open event details from a menu link. Each Joomla module instance has its own content, design, schedule and display rules.

**Free and open source** · Joomla 6.2.2+ in the 6.x series · PHP 8.3+ · English and Turkish

## Choose a campaign

| Example | Trigger and audience | Suggested setup |
| --- | --- | --- |
| Welcome coupon | After 5 seconds, guests only | Minimal theme, once per session, copyable code and shop link |
| Seasonal promotion | After scrolling 50% of a page | Promo theme, product image, end date and offer terms |
| Maintenance notice | On page load, selected pages | Dark theme, scheduled dates, status link and no automatic close |
| Newsletter invitation | On demand from a menu link | Newsletter theme and a link to your subscription form |

## Installation

1. Download the **mod_jtsmartmodalpro-2.0.0.zip** asset from [Releases](https://github.com/JoomTheme-Extensions/JTSmartModal/releases). The automatic source archives contain repository files.
2. In Joomla, go to **System → Install → Extensions** and upload the ZIP.
3. Open **Content → Site Modules → JT Smart Modal**. Select a position rendered by your template and hide the Joomla module title.
4. Add a heading, choose a trigger, assign menu items and publish. Use a visible position for the built-in button.
5. Test in a private tab. Choose **Every page view** while adjusting the design.

## Configure the popup

- **Content** — Add formatted text, an optional image with alternative text, a short label and a link. Set both the link and button text to show the action.
- **Triggers** — Choose page load, scroll depth, inactivity, desktop exit intent or a click. Exit intent requires a hovering pointer.
- **Targeting** — Select guests or signed-in users, viewport size and date range. Enter one URL or path per line. For example, include `/shop/*` and exclude `/shop/cart`. Exclusions take priority. Use Joomla access levels for private content.
- **Appearance** — Choose one of four themes, set the width or use fullscreen. Adjust corner radius, backdrop opacity and motion.
- **Accessibility** — Visitors can dismiss with Escape, stop the closing timer and return focus to the opening control. The module uses Joomla’s Bootstrap 5 modal and Web Asset Manager.

### Open from a Joomla menu

Choose the click trigger and enter `.open-offer` in **Click Selector**. Create a **System Links → URL** menu item with `#` as its URL and `open-offer` as its link class. Publish the module on the same pages. Alternatively, enable the built-in button.

### Coupons and translations

Create a public code in your store first. JT Smart Modal displays and copies it. Your store validates the code and applies the discount. Use HTTPS for clipboard access. When copying is unavailable, visitors can select the code manually.

Create a module instance for each site language and translate its campaign content. Leave the three copy-related fields blank to use the site language, or customize them per module.

### Repeat visits and privacy

Automatic displays can run on every page view, once, once per session, daily or after a chosen number of days. Change the campaign identifier to reset the limit for a new offer. Click triggers bypass frequency limits.

Every page view uses no browser storage. Other automatic limits store a timestamp in sessionStorage or localStorage. Check local consent requirements. If storage is blocked, limits may not persist. Review page caching for scheduled or audience-specific content.

## Upgrading from Pro

Version 2.0.0 removes commercial activation and paid download keys. The original identifier `mod_jtsmartmodalpro` remains in the filename so Joomla can recognize existing installations.

Back up the site and install the release ZIP over 1.0.14 on a staging copy first. The upgrade removes stored activation details. Review template overrides, clear caches and check menu assignments. Previous visitors may see the campaign again because storage keys changed.

## Updates and support

Joomla checks the [update feed](updates/update.xml) and displays the [changelog](updates/changelog.xml). For help, [open an issue](https://github.com/JoomTheme-Extensions/JTSmartModal/issues) with your Joomla version, PHP version, template and steps to reproduce the problem. Remove private information from screenshots.

[JoomTheme Extensions](https://github.com/JoomTheme-Extensions) · [GNU GPL v3 or later](LICENSE)
