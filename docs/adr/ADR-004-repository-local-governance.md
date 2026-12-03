# ADR-004: Use repository-local governance

**Status:** Accepted  
**Context:** A platform baseline must be consistent, while repositories have different technologies, risk profiles and delivery constraints.

## Decision

ASEP supplies a common constitution and operating model. Each repository records its stricter local instructions, architecture decisions and verification requirements alongside its code.

## Consequences

Agents can apply a consistent baseline without ignoring local context. Conflicts are resolved in favour of the more specific applicable repository rule.
