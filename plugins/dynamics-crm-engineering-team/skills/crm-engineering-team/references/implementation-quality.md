# Implementation Quality

- Favor supported APIs and maintainable, focused changes.
- Avoid synchronous blocking, unnecessary service calls, and unbounded loops.
- Make retries safe and bounded; distinguish transient from permanent failures.
- Include meaningful telemetry without sensitive payloads.
- Do not assume a platform capability is available in every version or deployment; verify target version.
