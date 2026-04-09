# Errors

Command failures and integration errors.

---
## [ERR-20260409-001] yahoo-finance-cli-missing

**Logged**: 2026-04-09T12:46:00+02:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary
The documented `yahoo-finance` CLI was not installed globally even though the skill said it was available.

### Error
```
FileNotFoundError: [Errno 2] No such file or directory: 'yahoo-finance'
```

### Context
- Command attempted: `yahoo-finance quote AAPL`
- Environment: OpenClaw workspace on macOS
- `npm view yahoo-finance2 bin --json` confirmed the expected bin name is `yahoo-finance`
- Workaround that succeeded: `npx -y yahoo-finance2 quote AAPL`

### Suggested Fix
Install `yahoo-finance2` globally so the documented `yahoo-finance` bin is present, or update the skill to mention the `npx -y yahoo-finance2 ...` fallback.

### Metadata
- Reproducible: yes
- Related Files: ~/.openclaw/workspace/skills/yfinance-cli/SKILL.md, /opt/homebrew/lib/node_modules/openclaw/skills/yfinance-cli/SKILL.md

---
## [ERR-20260409-002] gog-drive-auth-hang

**Logged**: 2026-04-09T12:52:30+02:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary
`gog` Drive and auth commands hang instead of returning account or search results.

### Error
```
gog drive search Eurolatina -a d4nielbauer@gmail.com --plain --no-input --verbose
# only prints:
time=2026-04-09T12:50:11.461+02:00 level=DEBUG msg="creating client options with custom scopes" serviceLabel=drive email=d4nielbauer@gmail.com
# then stalls until timeout / SIGTERM
```

### Context
- `gog drive search`, `gog auth list`, and `gog auth status` all stalled
- `gog --version` worked normally
- This suggests an auth/keyring/token refresh issue rather than missing binary

### Suggested Fix
Inspect gog token storage/keyring integration for `d4nielbauer@gmail.com`, or re-authenticate Drive access for the account.

### Metadata
- Reproducible: yes
- Related Files: /opt/homebrew/lib/node_modules/openclaw/skills/gog/SKILL.md, TOOLS.md
- See Also: ERR-20260409-001

---
