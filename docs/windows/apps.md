# Applications

## Windows Update

Update Windows and Microsoft Store apps before installing anything else.

## Winget

Core apps installed via winget. Remove one with `winget uninstall --id <id> -e`.

```powershell
winget install -e --id Git.Git
winget install -e --id GitHub.cli
winget install -e --id twpayne.chezmoi
winget install -e --id M2Team.NanaZip
winget install -e --id Microsoft.PowerShell
winget install -e --id Starship.Starship
winget install -e --id jdx.mise
```

| App | Why |
|---|---|
| Git, GitHub CLI, chezmoi | Needed to apply the dotfiles |
| NanaZip | Opens `.7z` and other archives. The built-in `tar` failed on a large `.7z` with a "truncated" error although the file was fine |
| PowerShell 7, Starship, mise | Shell, prompt and dev tool versions. Their settings are in the dotfiles. mise also installs the Visual C++ runtime |

## Scoop

Install Scoop, then use it for CLI tools and fonts.

```powershell
```

!!! note
    Scoop shims don't work over SSH until Redirection Guard is turned off for `sshd`. See [SSH](ssh.md#redirection-guard).

### Buckets

### Packages

## Microsoft Store

Apps only available through the Store.

## Manual Installs

Apps that can't be installed through a package manager.

### Ardia

Main browser. winget doesn't have it, so download the x64 installer from [ardia.dev/downloads](https://ardia.dev/downloads/). It installs per user into `%LOCALAPPDATA%\Programs\Ardia` and updates itself.

The installer is unsigned, so it needs [Smart App Control](settings.md#smart-app-control) off. Compare its hash with the one on the GitHub release before running it:

```powershell
Get-FileHash .\Ardia-*-windows-x64-setup.exe
```

Make it the default in **Settings → Apps → Default apps → Ardia → Set default**.

### Maple Mono NF CN

Terminal font, the same as on macOS. winget doesn't have it, so download `MapleMono-NF-CN.zip` from the [Maple Mono releases](https://github.com/subframe7536/maple-font/releases) and compare its hash with the one on the release page. Extract it, select all the `.ttf` files, then right-click and choose **Install for all users**.

Remove it in **Settings → Personalization → Fonts**.

### Temporary browsers

Installed on 2026-12-29 only to move old data into Ardia. Uninstall them once that's done.

```powershell
winget install -e --id Google.Chrome
winget install -e --id Google.Chrome.Canary
winget install -e --id Hibbiki.Chromium
winget install -e --id ImputNet.Helium
```
