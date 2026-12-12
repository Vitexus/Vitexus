Date Range: 2026-12-05 to 2026-12-12

Weekly GitHub Commits:

Repository: spojeitisac
- pohoda admin password

Repository: v.s.cz
- feat(mcprack): make MCPRack docs link locale-aware (vitex#303)

- Update MainMenu.php, PageBottom.php, mcprack.php to link /mcprack-doc-cs/ or /mcprack-doc-en/ by locale.
- Update debian/control to recommend mcprack-doc-cs and mcprack-doc-en.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- feat(api): add HTTPS endpoint for article import with Bearer token and rate limiting

- Added src/api/article-import.php with Bearer token authentication, hash_equals, and HTTP status handling (405/403/413/422/429).
- Implemented shared ArticleImporter, ArticleRequest, PdoNewsStore and NewsStore with dedup by source_url, repo allowlist from github_repos.php and HTML sanitization.
- Replaced Anthropic with an OpenAI-compatible local LLM translator in import_releases.php.
- Added includes/bootstrap.php so scripts run from any directory with the Debian autoloader.
- Debian packaging: control, autoload.php, install, rules, preinst/postinst preserving the token, Apache config.
- Added PHPUnit tests and README/WARP documentation.

Refs vitex#301

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

Repository: php-ease-twbootstrap-widgets
- Update PHP version requirements and fix type declarations

- Bump minimum required PHP version to 8.2
- Update PHPUnit version constraints to support PHP 8.6
- Modify type declarations to use nullable types where applicable
- fix(debian/Jenkinsfile): clear workspace before unstash to avoid AccessDeniedException

The first parallel branch reuses the SCM Checkout workspace, whose read-only .git packs cannot be overwritten by unstash. Empty the directory in place after chown.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- chore(debian): consolidate SCM checkout and fix node scope for Publish to Aptly

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>

