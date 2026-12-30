# Recover fences covered by Show desktop

## User scenarios

1. Given visible fences and an app in front, when Show desktop covers the fences and the foreground
   notification is missed, the fences return without a second click or a manual launch.
2. Given an ordinary desktop click, when an unrelated WorkerW window sits above the fences, the fences
   stay in the desktop layer.
3. Given lifted fences, when another app comes forward, the fences go back behind it even if its
   notification is missed. Closed and hidden fences stay hidden.

## Requirements

- FR-001 Keep the prompt response to foreground changes and recover from missed notifications (DESK-102, DESK-104).
- FR-002 Identify the desktop that hosts the icon view, ignoring other WorkerW windows (DESK-101).

## Living Spec Changes

| Requirement | Area file | Change | Text in docs/specs |
|-------------|-----------|--------|--------------------|
| DESK-101 | docs/specs/desktop.md | change | Fences are lifted only when the desktop hosting the icons (WorkerW or Progman) sits above every shown fence. A plain desktop click or an unrelated WorkerW window does not lift them. |
| DESK-102 | docs/specs/desktop.md | change | After the desktop comes forward, Pickets checks again up to 8 times, 125 ms apart. It also checks the foreground every half second so a missed notification cannot leave fences covered or in front of an app. |

## Success criteria

The nine visible fences in the reported window order come back above the desktop without opening the main
window. Returning to an app restores normal stacking. No hidden fence is shown and no window takes focus.
