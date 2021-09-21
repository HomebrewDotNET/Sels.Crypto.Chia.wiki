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
#### Examples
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

#### Examples
```json
"Service.ConfigFile": "/path/on/nas/share/PlotBot.json"
```
