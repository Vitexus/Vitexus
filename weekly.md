Date Range: 2026-11-27 to 2026-12-04

Weekly GitHub Commits:

Repository: pohodactl
- Merge upstream main

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

Repository: spojeitisac
- Fix POHODA desktop startup and configure all three mServers

Run POHODA visibly in Administrator's interactive session before starting NOVAK, DARAMIS_MANAGEMENT and BEEP. Trigger startup at Administrator logon, reuse existing desktop processes and reject session-0 execution.

Scope firewall access to internal sources, disable the selected conflicting TCP block, handle stopped instances without URI metadata and record startup diagnostics.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
- chore(pohoda): switch mServer scheduled task to Administrator with S4U logon

- Changed default `pohoda_mserver_task_user` from `SYSTEM` to `Administrator`
- Added new `pohoda_mserver_task_logon_type` variable (default: `s4u`) for secure logon without stored credentials
- Updated task creation to use the new logon type variable
- Replaced PowerShell startup script with direct `Start-ScheduledTask` execution and 10-minute timeout validation
- Added documentation for running under SYSTEM account when needed
- Updated playbook to specify custom Pohoda executable path
- chore: refactor AGENTS.md and update VS Code settings

Repository: pohoda-raiffeisenbank
- Merge branch 'main' of github.com:Spoje-NET/pohoda-raiffeisenbank
- fix: add warning for OFFICE365_PATH_XML configuration when it matches OFFICE365_PATH

