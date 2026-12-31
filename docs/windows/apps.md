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
winget install -e --id Deskflow.Deskflow
winget install -e --id LGUG2Z.komorebi
winget install -e --id Microsoft.PowerToys
winget install -e --id AutoHotkey.AutoHotkey
winget install -e --id ImputNet.Helium
winget install -e --id Valve.Steam
winget install -e --id Discord.Discord
winget install -e --id Tencent.VooVMeeting
winget install -e --id Tencent.WeChat.Universal
```

| App | Why |
|---|---|
| Git, GitHub CLI, chezmoi | Needed to apply the dotfiles |
| NanaZip | Opens `.7z` and other archives. The built-in `tar` failed on a large `.7z` with a "truncated" error although the file was fine |
| PowerShell 7, Starship, mise | Shell, prompt and dev tool versions. Their settings are in the dotfiles. mise also installs the Visual C++ runtime |
| Steam | Games. Asks for admin rights to install |
| Discord | Chat and voice. Installs for the current user only, so don't run its install as admin |
| VooV Meeting | Video calls. The international edition of Tencent Meeting, which is a separate package. Adds an update service and allows itself through the firewall on private and domain networks |
| WeChat | Chat. The official app |

Steam and Discord both add themselves to sign-in. Turn that off in **Settings → Apps → Startup**. Uninstalling Steam also deletes the games in its folder.

### Helium

Main browser since 2026-12-30, because Ardia isn't reliable enough on Windows yet. Make it the default in **Settings → Apps → Default apps → Helium → Set default**.

For a clean start, uninstall it and delete `%LOCALAPPDATA%\imput`, which holds every profile. Like other Chromium browsers it deletes history older than 90 days, so export anything worth keeping first.

### Tiling and shortcuts

komorebi tiles the windows, PowerToys provides the search box and AutoHotkey provides the keys. The dotfiles hold all three setups. komorebi is free for personal use only.

Open `%USERPROFILE%\.config\autohotkey\hotkeys.ahk` to start everything. Stop it and restore the windows with **Win+Shift+Esc**.

Start it at sign-in. To undo this, delete the shortcut from `shell:startup`.

```powershell
$s = (New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Startup'))\Tiling and shortcuts.lnk")
$s.TargetPath = "$env:USERPROFILE\.config\autohotkey\hotkeys.ahk"
$s.Save()
```

| Keys | Action |
|---|---|
| Win+Space | Search |
| Win+Enter | New terminal |
| Win+B | Helium |
| Win+arrows | Move between windows |
| Win+Shift+arrows | Move the window |
| Win+1 to 5 | Switch workspace |
| Win+Shift+1 to 5 | Send the window to a workspace |
| Win+F | Fill the screen with the window, or undo |
| Win+T | Float the window, or tile it again |
| Win+- and Win+= | Resize |
| Win+W | Close the window |
| Win+Shift+P | Pause tiling |

The keys step aside while Deskflow has the mouse on the MacBook.

### Deskflow

Shares the laptop's keyboard and mouse with the MacBook, which sits to the right of the monitor. The clipboard is shared too, so anything copied on one can reach the other, passwords included. The dotfiles hold the settings and a starting layout. Rearrange the computers in the app.

1. Apply the dotfiles, then open Deskflow. It starts sharing by itself.
2. Allow it only on private networks. The installer opens the firewall on public ones too, so run this from an elevated prompt:

    ```powershell
    Set-NetFirewallRule -DisplayName 'Deskflow Server','Deskflow Client' -Profile Private
    ```

3. Start it at sign-in. To undo this, delete the shortcut from `shell:startup`.

    ```powershell
    $s = (New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Startup'))\Deskflow.lnk")
    $s.TargetPath = 'C:\Program Files\Deskflow\deskflow.exe'
    $s.Save()
    ```

4. Set up the [MacBook](../macos/apps.md#deskflow).
5. When each computer asks about the other's fingerprint, check that they match, then accept.

Press **Scroll Lock** to keep the mouse on one computer, for example in a game.

## Scoop

Install Scoop, then use it for CLI tools and fonts.

```powershell
```

!!! note
    Scoop shims don't work over SSH until Redirection Guard is turned off for `sshd`. See [SSH](ssh.md#redirection-guard).

### Buckets

### Packages

## Microsoft Store

Apps only available through the Store. winget installs them by their Store ID. Remove one with `winget uninstall --id <id>`.

```powershell
winget install -e --id 9PPFK9B2FP5M --source msstore
```

| App | Why |
|---|---|
| Muse from Meta | Meta's personal AI agent, not the Muse Code command-line tool. It can ask to use files, apps, the camera, the microphone and location. Searching winget for "Muse" doesn't find it, so use the ID |

## Manual Installs

Apps that can't be installed through a package manager.

### Ardia

Second browser, kept for agents to use. The installer is the only option on Windows until [Ardia's winget package](https://github.com/microsoft/winget-pkgs/pull/509965) is approved. Download the x64 installer from [ardia.dev/downloads](https://ardia.dev/downloads/). It installs per user into `%LOCALAPPDATA%\Programs\Ardia` and updates itself.

The installer is unsigned, so it needs [Smart App Control](settings.md#smart-app-control) off. Compare its hash with the one on the GitHub release before running it:

```powershell
Get-FileHash .\Ardia-*-windows-x64-setup.exe
```

For a clean start, uninstall it and delete `%LOCALAPPDATA%\Ardia` and `%LOCALAPPDATA%\Ardia GPUI`.

### Maple Mono NF CN

Terminal font, the same as on macOS. winget doesn't have it, so download `MapleMono-NF-CN.zip` from the [Maple Mono releases](https://github.com/subframe7536/maple-font/releases) and compare its hash with the one on the release page. Extract it, select all the `.ttf` files, then right-click and choose **Install for all users**.

Remove it in **Settings → Personalization → Fonts**.

### Temporary browsers

Installed on 2026-12-29 only to get old data out of them. Uninstall them once that's done.

```powershell
winget install -e --id Google.Chrome
winget install -e --id Google.Chrome.Canary
winget install -e --id Hibbiki.Chromium
```
