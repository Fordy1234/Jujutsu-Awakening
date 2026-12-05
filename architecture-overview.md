# Architecture Overview

This document describes only architecture elements supported by the inspected project reports. It is a high-level overview, not a complete source-level specification.

## Phase-based character AI

The source audit for the Sukuna variants documents a six-stage phase entrypoint:

1. Initialization
2. Combat fundamentals
3. Tactical combat
4. Domain AI
5. Ability selection
6. Attack execution

The audit identifies Shinjuku Sukuna, Heian Sukuna, and Meguna as separate variants with shared and variant-specific paths. Shinjuku and Heian have closely related phase implementations; Heian also reaches the shared tactical coordinator through its existing call path. Meguna has its own tactical coordinator and separate selectors, so it is not treated as a drop-in copy of the other variants.

## Hybrid Intelligence coordination

The V10.13.26 implementation report documents a shared Sukuna Hybrid Intelligence evaluator and coordination across Shinjuku Sukuna, Heian Sukuna, and Meguna. The shared layer coordinates existing readiness, adaptation, defensive, range-selection, combo-continuity, and tactical-pressure paths while preserving variant-owned mechanics.

The reports specifically state that target awareness, existing target predicates, selector weights, random-roll lines, damage, cooldown durations, move IDs, and range thresholds were preserved during that implementation.

## Ability execution and state windows

V10.13.27 adds position enforcement to selected existing ability processors. The implementation report documents position enforcement during specified Palm Violation, Limitless Barrage, and 0.2-second Unlimited Void windows, plus a stationary response for Sukuna-family entities while Hollow Purple 200% is active.

## Preservation principle

The documented development approach is incremental: modify a narrow set of processors, preserve unrelated behavior and assets, validate the package, and retain previous archives as separate baselines. This repository does not claim that static inspection proves all runtime behavior.
