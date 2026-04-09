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
