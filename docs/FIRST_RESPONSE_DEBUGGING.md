# First-response debugging

## Purpose

Start with the least costly checks that can distinguish plausible causes of a
failure. Preserve evidence and adapt the order to the observed failure boundary.

## Procedure

1. Preserve the exact invocation, argument list, working directory, relevant
   output and exit code. Redact secrets and personal paths before sharing.
2. Verify syntax and option placement against the installed version's help or
   version-matched source. Check quoting, argument boundaries and shell parsing.
3. Check executable resolution, absolute paths and the working directory.
   Distinguish host visibility from visibility in a restricted execution context.
4. Inspect the relevant source and confirm that it matches the executable
   actually used. Separate observed behavior from inferred argument parsing.
5. When authorized, run the smallest harmless reproduction. Change one variable
   at a time and record the result. Preserve the original reference state.
6. Investigate dependencies, runtime versions, permissions, ACLs and security
   policies as evidence warrants. Use advanced tracing when simpler checks leave
   the failure boundary unresolved.

## Decision and evidence

This sequence is a default, not a mandatory escalation ladder. Follow strong
contrary evidence or an immediate security concern first. State confirmed facts,
hypotheses and remaining uncertainty separately. Record failed and inconclusive
checks without claiming that they establish a root cause.

Do not weaken security controls to compensate for an unverified invocation.
A diagnostic result does not authorize policy changes, downloads, elevation,
additional experiments or production work. Existing approval and evidence
preservation rules continue to apply.
