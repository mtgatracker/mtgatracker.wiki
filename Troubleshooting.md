# Stuff that worked for others and might work for you(?)

After troubleshooting sessions, these are the solutions that eventually worked. YMMV, each of these cases was unique in their own way.

## MTGATracker launches, but doesn't ever do anything

In this case, you should see NO changes in the tracker, at all, ever. You will not see decklists, you will not get draft helper, etc.

### Case 1: Wbem was (accidentally) removed from system path

In this case, launching MTGATracker from the command line yielded this error:

```
...
(node:540) UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 1): Error: Command failed: WMIC path win32_process get Name,Processid,ParentProcessId,Commandline
'WMIC' is not recognized as an internal or external command,
operable program or batch file.
...
```

The most important part was **'WMIC' is not recognized as an internal or external command.** If you see this, this may be your issue. To fix, add the directory `C:\Windows\System32\wbem` back onto your path, per [superuser](https://superuser.com/questions/124239/what-is-the-default-path-environment-variable-setting-on-fresh-install-of-window).

### Case 2: Unknown WMIC Exception

In this case, launching MTGATracker from the command line yielded this error:

```
...
Error: Command failed: WMIC path win32_process get Name,Processid,ParentProcessid,CommandLine
Unknown WMIC Exception.
...
```

Thanks windows for that super helpful error message! /s. This occurred for one user with multiple graphics cards. The solution ended up being forcing MTGATracker to run on the _integrated_ graphics card, _not_ the dedicated card.