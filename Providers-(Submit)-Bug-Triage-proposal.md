## Bug triage call place holder every day 0945 before our stand up - only attend if new bugs have been raised , need raising or updates need sharing.
### Attendance by devs, delivery manager, product manager. 
### 1. Bug Intake and Logging
- **Capture Reports**: Use https://github.com/digital-land/submit/issues?q=is%3Aissue%20state%3Aopen%20label%3Abug or https://github.com/orgs/digital-land/projects/7/views/11 to track and share within our internal data teams (Data Management, Infra etc). Use Providers slack channel #planning-data-providers for Comms.
- **Anyone in team** who identifies a bug should use our bug template in GitHub to standardise input 
- Capture key details for each bug:
  - Description of the issue
  - Steps to reproduce
  - Expected vs. actual behaviour
  - Environment (browser, device, version)
  - Screenshots, logs, or network requests (e.g., from browser dev tools)
  - Reporter (user, dev, design, UR, etc.)
- **Automate Initial Logging**: if possible or add Sentry log link if applicable
### 2. Initial Assessment (Quick Filter)
- **Assign a Triage Owner**: Which dev?
- **Classify & log Severity**: 
  - **S1 - Critical**: App-breaking (e.g., data not loading, crashes), affects >50% of users.
  - **S2 - High**: Major functionality broken (e.g., UI unusable, incorrect data), affects 10-50% of users.
  - **S3 - Medium**: Minor functionality issues (e.g., visual glitches), affects <10% of users.
  - **S4 - Low**: Cosmetic or rare edge cases.
- **Reproducibility Check**: Triage owner attempts to reproduce the bug using provided steps. If not reproducible, tag for clarification from the reporter.
### 3. When assessing severity, impact and priority - **always prioritise user experience**
**Also consider the following:**
  - Are there multiple reports of the same issue?
  - Does it block other dev work (e.g. Infra, DM)?
  - Estimate effort - Is it complex to fix?
### 4. Decide What SLA fix time is necessary?
  - Priority 1 -Fix now (within 24hrs)
  - Priority 2 -Fix this week
  - Priority 3 -Fix in next 2 weeks
  - Don't fix (or will likely be picked up by ongoing work)
### 5. Follow up actions/ considerations:
 - **Communicate**: Notify the reporter (user or internal team) of the status (e.g., “In Progress,” “Backlogged”) with an ETA if applicable. 
 - **Post-Mortem (for S1/S2)**: If critical, analyse root cause and update processes (e.g., add monitoring, improve testing).
 

