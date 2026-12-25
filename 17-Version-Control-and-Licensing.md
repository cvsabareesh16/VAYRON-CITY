# 17 — GitHub, Backups and Asset Licensing

## What belongs in Git

- C# source.
- Unity scenes, prefabs, materials, ScriptableObjects and settings.
- Blender source files of manageable size.
- Documentation.
- Original small textures/audio.
- Asset license records.

## What should normally be ignored

- Unity Library, Temp, Obj, Build, Builds, Logs, UserSettings.
- Blender caches and temporary renders.
- Generated build outputs.
- Credentials, private keys and tokens.
- Third-party assets that cannot legally be redistributed.

## Git LFS

Use Git LFS for large binary source assets only after understanding storage and bandwidth quotas. LFS stores pointers in Git while large objects are stored separately. Check current plan limits and billing before adding large files.

Official docs: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage

## Commit rhythm

Examples:
- `docs: add downtown production plan`
- `art: add modular sidewalk mesh`
- `gameplay: add player movement prototype`
- `fix: prevent vehicle reset inside geometry`

Commit small, tested changes. Use branches for risky work. Keep a separate backup of important project files.

## Asset licensing

For every asset record creator, URL, license, download date, attribution, modification rights, commercial-use rights and redistribution restrictions.

Unity Asset Store assets are licensed from their publishers under the applicable EULA; do not assume a purchase allows redistribution of the raw asset. Check whether an item is marked Restricted or has a non-standard license.

Official Unity Asset Store EULA FAQ: https://assetstore.unity.com/browse/eula-faq

Blender software is free/open source, but that does not mean every model downloaded from the internet is free to use. Check each asset's license separately.

## Open-source project decision

A public GitHub repository is not automatically open source. Do not add an open-source license unless you intend to grant reuse rights. Keep proprietary game content and third-party licensed files protected.
