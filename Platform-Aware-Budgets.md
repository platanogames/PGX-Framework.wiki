# Platform-Aware Budgets

Core profiles can carry platform/context constraints that domain systems use when
resolving configuration.

A budget is authored policy, not an automatic performance guarantee. The owning
system decides how to interpret the constraint and should expose the resolved
value through validation or observability.

Use device/profile selection that can be reproduced in source control. Verify
budget behavior on the actual target platform before treating it as a release
limit.
