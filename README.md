# Submarine data release tools (schema 1)

Local staging only, for reviewed offline or authorized private practice. No network calls, credentials, game automation or changes to SQLite. Use only data you have permission to distribute. A checksum detects accidental corruption; it does not prove the publisher's identity. This package does not implement extension fetching, cache activation or rollback.

## First release
The `release-staging` folder contains version 1 prepared from the existing V2.0.6 reviewed snapshot. Only its `manifest.json` and `releases` folder belong in the private data repository. Do not upload the master SQLite, raw observations, credentials, or development scripts. Keep repository visibility private for staging. Access to private data requires authentication; do not embed a token in an extension.

## Later releases (Windows Command Prompt)
Generate the reviewed snapshot with the existing V2.0.6 exporter, in its original folder next to its original core.js:

```
python "C:\path\to\Extension\export_practice.py" "C:\path\to\Master Database\master.sqlite" "C:\path\to\reviewed-practice.json"
```

Open Command Prompt in the extracted toolkit folder. Use the following commands (replace example paths and advance the version each time data changes):

```
python release_data.py build "C:\path\to\reviewed-practice.json" --version 2 --out release-staging
python release_data.py verify release-staging
python test_release_data.py
```

Upload the new immutable JSON before changing the manifest (or commit both in the same GitHub commit). Keep previous versions for recovery. The script validates shape, duplicate IDs/keys, evidence basis, size, tier counts and SHA-256. It preserves the source snapshot bytes and does not independently review the content, verify answer acceptance or confer redistribution rights. Unassigned categories are permitted. The 20 MiB size limit and 100 answers per prompt are defensive staging limits, not game rules.
