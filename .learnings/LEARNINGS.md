# Learnings

Corrections, insights, and knowledge gaps captured during development.

**Categories**: correction | insight | knowledge_gap | best_practice

---

## [LRN-20260409-001] correction

**Logged**: 2026-04-09T10:37:51Z
**Priority**: high
**Status**: promoted
**Area**: config

### Summary
Telegram sender 603571892 is Thiago, not Gus

### Details
In a direct Telegram chat, I greeted the user as if he were Gus. The user corrected me and stated that he is Thiago. Future replies in this chat context should address him as Thiago and avoid assuming every direct allowlisted Telegram sender is Gus.

### Suggested Action
Store the sender mapping in long-term memory and use it to differentiate tone and assumptions in future direct chats.

### Metadata
- Source: user_feedback
- Related Files: MEMORY.md
- Tags: telegram, identity, thiago, correction

---
