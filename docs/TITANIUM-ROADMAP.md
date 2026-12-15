# Titanium Vita — Product Roadmap

## Project direction

Titanium Vita is the product identity and iOS-focused development track built on the Tsubomi codebase, which is itself a fork of Vita3K. The emulator core, iOS host, and existing porting work remain credited to their original authors. This repository must retain the upstream license and notices.

**Primary device:** iPhone 17 Pro Max (Apple silicon, iOS).
**Primary goal:** produce a reliable, installable iOS build first; improve the user experience without destabilizing the emulation path.

## Non-negotiable engineering rules

1. Preserve working emulator, loader, storage, controller, and build functionality.
2. Keep all Titanium product changes on `titanium/dev`; do not develop directly on the upstream tracking branch.
3. Keep the original upstream history and license notices intact. Review GPL-2.0 obligations before distributing binaries or modified source.
4. Never commit commercial game dumps, firmware, keys, decrypted game files, or user save data.
5. Prefer small, testable changes with CI evidence. Do not claim a game is playable based only on a loader, interpreter, or diagnostic test.
6. Keep the iOS UI responsive and accessible; do not block the main thread with file or emulation work.

## Existing foundation (from the inherited codebase)

The current iOS project already contains substantial work, including:
- SwiftUI library and Live Area screens;
- on-screen touch controls, configurable layouts, and physical controller support;
- performance overlay and settings;
- UIKit/Metal host integration;
- Vita package metadata inspection and transactional app/patch import;
- guest memory, executable loading, relocation, import binding, and a deliberately bounded interpreter path;
- GitHub Actions workflows for portable tests and an unsigned arm64 iOS IPA.

These capabilities must be verified on a real device before being described as production-ready. The current project documentation explicitly states that general commercial-game execution and Vita graphics/audio rendering are not complete.

## Delivery phases

### Phase 0 — Establish a reproducible baseline
- Keep `ios-upstream-core` as the upstream reference.
- Use `titanium/dev` for product development.
- Run the existing portable tests and unsigned iOS IPA workflow.
- Record the exact commit, workflow result, artifact, iOS version, and device test result.
- Do not make broad refactors before a clean baseline exists.

### Phase 1 — Titanium identity and Live Area experience
- Introduce Titanium naming, app icon, launch presentation, and consistent visual language.
- Refine the existing Live Area and library rather than replacing them blindly.
- Design for the iPhone 17 Pro Max display in portrait and landscape.
- Preserve game metadata, artwork, library actions, and accessibility.
- Keep upstream credits and legal notices visible in project documentation.

### Phase 2 — Touch controller and usability
- Validate analog stick response, button mapping, multitouch, haptics, and safe-area placement on device.
- Tune the default layout for the iPhone 17 Pro Max while retaining user customization.
- Confirm that the overlay does not steal Vita touchscreen input where the game expects it.
- Verify physical controller connection and overlay visibility behavior.

### Phase 3 — Runtime stability and performance
- Profile startup, memory, thermal behavior, frame pacing, and battery use on device.
- Improve logging and actionable error reporting.
- Expand CPU/HLE/runtime support only with focused tests and clear compatibility evidence.
- Keep diagnostic interpreter paths clearly separated from claims of playable game support.

### Phase 4 — Installable release candidate
- Produce a repeatable unsigned IPA through CI.
- Validate installation/signing instructions, first launch, file import, persistence, controller input, and clean relaunch.
- Publish a compatibility statement based only on tested titles and configurations.

## Definition of the first useful build

The first useful Titanium build is accepted when:
- CI completes the portable tests and produces an unsigned arm64 IPA;
- the IPA can be signed/sideloaded and opened on the target iPhone;
- the library and Live Area render without blocking or crashing;
- a legal test fixture can be imported and recognized;
- touch controls and a supported physical controller can be tested;
- logs are available for diagnosing failures.

This is a frontend-and-platform milestone, not a claim that commercial Vita games already run.

## Current working branch

`titanium/dev`

The upstream reference branch remains unchanged. All Titanium changes should be reviewed against it before integration.
