---
date: 2026-12-24
title: Per-evaluation provider options
status: Drafting
authors: [dferber90]
tags: [spec, sdk]
---

# Per-evaluation provider options

## State: DRAFTING

Let an application send instructions to a provider for one flag evaluation.
Keep these instructions separate from targeting data and hook configuration.

## Background

A server can evaluate a flag before it knows if a user will see a treatment.
If the provider records exposure during resolution, an experiment can include
users who never saw the treatment. Some providers let callers suppress this
event and record it later. See the [Confidence SSR example](https://github.com/open-feature/js-sdk/issues/1117)
and the [discussion of evaluation metrics](https://github.com/open-feature/spec/issues/371).

OpenFeature previously passed all evaluation options to providers.
[Issue 133](https://github.com/open-feature/spec/issues/133) considered provider
hints. [PR 134](https://github.com/open-feature/spec/pull/134) removed the
argument because resolvers did not need hooks or hook hints. Exposure control
gives the resolver an instruction it needs before it calls the underlying SDK.

## Proposal

Add an optional string-keyed map called `providerOptions` to evaluation options.
The provider defines the keys and values. The SDK forwards only this map to
the resolver, not the full evaluation options object.

### Example

This example assumes that the provider supports `disableExposureLogging`.
This proposal does not standardize that key or define how to record exposure later.

```ts
const details = await client.getBooleanDetails(
  'new-checkout',
  false,
  { targetingKey: 'user-123' },
  { providerOptions: { disableExposureLogging: true } },
);
```

The provider suppresses its exposure event for this call. The SDK still runs
the usual evaluation hooks. A later call without options uses normal behavior.

### Implementation

- Pass options separately from the evaluation context and hook hints.
- Keep options local to each call, even for concurrent evaluations of the
  same flag and context. Do not reuse results if this skips a requested action.
- Preserve existing behavior when options are absent.
- Keep existing providers compatible. SDKs can use an optional trailing
  resolver argument or a separate interface, as appropriate for the language.

The [Vercel Flags SDK](https://github.com/vercel/flags/blob/standard/packages/flags/src/provider-types.ts)
has an experimental implementation. If OpenFeature adds
[bulk evaluation](https://github.com/open-feature/spec/issues/334), each item
could carry its own options.

### Alternatives and tradeoffs

- Context attributes can affect targeting and propagate beyond one call.
- Provider hooks can read hook hints, but need a separate way to pass them
  to the resolver for the same invocation.
- Standard exposure control would improve portability but requires agreement
  on exposure semantics. Provider-specific keys require applications to check
  compatibility when they change providers.

### Open questions

1. Should the SDK return an evaluation error before resolution if a provider
   cannot accept options? Silent fallback could record an unwanted exposure.
2. Should providers advertise keys through [capability discovery](provider-metadata-capability-discovery.md)
   or validate them when they receive them?
3. Should values use flag metadata types or allow structured data?
4. Would standard exposure control alone meet the needs of providers?
