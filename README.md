# Capture Them Patch

A RimWorld 1.6 patch for Capture Them (Mlie.CaptureThem). It automatically adds Capture Them's capture designation to eligible hostile humanlike pawns when they become downed.

## Behavior

The Harmony patch runs after Pawn_HealthTracker.MakeDowned and checks:
- The pawn has a faction, race properties, a map, and a designation manager.
- The pawn is humanlike.
- The pawn's faction is neither the player faction nor hidden and is hostile to the player.
- The pawn is not already a colony prisoner.

For eligible pawns, existing designations on that pawn are removed and CaptureThemDefOf.CaptureThemCapture is added. Capture Them still handles the actual capture job and prisoner transport; this mod does not create a separate arrest job.

## Settings

- Patch: Enable/disable the automatic designation patch. Default: enabled.
- Debug Mode: Enable/disable diagnostic messages. Default: disabled.

## Requirements

- RimWorld 1.6 (as declared in About metadata).
- Capture Them (Mlie.CaptureThem).
- Harmony.

This patch only automates the capture designation. It does not force capture when faction, race, map, or other validity checks fail.
