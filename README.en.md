# dsh-break-reminder

[简体中文](./README.md) | **English**

<img src="./icon.svg" width="64" alt="Break reminder icon">

A simple Windows desktop break reminder plugin for DeepSeek Harness (DSH). After a busy stretch, it gently reminds you to get up, stretch, or grab a glass of water.

## Features

- Shows a card in the bottom-right corner of the desktop every **45 minutes** by default; the interval is configurable.
- Silent and does not steal focus; click "Got it" to dismiss it, or it hides automatically after about **10 seconds**.
- Three Chinese messages rotate randomly to avoid consecutive repeats.
- A read-only status below the composer shows "Break in about X minutes"; hover to see the full running status; it wraps naturally next to the clock in narrow windows.
- Timing excludes computer sleep and hibernation. After waking, the remaining interval continues without firing accumulated reminders.
- Follows the DSH plugin lifecycle; only one reminder instance runs per Windows session.

It does not detect sedentary behavior or keyboard/mouse activity, record work behavior, call models or external network services, or require an API key. UI status communication reuses the existing DSH connection. It currently has no break countdown, snooze, sound, statistics, or whale integration.

## Basic information

| Item | Details |
| --- | --- |
| Package | `@local/dsh-break-reminder` |
| Version | `0.2.0` |
| Platform | Windows interactive desktop |
| Implementation | JavaScript Host + Windows PowerShell 5.1 / WPF / C# |
| Display position | Bottom-right of the primary monitor's work area on the Host machine |
| Dependencies | Windows built-in PowerShell and .NET Framework/WPF; no extra npm dependencies |

## Installation

Run the following in the project root with **PowerShell**. The Harness CLI must already be installed:

```powershell
git clone https://github.com/fxy0715/dsh-break-reminder.git
cd dsh-break-reminder
npm run check
$pluginPath = (Get-Location).Path
dsh plugin --profile web add "$pluginPath"
dsh web
```

Stop any old process for the target profile before installing and restarting. When running Harness from source, use `pnpm dsh` inside its repository instead of `dsh`, and pass the absolute path of the plugin directory. When using another profile, replace `web` with its actual name.

The first launch waits for the full reminder interval and does not show a card immediately. Reminders stop when DSH exits. When a browser connects to a remote Host, the card appears on the Host's Windows desktop, not on the browser's computer. The plugin is not published to npm; install it from a local directory.

## Adjusting the reminder interval

`cordis.patch.yml` provides only one config item:

```yaml
- insert:
    - id: dsh-break-reminder
      name: '@local/dsh-break-reminder'
      config:
        intervalMinutes: 45
```

`intervalMinutes` is an integer from **1 to 1440**. After changing it to the desired number of minutes, reinstall the local directory and restart the target profile for the config to take effect. Restarting or reloading the plugin starts a new timing cycle.

Clicking "Got it" or letting the card hide automatically only closes the current card; later reminders still follow the normal interval. Timing continues while Windows is locked; sleep and hibernation are not counted. The plugin does not check whether you actually got up or drank water.

## Reminder example

When the reminder time arrives, a card like the one below appears in the bottom-right corner of the desktop:

![Break reminder card example](./docs/reminder-example.png)

Example text: "忙了一阵了，起来走走、接杯水吧。" ("You've been busy for a while—get up, walk around, and grab some water.") The messages rotate randomly. The card is silent and does not steal focus; dismiss it by clicking "Got it" or wait about 10 seconds. The status below the composer only shows the running status and remaining time; it is not clickable.

## Development and validation

No build or npm install is required; after changing files, validate directly:

```powershell
npm run check
```

`npm run check` checks the JavaScript syntax of the Host and Client. C# compilation can be verified separately in Windows PowerShell:

```powershell
powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "Add-Type -Path .\ReminderClock.cs"
```

`-ExecutionPolicy Bypass` applies only to that check process and does not permanently change the system execution policy. Actual startup loads the PowerShell script, compiles the C#, and creates the WPF window. Automation test scripts for workspace maintenance stay local and are not published with the repository.

| File | Purpose |
| --- | --- |
| `index.js` | Config validation, launching the hidden child process, logging, and cleanup on unload |
| `client.js` | Read-only running status and remaining time below the composer |
| `reminder.ps1` | Reminder messages, scheduling, parent process detection, and single-instance protection |
| `ReminderClock.cs` | Windows clock that excludes sleep and reminder interval calculation |
| `reminder.xaml` | Reminder card layout, colors, and button styles |
| `cordis.patch.yml` | Harness Bundle configuration |
| `locale/` | Chinese and English plugin metadata; the reminder card is currently in Chinese |

Timing uses Windows [QueryUnbiasedInterruptTime](https://learn.microsoft.com/en-us/windows/win32/api/realtimeapiset/nf-realtimeapiset-queryunbiasedinterrupttime) and is unaffected by system date changes. Only one reminder is shown at a time, and missed cycles are not replayed. Apart from the window itself, the plugin stores no user data.

The UI reads the actual backend status every 5 seconds through DSH's authenticated Connection RPC channel; it does not start a separate browser timer to estimate reminder time. When the backend is not ready, has exited, or the connection fails, the corresponding state is shown and polling continues automatically. A pure Headless environment does not display the composer status bar.

## FAQ

**Not seeing a reminder?** Make sure the Host is running on an interactive Windows desktop, PowerShell/WPF is available, the plugin is installed in the current profile, and the configured interval has elapsed. You can also check the running status below the composer. Startup failures appear in Harness logs with the `[dsh-break-reminder]` prefix.

**Still running after disabling DSH?** Normal unloading terminates the reminder process. If the host exits abnormally, the reminder process detects the parent exit within about one second and exits on its own.

**Want to change the reminder messages?** Edit the `$messages` array in `reminder.ps1`, save the file as **UTF-8 with BOM**, and reload the plugin. Windows PowerShell 5.1 needs the BOM to read Chinese scripts reliably.

## Related projects and feedback

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [dsh-composer-clock: Composer clock](https://github.com/fxy0715/dsh-composer-clock)
- [dsh-pet-desktop: Desktop whale](https://github.com/fxy0715/dsh-pet-desktop)
- [Submit issues or suggestions](https://github.com/fxy0715/dsh-break-reminder/issues); include your Windows and Harness versions, installation method, and relevant logs.
