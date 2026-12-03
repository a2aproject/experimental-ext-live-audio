# experimental-ext-live-audio

Experimental extension for live audio conventions over the A2A protocol.

This repository is a scratchpad for exploring the ideas raised in
[a2aproject/A2A#2441](https://github.com/a2aproject/A2A/issues/2441).

## Background

A2A's `SendLiveMessage` enables bidirectional streaming between agents and
clients, but the protocol has no shared conventions for audio exchange. Two
implementations can send audio back and forth while disagreeing on format
negotiation, turn boundaries, and—most importantly—interruption handling.

The core gap: when a user cuts off an agent's audio response, neither side has
a standard way to report how far playback actually got. The agent doesn't know
whether the user heard two seconds or twenty, which makes coherent multi-turn
conversation difficult to build correctly.

## Scope

This experiment targets the minimum set of conventions needed for interoperable
live audio:

- **Playback reporting** — when a client interrupts agent audio, it reports
  which artifact was interrupted and the media timestamp (in milliseconds from
  the artifact start) at which playback stopped. Status values: `complete`,
  `partial`, `none`.

- **Format declaration** — agents declare supported audio codecs, sample rates,
  and channel counts in their capability declaration, so clients can negotiate
  a compatible format before streaming begins.

- **Turn structure** — minimal conventions to support the above without
  prescribing a full turn-taking protocol.

The extension layers on top of `SendLiveMessage` and does not require changes
to the core A2A protocol.

## Status

Early exploration. Nothing here is a proposal or a spec yet — this is a space
to work out the shape of the problem before writing anything normative.

Feedback and ideas belong in the upstream issue:
[a2aproject/A2A#2441](https://github.com/a2aproject/A2A/issues/2441).

## Contributing

Open issues and PRs here to work through the design. Anything worth
stabilizing will eventually move upstream to the main A2A repository.
