# ADR-006: Keep the methodology tool-agnostic and use Spec Kit as an adapter

**Status:** Accepted  
**Date:** 2026-12-03  
**Decider:** ASEP project owner

## Context

ASEP has an eight-phase lifecycle, while Spec Kit supports only part of that lifecycle and is currently configured for Claude. Treating the tool workflow as the methodology would leave several phases and gates undefined and would imply a vendor decision.

## Decision

ASEP defines its methodology independently of tooling. Spec Kit is the first adapter for the Specify, Design, Plan and Build areas, with explicit operating rules for its gaps and gates. The pilot uses Spec Kit only at A0 and R0/R1.

## Consequences

The methodology can be adopted with other tools and model providers. The pilot must supply the missing Frame, Verify, Release and Learn records outside Spec Kit until suitable integrations exist.
