Task 2: Process Analysis (System Informer)
Task 2 – Process Analysis (System Informer)

Responsibilities:
Monitored running processes and their user accounts.
Traced the parent-child chain cmd.exe (PID 7780) → PING.EXE (PID 6996).

Result: Identified a command shell running as NT AUTHORITY\SYSTEM that warranted investigation.

After spotting suspicious live activity, the next step was to check what could launch it automatically.
