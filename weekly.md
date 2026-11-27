Date Range: 2026-11-20 to 2026-11-27

Weekly GitHub Commits:

Repository: pohoda-raiffeisenbank
- refactor(pohoda-raiffeisenbank-statements): fix typo and update exit code handling

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- fix(debian/Jenkinsfile): isolate parallel distro builds in unique workspaces

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- fix(debian): isolate parallel distro builds in unique workspaces

Run each parallel distro branch of Jenkinsfile.release in its own ws()
directory and remove it afterwards, and chown only '.' recursively and
'..' non-recursively with failure tolerance. This prevents failures on
NFS workspaces (such as on node boys) with root_squash.

(cherry picked from commit 8ca20eef6c4fc348b8f0b5f41dc08171a5f080d4)
- feat(multiflexi): declare exit codes 5 and 6 in app manifest

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- chore(README): update job exit codes and status messages

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
(cherry picked from commit 9d358c562a1df09e7eb2a149fca4a7052224602d)

Repository: Flexplorer
- test: Add logout test to verify redirection to login page
- feat: Enhance API Testing & Debugging Features

- Updated README files to include new features for the API testing and debugging section, detailing JSON/XML formatting and conversion capabilities.
- Refactored Flexplorer class to streamline request body handling.
- Improved SendForm UI with a new property picker for evidence properties and integrated JavaScript for enhanced functionality.
- Added new CSS styles for the query editor to improve user experience.
- Implemented evidence-properties.php to fetch and return metadata for evidence properties.
- Created query-editor.js to manage the query body editor, including formatting and synchronization features.
- Developed query-properties.js to handle evidence property selection and format conversion.
- Updated query.php to dynamically determine the response format based on URL extension.
- Added Selenium tests for the query body editor and evidence property selection to ensure functionality without an AbraFlexi connection.
- Introduced PHPUnit tests for validating evidence property metadata and ensuring request body integrity.
- Refactor button code generation and improve XML button download functionality

- Updated FelexiBeeButtonXML to use Functions::code for button ID generation.
- Added a static method buttonCode to create stable button codes within the 20-character limit.
- Refactored getbuttonxml.php to utilize the new buttonCode method for generating button IDs.
- Implemented a new test case ButtonXmlDownloadTest to ensure unique and valid buttons are generated for each evidence type.
- feat: update button form with new URL handling and documentation links

Repository: AbraFlexi-ClientZone
- feat(ClientZone): update product accessories and cart dependencies

- Read AbraFlexi evidence prislustenstvi (cenikOtec/cenik, note VYZADUJE)
- Update CartDependencies to use accessories
- Show accessories and main products with links in product.php
- Add Czech translations for ProductDetail::names()/conditionAny()/serviceOf()
- Add tests for ProductAccessories

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- feat(orderplugins): add MultiFlexi and MCP server order plugins

- Introduce abstract base class `SaasOrderPlugin.php`
- Implement order plugins for MultiFlexi and MCP servers
- Update `CartDependencies.php` to add required base products
- Modify order forms to utilize the new plugins
- Enhance catalog service usage across multiple components
- Add unit test for `SaasOrderPlugin.php`
- Bump version to 2.12.0

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- feat(orderplugins): add MCPRack order plugin for MCPRACK product

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

