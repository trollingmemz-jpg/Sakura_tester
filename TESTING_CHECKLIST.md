# Sakura Testing Checklist

## Core application
- [ ] Sakura launches successfully.
- [ ] Sakura closes cleanly.
- [ ] Main UI loads correctly.
- [ ] Settings persist correctly.
- [ ] No unexpected crashes occur.
- [ ] Existing features still work after an update.

## Hardware
- [ ] RGB keyboard detected.
- [ ] RGB mouse detected.
- [ ] RGB RAM detected, if present.
- [ ] Lighting changes apply correctly.
- [ ] Lighting state survives the relevant restart/reload scenarios.
- [ ] Unsupported hardware fails safely.
- [ ] Device disconnect/reconnect is handled safely.

## Stability
- [ ] Test after a fresh launch.
- [ ] Test after leaving Sakura running for an extended period.
- [ ] Test the affected feature repeatedly.
- [ ] Record reproducibility.

## Regression
- [ ] Re-test previously fixed issues.
- [ ] Check unrelated core features after updates.
- [ ] Compare behavior with the previous known-good build where available.

## Reporting
- [ ] Exact Sakura build/version recorded.
- [ ] OS recorded.
- [ ] Exact hardware models recorded.
- [ ] Steps to reproduce included.
- [ ] Expected and actual behavior separated.
- [ ] Logs/screenshots scrubbed of secrets and unnecessary personal data.
