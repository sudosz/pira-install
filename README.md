# Pira Install (Alpha)

Short installation and update commands for [Pira](https://github.com/sudosz/pira), pinned to [immutable 0.1.0-alpha.4](https://github.com/sudosz/pira/releases/tag/v0.1.0-alpha.4). Running the same command later installs or updates the version pinned by the reviewed script. Alpha opt-in is required. These scripts are separate from Pira's native packages.

> [!IMPORTANT]
> Early alpha. Linux Debian package installation passed upstream native CI. This bootstrap's Linux download and verification path were tested; its APT apply was exercised with the administrator command intercepted. The Windows portable and macOS Homebrew bootstrap paths have not been tested on their native operating systems yet. Windows publisher signing and macOS Developer ID/notarization are unavailable; never bypass SmartScreen or Gatekeeper.

## Linux / macOS

```bash
s=$(curl -fsSL https://raw.githubusercontent.com/sudosz/pira-install/main/install.sh) && [[ $s == '#!'* ]] && bash -c "$s" -- --alpha
```

Linux supports Debian/Ubuntu amd64, verifies the pinned `.deb` SHA-256 and uses normal APT confirmation. macOS supports Intel/Apple Silicon with Homebrew already installed: the exact architecture archive and the owner's reviewed cask recipe are checksum-pinned; Homebrew manages the application without overriding quarantine. Rerun to update. No Python or OpenSSL prerequisite.

## Windows (PowerShell)

```powershell
$s=(iwr -useb https://raw.githubusercontent.com/sudosz/pira-install/main/install-alpha.ps1 -ErrorAction Stop).Content; if ([string]::IsNullOrWhiteSpace($s)) { throw 'Empty installer response' }; iex $s
```

The explicit `install-alpha.ps1` filename opts in to early alpha. This compact command executes downloaded code in the active PowerShell session only after a successful nonempty response; prefer saving and inspecting the file first. Windows x64 only. Downloads and verifies the portable ZIP, stages per-user versioned files in LocalAppData, creates a Start menu shortcut, preserves Internet-origin marks and retains older versions/settings. No elevation or native MSI is required. No policy override or application auto-launch. If PowerShell policy refuses the script, do not bypass it; use the official download or [Scoop bucket](https://github.com/sudosz/scoop-pira).

## Review first

The commands execute script code that you choose to download. Inspect the source first and prefer an exact reviewed Git commit in place of `main` when pinning trust. Download the Bash script to a file and run `bash install.sh --alpha --review`, or save the explicit-alpha PowerShell script and run `& $p -Review`. The previous `install.ps1 -Alpha` form remains supported. Review verifies the exact package without installing it. The scripts pin per-platform SHA-256 digests independently verified from the signed Alpha.4 release inventory; they do not claim to independently check Ed25519 on the end-user machine. No untrusted network response is evaluated as another script.

[Release, source and signatures](https://github.com/sudosz/pira/releases/tag/v0.1.0-alpha.4) · [Homebrew tap](https://github.com/sudosz/homebrew-pira) · [Scoop bucket](https://github.com/sudosz/scoop-pira)
