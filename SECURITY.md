# Security

## Report a vulnerability

Email [hello@songhold.io](mailto:hello@songhold.io) with the affected Songhold version, operating system, expected behavior and what you observed. Include enough detail to reproduce the issue on a test installation you control. Please keep reports private while the issue is under review.

Leave out passwords, sign-in links, cookies, recovery codes, private keys, personal information and full logs. If you suspect an installer has changed, include its filename, release tag and the SHA-256 digest you computed.

## Check a download

Find the exact tag and filename on the [Songhold releases page](https://github.com/peavers-code/songhold-releases/releases). Run the command for your system in the download directory, substituting the name of the file you downloaded.

| System | Command |
| --- | --- |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 -LiteralPath .\Songhold-windows-x64-setup.exe` |
| macOS | `shasum -a 256 Songhold-mac.dmg` |
| Linux | `sha256sum Songhold-linux-x64.AppImage` |

Compare all 64 hexadecimal characters with the SHA-256 digest for that file. Ignore capitalization and the `sha256:` prefix. If you use the GitHub CLI, this command lists the published [asset digests](https://docs.github.com/en/rest/releases/assets) for a specific release. Replace `v0.5.1` with your tag.

```sh
gh api repos/peavers-code/songhold-releases/releases/tags/v0.5.1 --jq '.assets[] | [.name, .digest] | @tsv'
```

If the digest differs or is missing, leave the installer unopened and contact us. A match shows that the file agrees with GitHub's published copy. Someone able to replace both the file and the published digest could still fool this check.
