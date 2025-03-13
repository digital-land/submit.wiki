## Bug triage call place holder every day 0945 before our stand up - only attend if new bugs have been raised or need raising.
Attendance by devs, delivery manager, product manager. 
### 1. Bug Intake and Logging
- **Capture Reports**: Use https://github.com/digital-land/submit/issues?q=is%3Aissue%20state%3Aopen%20label%3Abug to track and share within our internal data teams (Data Management, Infra etc). Use Providers slack channel #planning-data-providers for Comms.
- Create bug template in GitHub to Standardise Input based on all below:
- Require key details for each bug:
  - Description of the issue
  - Steps to reproduce
  - Expected vs. actual behaviour
  - Environment (browser, device, version)
  - Screenshots, logs, or network requests (e.g., from browser dev tools)
  - Reporter (user, dev, design, UR, etc.)
- **Automate Initial Logging**: if possible or add Sentry log link if applicable

#### 2. Initial Assessment (Quick Filter)
- **Assign a Triage Owner**: Providers Devs
- **Classify & log Severity**: 
  - **S1 - Critical**: App-breaking (e.g., data not loading, crashes), affects >50% of users.
  - **S2 - High**: Major functionality broken (e.g., UI unusable, incorrect data), affects 10-50% of users.
  - **S3 - Medium**: Minor functionality issues (e.g., visual glitches), affects <10% of users.
  - **S4 - Low**: Cosmetic or rare edge cases.
- **Reproducibility Check**: Triage owner attempts to reproduce the bug using provided steps. If not reproducible, tag for clarification from the reporter.

#### 3. Analyse Impact and log it  
- **User Impact**: Estimate how many users are affected based on:
  - Usage analytics (e.g., how often the feature is used)
  - Customer (e.g., LPA, Consumer)
  - Feedback volume (e.g., multiple reports of the same issue)
- **Service impact**: 
  - Does it block a key feature?
  - Does it affect critical workflows?
- **Effort to fix Impact**: Assess internal/effort impact:
  - Does it block other dev work (e.g. Infra, DM)?
  - Is it a recurring issue causing rework?
  - Is it complex to fix?

#### 4. Prioritization Framework
- Scoring system to rank bugs objectively. 
  - **Severity (40%)**: S1 = 10, S2 = 7, S3 = 4, S4 = 1
  - **User Reach (30%)**: >50% = 10, 10-50% = 7, 1-10% = 4, <1% = 1
  - **Service Impact (20%)**: High = 10, Medium = 5, Low = 1
  - **Effort to Fix (10%)**: Low = 10, Medium = 5, High = 1
- Formula: `(Severity * 0.4) + (User Reach * 0.3) + (Service Impact * 0.2) + (Effort * 0.1)`
- Example:
  - Bug A: S2 (7), 20% users (7), Medium Service (5), Medium effort (5) = 6.6 Priority score
  - Bug B: S1 (10), 60% users (10), High Service (10), High effort (1) = 9.1 Priority score
  - Bug B ranks higher.

#### 5. Categorize and Assign
- **Tag Bugs by Type**:
  - UI/Rendering (e.g., CSS, layout issues)
  - Data Fetching (e.g., API failures, caching)
  - Performance (e.g., slow renders, memory leaks)
  - Compatibility (e.g., browser-specific bugs)
- **Assign Ownership**: Route to the right team or dev based on expertise (e.g., UI specialist, API integration dev).
- **Set SLA**: Define response/fix timelines based on priority:
  - S1: 24 hours
  - S2: 3 days
  - S3: 1 sprint
  - S4: Backlog 
  - Don't fix

#### 6. Validation and Feedback Loop
- **Reproduce and Confirm**: Assigned dev validates the bug in a staging environment.
- **Estimate Effort**: Dev provides a rough estimate (hours/days) to refine prioritization if needed.
- **Communicate**: Notify the reporter (user or internal team) of the status (e.g., “In Progress,” “Backlogged”) with an ETA if applicable.

#### 7. Resolution and Review
- **Fix and Test**: Dev resolves the bug, adds unit/integration tests to prevent regression.
- **QA Verification**: QA or triage owner confirms the fix in production-like conditions.
- **Deploy**: Roll out via your release process (e.g., hotfix for S1, next sprint for S3).
- **Post-Mortem (for S1/S2)**: If critical, analyse root cause and update processes (e.g., add monitoring, improve testing).

