> [!IMPORTANT]  
> **Work in Progress**
> This is a brand new app in an alpha state, and documentation / initial release aren't complete yet. If you have stumbled upon this, you probably want to hold off on trying to install it until this banner is removed.

# Installation
## Manual Installation
1. Download the latest release here and place it in a directory of your choice.
2. Run `Install.bat` in the home directory of the release simply by double clicking on it or any other means of choice.
3. Run `RefreshMonitorSettings.bat` in the settings directory of the release and then modify `settings.json` in the same directory as needed.
> [!TIP]
> It's highly recommended to create an app called something like `Desktop Fallback` in the Sunshine Web UI which is default except doesn't use global prep commands. 
> This way if your computer crashes or otherwise is cold booted first thing before the stream, you will still have a fallback option which will allow you to access your PC to sign in so this script can start to work.

# Features
Sunshine Automation Suite has the ability to set any of the below based on configuration of your choice while you are streaming a game from your Windows PC using Sunshine:
* Display Settings
  * Resolution
  * Refresh Rate
  * HDR Enablement
  * Display Enablement
  * Primary Display

# Requirements
* Windows 10 or 11
  * Theoretically may work back to Windows 7, but only verified on Windows 10/11
* [Sunshine](https://github.com/LizardByte/Sunshine) v0.21.0 or later (in earlier versions, client syncing features of this app will not work)
* If using Windows 11, you may need to set the default terminal to Windows Console Host to workaround bug in Windows Terminal:
  * Find it at: `Settings > System > For Developers > Terminal [Let Windows decide] >> (change to) >> Terminal [Windows Console Host]`
  * Or, for older versions of Windows 11: `Settings > Privacy & security > Security > For developers > Terminal [Let Windows decide] >> (change to) >> Terminal [Windows Console Host]`
* In the Sunshine Web UI, make sure you leave `Audio/Video > Output Name` blank (like it is by default after Sunshine install), otherwise it could cause breaking behavior with this script.

# Troubleshooting
* If you are having issues with Sunshine initializing a stream improperly since display updates are still in progress (eg it loads frozen and need to be quit/resumed), or feel that it is taking too long for Sunshine streams to start, see the `stream_start_delay` setting in the application configuration section.
* The script will stop working if you move the folder where it is installed, simply reinstall it to resolve that issue.
* Due to Windows API restrictions, this script does not work on cold reboots (hard crashes or shutdowns of your computer).
  * If you are cold booting before game streaming stream, see recommended additional installation instructions for a workaround.
* Plugging in and unplugging monitors in rare situations may change monitor output identifying information. That may in turn cause this app to stop functioning properly.
  * To fix this, simply run `RefreshMonitorSettings.bat` in the settings directory where you installed Sunshine Automation Suite (`C:\Program Files\SunshineAutomationSuite` by default) and then update `settings.json` as desired.
* This app does not technically support running multiple game streams at once via Sunshine- the first stream to start and the last stream to end will be honored essentially.
* There is a known issue where monitor locations relative to one another in a multi monitor setup may not be reverted correctly after a game stream ends (they may end up in a for example a horizontal row). This is also a limitation I observed in other display settings tools out there such as NirSoft's super useful [MultiMonitorTool](https://www.nirsoft.net/utils/multi_monitor_tool.html), so I assume is a limitation within the Windows display settings APIs themselves.

# Settings:
Required settings can be found under `settings/settings.json`. Here you can tell Sunshine Automation Suite what settings to change while you're game streaming via Sunshine and how to do so.
## Monitor Settings
Monitors are presented in a list in the settings file, and each monitor in that list has the below options. Please note monitors not specified in the file will simply not be modified, and monitor settings will be set to exactly as they were when the game stream started once the game stream is manually quit or otherwise times out.
```yaml
# ID of a display target (eg monitor) of your PC- populated by running `RefreshMonitorSettings.bat`
id: 0
# Friendly name of the display target- mostly for reference, populated by running `RefreshMonitorSettings.bat`
name: ""
# Options for automating a monitor's resolution while streaming a game via Sunshine:
# DISABLE_MONITOR- disable the monitor (Power state of the monitor will not be directly changed, but video signal will no longer be output to it)
# SYNC_RESOLUTION_TO_CLIENT- Set monitor resolution (including refresh rate) based on Moonlight client settings
# CUSTOM- change resolution settings to custom values based on a `custom_resolution_while_streaming` parameter with attributes `width` `height` and optionally `refresh_rate`.
# NO_CHANGE- do not change resolution settings
resolution_while_streaming: "NO_CHANGE"
# Options for automation a monitor's HDR enablement while streaming a game via Sunshine:
# SYNC_HDR_TO_CLIENT- Set HDR enablement based on Moonlight client settings
# ENABLE- Always enable HDR
# DISABLE- Always disable HDR
# NO_CHANGE- do not change HDR settings
hdr_while_streaming: "NO_CHANGE"
# Boolean option for whether a monitor should be set as the primary display while streaming a game via Sunshine. Note only one monitor may have this set to true. 
# If this option is not specified, primary display settings for the monitor will never be changed. 
primary_while_streaming: false
```

## Example
An example of the `settings/settings.json` file can be found below:
```json
{
    "monitors": [
                    {
                        "name":  "High Rate240",
                        "id":  4352,
                        "primary_while_streaming":  true,
                        "resolution_while_streaming":  "SYNC_RESOLUTION_TO_CLIENT",
                        "hdr_while_streaming":  "SYNC_HDR_TO_CLIENT"
                    },
                    {
                        "name":  "AW3423DWF",
                        "id":  4353,
                        "resolution_while_streaming":  "DISABLE_MONITOR"
                    }
                ]
}
```

# Application Config
There are some advanced application configuration settings under `app/config.json` which you can update manually if desired. See below for default values and more info:
```yaml
# Log level for the application logs, options: Error|Warning|Info|Debug
log_level: "Info"
# Delay (in seconds) after script completes to allow sunshine to start the stream
# Higher values ensure that automations are complete by the time the stream starts (eg giving a monitor time to wake up)
# Lower values mean for shorter loading screens when starting a streaming session, but might lead to freezes if settings are mid change while Sunshine initializes the stream
stream_start_delay: 8,
# Delay (in seconds) after sunshine is no longer streaming for the script to cancel itself and revert any streaming automations
# Context: Quitting a session in moonlight also reverts any streaming automations- this mechanism handles sessions which end unexpectedly (eg internet outage)
stream_end_grace_period: 300,
# How often (in seconds) to check if Sunshine is still streaming when waiting for the stream to end.
stream_polling_interval: 2,
# The location where Sunshine is installed- needs to be correct for a successful install of this app, since we need to tell Sunshine config to call this app on stream start and quit.
sunshine_config_path: "$env:ProgramFiles\\Sunshine\\config\\sunshine.conf"
```

# See Also
* Sunshine Automation Suite is built on my own <a href="https://github.com/patrick-theprogrammer/WindowsDisplayManager">WindowsDisplayManager</a> PowerShell module. For very advanced usage, you can simply install that module and write your own powershell scripts with it.