In this page we'll go over all the current plot delayers that can be used with Plot Bot. <br />
All plot delayes are structured as explained [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#component-configuration).

## Plot Delayers
### LastStarted
This plot delayer will only allow a new instance to be started for a Plotter when the last instance started x minutes ago. 

#### Example
```json
{
"Name": "LastStarted",
   "Arguments": {
       "MinuteDelay": 30
   }
}
```

#### Arguments
##### MinuteDelay
How many minutes an instance must be running before a new instance is allowed to start. <br />

For example setting it to 30 minutes will cause all instances to be staggered by 30 minutes.

### ProgressFile
This plot delayer will only allow a new instance to be started if the command output file of the last started instance contains a certain sequence. 

#### Example
```json
{
"Name": "ProgressFile",
   "Arguments": {
       "Filter": "Phase 1 took"
   }
}
```

#### Arguments
##### Filter
What sequence the output file of the last started instance must contain before a new instance can start. <br />

For example if you set the filter to **Phase 1 took** a new instance will only start if the previous instance already went through the first plotting stage. <br />

If you set it to **Started copy to** a new instance will only start if the previous instance has started to copy the created plot to the destination drive.

Above examples are for when you use the MadMax plotter.