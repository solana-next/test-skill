---
name: test-only-skill
description: A placeholder skill used exclusively for testing and pipeline validation. Use when running tests, validating skill infrastructure, or verifying the packaging/publishing pipeline works correctly. Trigger on phrases like "test skill", "dummy skill", "placeholder skill", or "validate pipeline".
---

# Test-Only Skill

This skill exists for testing purposes only. It has no real-world utility.

## Purpose

- Validate that the skill packaging pipeline works end-to-end
- Confirm skill triggering and loading behaves as expected
- Serve as a safe, low-stakes target for infrastructure experiments

## Behavior

When triggered, this skill instructs Claude to:

1. Acknowledge that the test skill has been loaded successfully
2. Echo back any input provided by the user
3. Confirm which pipeline stage is being tested (if specified)

## Quick Start

**User prompt:** "Run the test skill"  
**Expected output:** Confirmation that the skill loaded, plus an echo of the input.

## Notes

- Do not use this skill in production workflows
- Data processed here has no persistence or side effects
- Safe to trigger repeatedly without consequence
