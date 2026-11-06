# Logging
Logs can be viewed from Console or Terminal by filtering the subsystems `nl.root3.support` (Support App), `nl.root3.support.helper` (Privileged Helper Tool) and `nl.root3.catalog` (App Catalog). For the App Auto-Patch integration, filter `nl.root3.support` with category `AppAutoPatch`.

An example to stream current logs in Terminal for troubleshooting:
```
log stream --debug --info --predicate 'subsystem CONTAINS "nl.root3.support"'
```

Or get logs from the last hour:
```
log show --last 24h --debug --info --predicate 'subsystem CONTAINS "nl.root3.support"'
```