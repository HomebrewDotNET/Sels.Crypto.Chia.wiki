In this page we'll go over each setting that can be modified in the appsettings.json file in detail. <br/>
The appsettings.json file contains settings to modify the behaviour of Plot Bot and settings to configure the logging so you can check what Plot Bot is up to.

**The service must be restarted for changes to take effect.**

## Template
Here is a template that you can copy into the file to get you started:

```json
{
  "AppSettings": {
    "Service.TestMode": true,
    "Service.ConfigFile": "PlotBot.json",
    "Service.Interval": 60000,
    "Service.PlottingInterval": "* * * * *",
    "Service.ReduceIdleMessages": true,
    "Service.RetryAfterFailed": true,
    "Service.PlotBot.CleanupCache": false,
    "Service.PlotBot.CleanupFailedCopy":  true,
    "Service.PlotBot.DriveClearers.IdleTime": 60,
    "Service.PlotBot.ValidatePlotCommand": true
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
##### Example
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
##### Example
```json
"Service.ConfigFile": "/path/on/nas/share/PlotBot.json"
```

#### Service.Interval
This is how often the service will check for finished plots. <br/>
The value is milliseconds.

##### Example
```json
"Service.Interval": 60000
```

#### Service.PlottingInterval
The cron schedule that tells when to start new plots. Check [Cron Guru](https://crontab.guru/#*_*_*_*_*) for help on setting up the cron schedule. <br/>

**Be careful when modifying this value. Setting it too low and you will waste cpu resources for nothing, setting it too large and it will cause Plot Bot not to start new instances when a instance just finished plotting. The default value of 60000 should be ok is most cases.** <br/>

##### Example
```json
"Service.PlottingInterval": "* * * * *"
```

#### Service.ReduceIdleMessages
Can be used to reduce the idle messages which are logged to the info file. <br/>

##### Example
```json
"Service.ReduceIdleMessages": true
```
| Value| Description |
| --- | --- |
| true | Will create an idle message when it checked for running plotting instances but nothing was running. Useful as heartbeat to see if service is running |
| false | Only one idle message will be created |

#### Service.RetryAfterFailed
If plotbot is allowed to start new plotting instances if it previously failed to do so. <br/>


**Best to leave this to true when using network shares as sometimes they throw recoverable errors** <br/>
##### Example
```json
"Service.RetryAfterFailed": true
```
| Value| Description |
| --- | --- |
| true | Plot Bot will start new instances even if it failed previously |
| false | Plot Bot will log an error when it failed to start an instance and won't start any new ones |

#### Service.PlotBot.CleanupCache
This allows Plot Bot to clear the cache directories that are configured for Plotters when starting up. This is useful for when service crashes for some reason and wasn't able to clear it's caches.

**Only enable this if no other service/app is using this directory. Plot Bot will recurse through all sub directories and delete all files. I'm not responsible for any deleted file.**
##### Example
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
##### Example
```json
"Service.PlotBot.CleanupFailedCopy":  true
```
| Value| Description |
| --- | --- |
| true | Plots that failed to copy will be deleted during startup |
| false | No failed plots will be deleted |

#### Service.PlotBot.DriveClearers.IdleTime
This is how long drive clearers will wait after they couldn't clear any disk space before trying again. <br/>
The value is minutes. <br/>

**Best to keep this value high to avoid checking the drives too often** <br/>
##### Example
```json
"Service.PlotBot.DriveClearers.IdleTime": 60
```

#### Service.PlotBot.ValidatePlotCommand
If Plot Bot should validate the plotting command before starting a new instance. <br/>
It will check for any unresolved parameters. <br/>

**Best kept enabled as it returns a clear error message when you make a typo, otherwise you might get vague bash errors**
##### Example
```json
"Service.PlotBot.ValidatePlotCommand": true
```
| Value| Description |
| --- | --- |
| true | Throw an error when the plot command contains a parameter that wasn't resolved properly |
| false | Don't perform any checks |

### LogSettings
This contains settings that enable Plot Bot to log messages to files and optionally via mail. <br/>
This will be your primairy way to check what Plot Bot is doing and if it's running properly so do properly configure it.

#### MinLevel
This is the minimum log level and dictates what kind of messages will be logged. <br/>

**Information should be fine once Plot Bot is working correctly in most cases. Settings it lower will spam the log files for nothing so do keep this in mind**
##### Example
```json
"MinLevel": "Information"
```
| Value| Description |
| --- | --- |
| Critical | Logs that have to do with fatal crashes. Always enabled |
| Error | Logs when something couldn't be executed properly but didn't crash the service |
| Warning | Logs when something abnormal happened but it didn't halt the execution of anything |
| Information | Logs that show the general flow of what's happening in the service |
| Debug | Logs that are used for debugging the service and hold no real value |
| Trace| Logs that are used for debugging the service and are the most detailed. These logs will quickly fill up the log files |

#### Directory
Directory where the log files will be placed. <br/>

**Could be beneficial to place it on a share on a NAS so you can easily access the files. I personally keep them open in notepad++ so I can quickly check what Plot Bot is doing**
##### Example
```json
"Directory": "/path/to/log/dir"
```

#### ArchiveSize
Max file size for the log files in MB. Larger files will be placed in the Archive folder.<br/>

**This boils down to personal preference. Some people enjoy small log files while some prefer them larger. 50MB should be fine.**

##### Example
```json
"ArchiveSize": "50"
```

### Mail
This allows Plot Bot to send logs as mails. Useful for warnings and errors <br/>

**This section is optional and can be removed if you don't want to use mail logging**

#### MinLevel
Same as the MinLevel in the above section. This will be used for logs sent by mail.

##### Example
```json
"MinLevel": "Warning"
```

#### Sender
This is the mail address that will be used to send the mails. Authentication will be required for this mail. (Depending on the provider)

##### Example
```json
"Sender": "some.sender@gmail.com"
```

#### Receivers
These are the mail addresses that will receive the mail logs. Multiple addresses can be defined by splitting them with ;

##### Example
```json
"Receivers": "some.receiver@mail.com"

"Receivers": "some.receiver@mail.com; some.other.receiver@mail.com"
```

#### Server
The smtp ip address or hostname for the provider that will send the mails.

##### Example
```json
"Server": "127.0.0.1"

"Server": "smtp.gmail.com"
```

#### Port
The port used to connect with the smpt server.

##### Example
```json
"Port": 587
```

#### Username
The username used for authentication.

##### Example
```json
"Username": "SomeUsername"
```

#### Password
The password/key used for authentication.

##### Example
```json
"Password": "SomePassword"
```

#### Ssl
Whether or not to use ssl when sending the mails. <br/>

**It is recommended to turn this on. Leaving this off will allow potential sensitive information to be leaked.
Most providers should support this. I'm not responsible for any leaked sensitive data.**

##### Example
```json
"Ssl": true
```