# Plan for Show desktop recovery

Keep the foreground hook and use the existing dispatcher timer for a slower check between bursts.
Read the current foreground window and the desktop host already located by DesktopHelper. Only inspect
the stacking order when the desktop or a fence is in front. Stop checking on shutdown.

## Constitution check

Update the living spec first and test the observed ordering and the missed notification path before
changing the watcher. Keep the existing activation, ordering and hiding rules. Use .NET 8, WPF and xUnit
with no new packages, projects, settings, file access or network activity.

## Verification

Run the unit tests and spec checks, build the UI tests without displaying them locally, then check the
installed app during an actual Show desktop transition. Leave the separate silent startup PR untouched.
