# Settings

Current system settings applied after a fresh install.

## Display

Resolution, refresh rate, and scaling. Values differ per machine — see notes.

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

### Smart App Control

Off, because it blocks unsigned apps such as Ardia and has no per-app exceptions. A fresh install starts in evaluation mode, and Windows can turn it on by itself later.

Turn it off in **Windows Security → App & browser control → Smart App Control settings**. Defender and SmartScreen stay on.

## Mouse & Input

Pointer speed, acceleration, and additional input settings.

## Sound

Per-device audio output configuration.

## Power & Sleep

Power plan and sleep/wake behavior.

## Remote Desktop

Remote access configuration.

## Registry

Registry tweaks that can't be set through the UI.
