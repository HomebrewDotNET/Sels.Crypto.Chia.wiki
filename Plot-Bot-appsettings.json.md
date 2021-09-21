In this page we'll go over each setting that can be modified in the appsettings.json file in detail. <br/>
The appsettings.json file contains settings to modify the behaviour of Plot Bot and settings to configure the logging so you can check what Plot Bot is up to.

**The service must be restart for changes to take effect**

## Template
Here is a template that you can copy into the file to get you started:

```json
{
  "AppSettings": {
    "Service.TestMode": true,
    "Service.ConfigFile": "PlotBot.json",
    "Service.Interval": 60000,
    "Service.PlotBot.CleanupCache": false,
    "Service.PlotBot.CleanupFailedCopy":  true
  },
  "LogSettings": {
    "MinLevel": "Information",
    "Directory": "/path/to/log/dir",
    "ArchiveSize": "50",
    "Mail": {
      "MinLevel": "Warning",
      "Sender": "some.sender@mail.com",
      "Receivers": "some.receiver@mail.com;some.other.receiver@mail.com",
      "Server": "127.0.0.1",
      "Port": 587,
      "Username": "SomeUsername",
      "Password": "SomePassword",
      "Ssl": true
    }
  }
}
```

## Configuration
In this section we'll go over each setting and explain what they do and give some examples.

### AppSettings
This section contains settings that modify the behaviour of the service. Be sure to double check these before starting the service. <br/>

#### Service.TestMode
This allows Plot Bot to run in test mode meant to check if your configuration is properly working without starting to plot. <br/>
This is to avoid the waste of resources and ssd endurance.
#### Example
```json
"Service.TestMode": true
```
| Value| Description |
| --- | --- |
| true | This enables test mode |
| false | This disables test mode |

#### Service.ConfigFile
This is the full path to the json config file that contains the settings that Plot Bot will use to create plots. <br/>
If the file doesn't exist Plot Bot will create it with a template inside. <br/>
When using the relative paths it will use the execute directory as root, so only providing the file name will place it next to the executable.

**Could be beneficial to place it on a share on a NAS so you can modify the file using something like notepad++. Plot Bot will hot reload the config when you make changes without restarting the service. This is how I personally do it.**
#### Example
```json
"Service.ConfigFile": "/path/on/nas/share/PlotBot.json"
```

#### Service.Interval
This is how often the service will execute. (Handling finished plotting instances, starting new instances, ...) <br/>
The value is milliseconds.

**Be careful when modifying this value. Setting it too low and you will waste cpu resources for nothing (And spam your logs), setting it too large and it will cause Plot Bot not to start new instances when a instance just finished plotting. The default value of 60000 should be ok is most cases.**
#### Example
```json
"Service.Interval": 60000
```
#### Service.PlotBot.CleanupCache
This allows Plot Bot to clear the cache directories that are configured for Plotters when starting up. This is useful for when service crashes for some reason and wasn't able to clear it's caches.

**Only enable this if no other service/app is using this directory. Plot Bot will recurse through all sub directories and delete all files. I'm not responsible for any deleted file.**
#### Example
```json
"Service.PlotBot.CleanupCache": false
```
| Value| Description |
| --- | --- |
| true | Files will be deleted from any configured cache directory for a Plotter during startup |
| false | No files will be deleted |

#### Service.PlotBot.CleanupFailedCopy
Plot Bot will check any configured drive for plots that failed to copy (Due to the service crashing, ...) during startup. <br/>
It will use the Progress settings from each Plotter to determine the extension that is used during copy.

**Misconfiguring the copy extension will cause Plot Bot to delete any file with said extension during startup. If you accidentally set to .plot it will delete all your plots. I'm not responsible for this.**
#### Example
```json
"Service.PlotBot.CleanupFailedCopy":  true
```
| Value| Description |
| --- | --- |
| true | Plots that failed to copy will be deleted during startup |
| false | No failed plots will be deleted |