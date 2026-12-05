# SafeChange privacy policy

Last updated: 2026-12-05

SafeChange is a Forge app that runs on Atlassian's own platform. It does not have its own servers.

## What it stores
- **Settings** (which Confluence page is the hazard log, FDA product codes, whether FDA lookups are on) in Forge app storage on Atlassian.
- **Risk reviews** (hazard ID, decision, note, linked test key, the reviewer's Atlassian account ID, time, change fingerprint) as a Jira issue property on the issue they belong to. Names are looked up from Atlassian when shown and never stored.
- **A cache of the parsed hazard log**, in Forge app storage, keyed by page version.

## What leaves Atlassian
- **Only one call:** a lookup to the public FDA recall API (api.fda.gov), which sends hazard words from your hazard log (for example "bolus" or "occlusion") and FDA product codes. It never sends code, issue text, user details or patient data. A site admin can turn it off on the SafeChange page.
- The hazard model runs inside the app. No outside AI service is called.

## What it never does
- It does not read or store patient data, and it is not meant for patient data. Do not put patient data in hazard logs or Jira issues.
- It does not sell, share or track anything.

## Removing data
Uninstalling the app removes its Forge storage. Review records stay on your Jira issues as issue properties until you delete those issues or properties.

## Contact
Open an issue at https://github.com/KushagraRishi/safechange-forge/issues
