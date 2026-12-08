# Proposal: Ambient/indirect-light fallback for DXR Tier 1.0 GPUs

## Summary

Add a software ambient-lighting fallback for GPUs that cannot use the DXR Tier 1.1 rendering path. The goal is to keep interiors and other indirectly lit surfaces visibly readable when hardware ray tracing is unavailable, without changing the existing DXR Tier 1.1+ path.

A solution in the spirit of Darner's Ambient RS approach (or an equivalent technique that fits LarpCity's renderer) would be a good direction. This proposal intentionally leaves the exact implementation to maintainers.

## Problem

On DXR Tier 1.0 hardware, the ray-tracing path may be unavailable or disabled. In that configuration, indirect illumination can be missing or severely underrepresented. The result is excessively dark interiors, floors, walls, and shadowed surfaces, even when direct lighting is present.

This is distinct from ray-miss handling alone: fixing a ray miss does not necessarily restore the ambient or indirect contribution that the unsupported path would have provided.

## Requested behavior

- Detect when the required DXR capability/path is unavailable and enable a fallback for that configuration.
- Provide a stable ambient/indirect-light contribution so interiors and shadowed surfaces remain readable.
- Consider an Ambient RS-style solution, or another lightweight screen-space / probe-based approximation appropriate to the existing renderer.
- Avoid simply raising global brightness. The fallback should preserve contrast and avoid washing out lit areas.
- Avoid bright speckling, noisy patches, or incorrect brightening on floors and reflective surfaces.
- Keep the existing DXR Tier 1.1+ rendering behavior unchanged; the fallback should be gated to the unsupported path.
- If practical, expose a documented setting to disable or tune the fallback, using the project's existing configuration conventions.

## Suggested validation

Please compare the same scenes with the fallback disabled and enabled, especially:
- indoor rooms with limited direct light;
- floors and walls in shadow;
- transitions between indoor and outdoor lighting;
- reflective or glossy surfaces;
- scenes with moving objects or camera motion, to check temporal stability.

Also check that DXR Tier 1.1+ systems retain their current output and that the fallback does not introduce excessive GPU cost or shader-cache incompatibilities.

## Hardware / reproduction context

The motivating example is an NVIDIA GeForce GTX 1660 (6 GB), which supports an older DXR feature level but not the DXR Tier 1.1 path required by some implementations. The visible symptom is very dark indirect/shadowed areas, particularly inside buildings.

## Scope

This is a feature request / implementation proposal, not a claim that a tested shader implementation is ready. The exact technique, integration point, defaults, and configuration names should be selected by the maintainers after reviewing the current renderer architecture.
