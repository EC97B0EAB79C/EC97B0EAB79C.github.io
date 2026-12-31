---
title: ADB Cheat Sheet
tags:
  - CheatSheet
---
## Commands
### APK

**Install an APK**
```bash
adb install path/to/your_app.apk
```

**Run an APK**
```bash
adb shell am start -n com.yourpackage/.YourMainActivity
```

**Stop an APK**
```bash
adb shell am force-stop package_name
```

### Jobs

Android runs the background jobs of an app with JobScheduler. Each job has an ID.

**Show when the planned jobs can start**
```bash
adb shell dumpsys jobscheduler package_name | grep -E 'JOB #|Enqueue time|Run time'
```

Example output:
```text
  JOB #u0a123/12: c849ffc com.yourpackage/.YourJob
    Enqueue time: -3m47s713ms
    Run time: earliest=+11m12s287ms, latest=none, original latest=none
```

- `/12` is the job ID.
- `Enqueue time`: the app planned this job 3 min 47 s ago.
- `Run time`: the job can start in 11 min 12 s. Android can start it later.
- If a job is not in the list, it is not planned.

**Show the last runs of the jobs**
```bash
adb shell dumpsys jobscheduler package_name | grep -A20 'Job history'
```

- `START` and `STOP` show how long ago a run started and ended.
- `app called jobFinished` means that the job ended by itself.
- Android keeps only the latest runs, so use this command soon after the run.
