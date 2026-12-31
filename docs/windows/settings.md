# Settings

Current system settings applied after a fresh install.

## Display

Resolution, refresh rate, and scaling. Values differ per machine.

### Laptop with the desk monitor

The laptop sits to the lower left of the monitor. In **Settings → System → Display**, choose **Extend these displays** and set:

| Screen | Resolution | Refresh rate | Scale | Position |
|---|---|---|---|---|
| KOORUI G2721P (main display) | 2560 × 1440 | 144 Hz | 100% | Right |
| Laptop screen | 1920 × 1200 | 60 Hz | 150% | Left, with its top edge level with the middle of the monitor |

Set the refresh rate under **Advanced display**. While the screens mirror each other, 1440p only offers 60 Hz.

Windows remembers a separate layout for the monitor alone, so check that it's also at 144 Hz with the lid closed. The monitor's full 200 Hz needs its DisplayPort input. Its HDMI inputs stop at 144 Hz.

## System

Hostname, timezone, and other system-level preferences.

Run these from an elevated PowerShell prompt:

```powershell
Set-TimeZone -Id 'Tokyo Standard Time'
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
Enable-ComputerRestore -Drive 'C:\'
Checkpoint-Computer -Description 'Fresh install, before setup' -RestorePointType MODIFY_SETTINGS
```

`RemoteSigned` lets local PowerShell scripts run, which chezmoi needs. Undo it with `Set-ExecutionPolicy Undefined -Scope CurrentUser`.

### Secure Boot and encryption

Turn on Secure Boot before encryption, because changing it later can make Windows ask for the recovery key.

1. Shut down, hold **F2** and press the power button.
2. Press **F7**, then set **Security → Secure Boot → Secure Boot Control** to **Enabled**. Save with **F10**.
3. In Windows, turn on **Settings → Privacy & security → Device encryption**. Signing in with a Microsoft account can start it automatically.
4. Save the [recovery key](https://account.microsoft.com/devices/recoverykey) in Bitwarden.

Check both from an elevated prompt:

```powershell
Confirm-SecureBootUEFI
manage-bde -status C:
```

### Smart App Control

Off, because it blocks unsigned apps such as Ardia and has no per-app exceptions. A fresh install starts in evaluation mode, and Windows can turn it on by itself later.

Turn it off in **Windows Security → App & browser control → Smart App Control settings**. Defender and SmartScreen stay on.

## Network Shares

The NAS shares are pinned in File Explorer by address, without drive letters. They need no reconnecting at sign-in and don't show errors when the laptop is away from home.

1. Save the login before opening any share. Windows can otherwise connect to a public share as a guest, and then refuse the private ones. Leave `/pass` empty so it asks for the password:

    ```powershell
    cmdkey /add:<server> /user:<user> /pass
    ```

2. Pin the shares:

    ```powershell
    $shell = New-Object -ComObject Shell.Application
    '<share>', '<share>' | ForEach-Object { $shell.Namespace("\\<server>\$_").Self.InvokeVerb('pintohome') }
    ```

To undo it, right-click each share in File Explorer and choose **Unpin from Quick access**, then run `cmdkey /delete:<server>`.

## Mouse & Input

Pointer speed, acceleration, and additional input settings.

## Sound

Per-device audio output configuration.

## Power & Sleep

Closing the lid does nothing when plugged in, so the laptop keeps running on the monitor. On battery it sleeps. Run from an elevated prompt:

```powershell
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 1
powercfg /setactive SCHEME_CURRENT
```

To undo it, set the first value back to `1` (sleep).

MyASUS then suggests opening the lid for the best performance, probably because a closed laptop sheds less heat. Dismiss it for everyday use, and open the lid for long gaming sessions.

When plugged in, the screen turns off after 10 minutes and the laptop never sleeps by itself:

```powershell
powercfg /change monitor-timeout-ac 10
powercfg /change standby-timeout-ac 0
```

A fresh install used 5 minutes for both.

## Remote Desktop

Remote access configuration.

## Registry

Registry tweaks that can't be set through the UI.
