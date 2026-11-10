Welcome to the SENTINEL-X wiki!
 SENTINEL-X is a Digital Forensics and Incident Response (DFIR) tool designed for Kali Linux and Debian. It is a defensive, read-only tool intended for investigation and analysis, not offensive operations.

Its purpose: It takes server logs and transforms them into a structured investigation, helping determine what happened, where an attack originated, and how it developed.

Key Features

1. Evidence Preservation

- Copies evidence files in read-only mode.
- Calculates SHA-256 hashes for every piece of evidence.
- Maintains a Chain of Custody.
- Verifies evidence integrity before each analysis.

2. Log Analysis

- Supports Apache and Nginx logs.
- Analyzes SSH logs ("auth.log" and "secure").
- Automatically detects log formats.

3. Suspicious Activity Detection

Detects indicators of:

- SQL Injection.
- Path Traversal.
- Web Shell activity.
- Vulnerability scanners.
- Web and SSH Brute Force attempts.
- User enumeration.
- Successful logins following failed attempts.
- Root logins.

4. Attack Reconstruction

- Identifies potential initial entry points.
- Correlates web activity with SSH activity.
- Builds an attack timeline and attack-path diagram.
- Extracts Indicators of Compromise (IOCs).
- Provides remediation recommendations.

5. Reporting

Generates three types of reports:

- PDF report containing an executive summary, indicators, timeline, findings, SHA-256 evidence inventory, and remediation steps.
- Offline HTML dashboard.
- JSON report.

6. Optional AI Integration

Supports local AI-powered summaries through Ollama. The AI receives investigation results only, validates every referenced identifier, and flags any output that cannot be verified.

Core Principle

SENTINEL-X consistently distinguishes between three categories:

- Observed: What was directly detected in the evidence.
- Inferred: What can reasonably be concluded from the available evidence.
- Unknown: What cannot be established with the available information.

Its main principle is to never present assumptions as facts