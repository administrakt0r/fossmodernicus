# Changelog

## 1.1.0

- **Native Pages**: All client pages now use the templates shipped with FOSSBilling, so they update together with FOSSBilling. The theme only provides the layout, navigation, styling and scripts.
- **Settings**: Welcome and frontpage texts appear in the native dashboard banner. Options for the removed custom page sections (feature boxes, product showcase, metric cards) are gone.

## 1.0.4

- **Fixed Hosting Order Page Crash**: Hosting products that allow an existing domain no longer return a 500 error. The invented `ns1/ns2` nameserver hints were removed.
- **Fixed Registration**: Sign up and checkout registration now show every field the administrator marked as required, plus custom client fields.
- **Fixed Order Summary**: The summary price matches the selected billing cycle and includes setup fees.
- **Fixed Modals**: Payment and ticket modals opened from scripts no longer fail with "bootstrap is not defined".
- **Fixed Navigation**: Services pagination, knowledge base search, paid invoice tab links and breadcrumbs work as expected.
- **Security**: Toast notifications render messages as text instead of HTML.
- **Theme Mode**: The administrator's default light/dark mode is respected until a visitor picks one.
- **Polish**: Dark mode editor and domain tabs, icons in core module pages, ticket status pills, mobile dashboard alignment, form labels and the company name in titles and footer.
- **Faster Client Pages**: Sidebar badges read the list total instead of loading every unpaid invoice on each page.
- **Accessible Forms**: Added wallet and hosting management templates with labelled fields.
- **Mobile Tables**: Action buttons stay visible on narrow phones.
- **Twig 4 Readiness**: Macro calls use parentheses.

## 1.0.3

- **FOSSBilling 0.8.9 Support**: Verified compatibility with latest version 0.8.9, including session-bound guest CSRF tokens and API error responses.
- **Fixed Dashboard 404 Links**: Corrected Twig operator precedence on invoice, service, and ticket URLs on the client dashboard.
- **Form Submissions & Feedback**: Added missing layout script blocks and explicit API endpoints on ticket forms to prevent 404 errors on submit. Added toast notifications and button loading spinners.
- **Checkout & Domain Orders**: Fixed Twig strict-mode errors during domain checkout, pre-selected the first active billing cycle, and added the missing `/cart` page template.
- **Theme Polish**: Added dark mode logo support (`logo-dark.svg`), refreshed the Knowledge Base hub, fixed mobile viewport overflow, and corrected frontpage pricing card lookups.
- **Performance & Asset Size**: Compressed `screenshot.jpg` to 26 KB, removed redundant `screenshot.png`, and added `.gitattributes` `export-ignore` to keep GitHub release zips under 250 KB.
- **Theme Flashing & Logo Fix**: Synchronized theme storage keys to eliminate dark-mode navigation flicker, exempted head theme scripts from Rocket Loader deferral, inlined critical logo CSS to prevent duplicate rendering, and added cache-busting query strings.


