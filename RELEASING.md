# Releasing

One binary, one tag. Everything below runs from the project folder.

## 1. Bump the version

The same number lives in three places; change all of them:

| File | Key |
| :--- | :--- |
| `lisette.toml` | `version = "0.1.0"` |
| `mygo.json` | `"version": "0.1.0"` |
| `README.md` | if it mentions a version |

## 2. Build and check

```sh
lis test                          # 11 tests; skip optional parts when their tools or fixtures are absent
release.cmd                       # -> docx2md.exe, 11 MB, icon + version info + DPI manifest
```

`release.cmd` runs `lis build`, copies `mygo.json` and `resources/icon.png` into
`target/`, and builds through `go tool mygo build -skip-installer` so the exe
carries the Windows resources. Verify what the exe says about itself:

```powershell
(Get-Item .\docx2md.exe).VersionInfo | Format-List ProductName, FileVersion
```

## 3. Tag and release

```sh
git commit -am "chore: release v0.1.0"
git tag -a v0.1.0 -m "docx2md v0.1.0"
git push origin main
git push origin v0.1.0
sha256sum docx2md.exe > docx2md.exe.sha256
gh release create v0.1.0 docx2md.exe docx2md.exe.sha256 \
  --title "docx2md v0.1.0" --notes-file .release-notes.md
```

Write `.release-notes.md` first (keep it to what changed and what to install —
see the 0.1.0 release for the shape). It is not committed.

## 4. After the release

- Check the releases page downloads and the exe runs on a clean machine (pandoc
  must be installed separately — the app says so in its log if it is missing).
- Nothing to publish elsewhere: the repo's social preview is
  `assets/social-preview.png`, uploaded once in **Settings → Social preview**.

## Notes

- There is no CI job. Building needs the Lisette compiler (`lis`), Go 1.27+ and
  the MyGo tool, and this machine installs `lis` without a record a runner could
  reproduce; a workflow would need a pinned install path first.
- The exe embeds its icon and version info, so it is shipped alone. `icon.png`
  beside it is not needed.
