Task 5: Linux Account and Log Audit
Task 5 – Linux Account and Log Audit

Responsibilities:
Reviewed local groups and /etc/sudoers.d.
Searched auth.log for useradd and passwd events.
Checked login and reboot history using last.

Result: Found only the default README in sudoers.d and no matches in the current auth.log. Noted the sys-updater group (GID 1001) for further verification, and sessions marked as crash.

After auditing accounts, I examined which services were running on a vulnerable host.
