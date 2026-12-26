# Haswell HDMI audio experiment

## Target and evidence

ZOTAC ZBOX-CI321NANO, Windows 98 SE, GPU 8086:0A0E, display HDA
8086:0A0C, codec 8086:2807, WDMHDA 0.27. User reports working
analogue audio, silent HDMI with advancing stream position, and working
HDMI under Linux on the same TV. The WDMHDA maintainer believes Haswell
and later need display-side EDID and audio packet enablement.
These are reported observations, not a verified register-level diagnosis.

Initial target: 1920x1080, stereo LPCM 48 kHz. Preserve existing graphics,
analogue audio and other chip families. No upstream PR until tested.

## Phase 0: reproducible baseline

- Record exact source revision and installed driver build.
- Read CLAUDE.md, docs/specifications/win9x-driver-boundaries.md,
  docs/plans/display-audio-hdmi-dp.md and existing Haswell bring-up plan.
- Establish Windows build host with Open Watcom and licensed Windows 98
  DDK inputs. Run check-tree.ps1, build-host.ps1 and run-checks.ps1.
- Build unchanged Haswell probe using scripts/build-hsw-mmio-probe.ps1.
- Keep raw hardware logs local until reviewed for private information.

## Phase 1: measurement

Review tools/diag/hsw_mmio_probe_win32.c and hsw_mmio_probe.asm.
Add a narrowly scoped read-only audio capture if needed. Verify PCI ID,
BAR mapping, power-well status and active pipe/port before reading
documented safe registers. No writes, including indexed ELD pointer
writes, in the read-only probe. Avoid inaccessible powered-down blocks.
Capture idle and active playback at the same timing on both operating
systems. Record observations in docs/decisions with build and log IDs.
Do not copy Linux register snapshots wholesale into Windows.

## Phase 2: implementation, conditional on evidence

Review Haswell register documentation and Linux i915 audio sequencing,
with source/license provenance. Reuse shared display_audio EDID parsing
where applicable. Verify actual EDID extension acquisition, ELD format,
active HDMI port, transcoder, clock and power requirements. Design
backend-specific enable/disable sequence and mode-set integration.
Keep policy host-testable; add failing tests before pure-logic changes.
Use masked writes only to documented fields, bounded waits and safe
failure paths. Do not alter HDA controller ownership. Gate experimental
code to the measured target initially; no unsupported sinks or ports.
Test teardown and DOS transitions. Do not bypass existing validation.

## Phase 3: acceptance

Run all repository gates before code commits. Package a reversible test
build with recovery instructions. User tests cold boot, 48 kHz stereo,
mode changes, repeated playback, analogue audio, graphics and shutdown.
Record failures honestly; no claim of working HDMI without audible
hardware confirmation. Expand scope only after baseline success.

## Status

Planning only. Source review confirms shared audio policy and existing
Haswell diagnostic build script. No code changed, build executed or
register capture obtained in this session. Missing build environment
and Windows-side audio register measurements are the immediate blockers.
