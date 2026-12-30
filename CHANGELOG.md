# Changelog

## 1.1.0

The theme now uses FOSSBilling's own pages instead of its own copies, so pages stay current when you update FOSSBilling.

**Upgrading from 1.0.x:** delete the theme's old `html` folder before you unzip this version. Follow the README steps to keep your settings.

### Changed
- All client pages come from FOSSBilling. The theme handles the layout, colors, dark mode and menus.
- Your welcome texts now appear in the dashboard banner.
- The custom order steps, dashboard number cards and front page product and feature sections are gone, along with their settings.
- FOSSBilling 0.8 or newer is required.

### Fixed
- Ordering hosting with an existing domain no longer crashes.
- Signup shows every field you marked as required, including custom fields.
- Payment and ticket windows open again.
- Services page 2, help center search and breadcrumbs work.
- Buttons, badges and the text editor are readable in dark mode.
- The default light or dark mode you set is respected until a visitor picks one.
- Notifications no longer run HTML found in messages.

### Faster
- Pages no longer load every unpaid invoice just to show the count in the menu.

## 1.0.3

- **FOSSBilling 0.8.9 Support**: Verified compatibility with latest version 0.8.9, including session-bound guest CSRF tokens and API error responses.
- **Fixed Dashboard 404 Links**: Corrected Twig operator precedence on invoice, service, and ticket URLs on the client dashboard.
- **Form Submissions & Feedback**: Added missing layout script blocks and explicit API endpoints on ticket forms to prevent 404 errors on submit. Added toast notifications and button loading spinners.
- **Checkout & Domain Orders**: Fixed Twig strict-mode errors during domain checkout, pre-selected the first active billing cycle, and added the missing `/cart` page template.
- **Theme Polish**: Added dark mode logo support (`logo-dark.svg`), refreshed the Knowledge Base hub, fixed mobile viewport overflow, and corrected frontpage pricing card lookups.
- **Performance & Asset Size**: Compressed `screenshot.jpg` to 26 KB, removed redundant `screenshot.png`, and added `.gitattributes` `export-ignore` to keep GitHub release zips under 250 KB.
- **Theme Flashing & Logo Fix**: Synchronized theme storage keys to eliminate dark-mode navigation flicker, exempted head theme scripts from Rocket Loader deferral, inlined critical logo CSS to prevent duplicate rendering, and added cache-busting query strings.


