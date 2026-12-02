# Sakura Tester Guide

## Before testing

- Confirm your tester account is active.
- Confirm the Closed Tester Agreement has been accepted in Sakura.
- Record the manufacturer and exact model of every relevant RGB device.
- Record firmware/software versions where available.
- Make sure you can reproduce the issue without exposing private data.

## Testing process

### 1. Establish a baseline

Start Sakura normally and confirm the expected hardware is detected.

Record:
- Sakura version/build
- operating system
- desktop environment
- hardware models
- relevant firmware versions
- whether the issue is reproducible

### 2. Test one change at a time

When possible, change only one variable between tests. This makes hardware and regression failures easier to isolate.

### 3. Reproduce

For a bug, record the smallest reliable sequence of steps that causes it.

Include:
- what you expected
- what actually happened
- frequency/reproducibility
- screenshots or logs when safe
- approximate time of occurrence

### 4. Report

Use the appropriate GitHub template for ordinary bugs and hardware compatibility. Use the private security-reporting route described in `SECURITY_REPORTING.md` for vulnerabilities.

## Tester boundaries

Testing does not include:
- sharing Sakura builds outside approved testing
- sharing tester credentials or UUIDs
- attempting to obtain another tester's data
- bypassing Sakura access controls
- modifying production infrastructure
- redistributing Sakura builds without permission
- intentionally attacking unrelated systems

Security testing must remain within the scope explicitly authorized by the Sakura developer.

## Recognition

Approved testers may receive recognition in Sakura credits/trailers according to the tester agreement. Recognition is not payment or employment.
