Date Range: 2026-12-11 to 2026-12-18

Weekly GitHub Commits:

Repository: spojeitisac
- mcprack: Update logo and branding for SE-MCP-RACK01

- Added custom mascot image for MCPRack
- Updated Nginx configuration to serve mascot images
- Added TRUSTED_HOSTS for hostname verification
- Documented new variables in README

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

Repository: pohoda-raiffeisenbank
- fix(pohoda-sharepoint-link-fixer): ensure bank IDs are required and filter by them

refs #20907

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

Repository: v.s.cz
- feat(i18n): add Czech translation for homepage lead

Refs vitex#325
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- Design: Redesign all website pages, fix images and scripts (refs vitex#326)

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- fix(vitexsoftware.com): ensure Czech translation loads correctly

Refs vitex#325
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- chore(deps): update lock file with new dependencies

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- feat(clientzone): add new product page and logo

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- fix(debian): ensure unique workspace for each build

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

Repository: AbraFlexi-ClientZone
- refactor(RegistrationTest): update PHPUnit annotation for data provider

Refs vitex#324
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- feat(login.php, ClientZone/OrderItem.php, newcustomer.php, vitex.css): enhance security and UI for sign-in and status messages

- Ensure sign-in only occurs on form submission
- Prevent XSS in status messages with htmlspecialchars
- Improve readability and style of status messages with coloured borders
- Bump ASSET_VERSION to 2.0.1

Refs vitex#324
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- refactor(ClientZone/ui/BootstrapMenu.php): move status messages below fixed header

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- UI: Redesign all pages, implement new design tokens (vitex#324)

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- docs: Add note about open_basedir requirement for LOGO_IMAGE/HERO_IMAGE

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- fix(ci): give each distro branch its own Jenkins workspace

/var/lib/jenkins is shared over NFS by the build nodes, so two branches of one
build could get the same directory and clobber each other's checkout.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- feat(branding): add configurable logo and hero images

refs vitex#322

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- feat(shop): add OpenGraph previews for e-shop links

- Introduce `static absoluteUrl()` in `WebPage.php` for generating absolute URLs with host fallback.
- Implement `addOpenGraph()` method to emit OpenGraph, Twitter Card, description meta, and canonical link.
- Update `index.php` to call `addOpenGraph()` with shop name, welcome text, and images/og-shop.png.
- Modify `product.php` to call `addOpenGraph()` with product details.
- Add new 1200x630 preview image `og-shop.png` for OpenGraph previews.

refs vitex#321

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

