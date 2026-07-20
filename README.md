# c-hk-tally-builds

This repository is used to maintain and publish release builds for the HK Tally Connector.

## Purpose

- Store release versions of the Tally Connector.
- Keep build files organized by version.
- Make new releases available for deployment and distribution.
- Maintain release history for future reference.

## Release Process

For every new version:

1. Create a folder with the version number (e.g., `1.10.14`).
2. Add the required release/build files.
3. Commit the changes.
4. Push the commit to this repository.

## Naming Convention

```
<major>.<minor>.<patch>
```

Example:
- `1.10.13`
- `1.10.14`
- `1.10.15`

---

**Note:** This repository is intended only for release builds and related release artifacts. Source code changes should be made in the main Tally Connector repository.
