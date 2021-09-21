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