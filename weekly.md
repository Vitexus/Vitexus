Date Range: 2026-12-25 to 2027-01-01

Weekly GitHub Commits:

Repository: ipex-b2b
- feat(jenkins): enable Ubuntu resolute and Debian forky builds

Enable support for `ubuntu:resolute` and `debian:forky` in the Jenkins pipeline. Additionally, add a post-build step to fix file ownership issues. Fixes vitex#433.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- fix(debian/Jenkinsfile): clear workspace before unstash to avoid AccessDeniedException

The first parallel branch reuses the SCM Checkout workspace, whose read-only .git packs cannot be overwritten by unstash. Empty the directory in place after chown.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- chore(debian): consolidate SCM checkout and fix node scope for Publish to Aptly

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>
- docs(README): add packaging badge

Repository: php-subreg
- feat(jenkins): enable Ubuntu resolute and Debian forky builds

Enable support for `ubuntu:resolute` and `debian:forky` in the Jenkins pipeline. Additionally, add a post-build step to fix file ownership issues. Fixes vitex#433.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

Repository: apache2-auth-redmine
- feat(jenkins): enable Ubuntu resolute and Debian forky builds

Enable support for `ubuntu:resolute` and `debian:forky` in the Jenkins pipeline. Additionally, add a post-build step to fix file ownership issues. Fixes vitex#433.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

Repository: spojeitisac
- fix(wazuh): network renumbering of production Wazuh server

Update host IPs and remove deprecated proxy jump configurations after the move to new network range. Direct SSH access is now supported; old proxy routes are no longer functional.

Refs spoje#20938
Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- chore(playbooks): remove production host from wazuh-agents.yml playbook

Refs spoje#20938
Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- refactor(network): update host IPs and FQDNs for SE-MCP-RACK01 renumbering (Redmine spoje#20938)

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

Repository: pohoda-raiffeisenbank
- chore(multiflexi): move bank API rate limit lock files and state to MULTIFLEXI_TMP

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- fix(raiffeisenbank): Correct statement year to match period end date

The statement number year was incorrectly derived from the creation date. It now correctly uses the statement period's end date, fixing cases where December 31 statements received the following year's number.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- feat(pohoda): support previous-year movements with secondary mServer user

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- feat(multiflexi): add exit code 75 for credential unavailability

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- refactor(debian/changelog): update release notes for version 1.9.2 and fix requirements

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

Repository: discomp2abraflexi
- feat(jenkins): enable Ubuntu resolute and Debian forky builds

Enable support for `ubuntu:resolute` and `debian:forky` in the Jenkins pipeline. Additionally, add a post-build step to fix file ownership issues. Fixes vitex#433.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

Repository: v.s.cz
- feat(debian/changelog): add tvision-widgets to repository registry

Add tvision-widgets to the repository registry, so that its releases can be imported as articles. Version 0.202.34.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

Repository: igdebi
- feat(jenkins): enable Ubuntu resolute and Debian forky builds

Enable support for `ubuntu:resolute` and `debian:forky` in the Jenkins pipeline. Additionally, add a post-build step to fix file ownership issues. Fixes vitex#433.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

