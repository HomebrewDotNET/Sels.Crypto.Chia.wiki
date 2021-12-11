In this page we'll go over all the settings in the config file that dictates how Plot Bot will create plots.

**Plot Bot will reload the config if it detects changes. A service restart is NOT required for the changes to take affect. <br />
Some settings will only be used by newly started instances.**

# Template
Here is a template that you can copy into the file to get you started. Plot Bot should generate one as well when starting the service if the file doesn't exist yet:
```json
{
  "Settings": {
    "PoolKey": "MyPoolKey",
    "PoolContractAddress": "MyPoolContractAddress",
    "FarmerKey": "MyFarmerKey",
    "DefaultPlotCommand": "/opt/chia-plotter/build/chia_plot -n ${{PlotAmount}} -r ${{Threads}} -u ${{Buckets}} -t ${{Cache_1}}/ -2 ${{Cache_2}}/ -d ${{Destination}}/ -f ${{FarmerKey}} -c ${{PoolContractAddress}} -w",
    "PlotSizes": [
      {
        "Name": "32",
        "CreationSize": 220.0,
        "FinalSize": 101.4
      }
    ],
    "DriveClearers": [
      {
	"Name": "ZeroByte",
	"Arguments": {}
      },
      {
	"Name": "OgByte",
	"Arguments": {}
     }]
  },
  "Plotters": [
    {
		
      "Alias": "MainPlotter",
      "Enabled": true,
      "Timeout": 12,
      "MaxInstances": 1,
      "Command": {
        "PlotSize": "32",
        "TotalThreads": 4,
        "TotalRam": 4000,
        "Buckets": 128,
        "PlotCommand": null
      },
      "Progress": {
        "Name": "String",
        "Arguments": {
          "Filter": "plot-",
          "TransferExtension": ".plot.tmp"
        }
      },
      "Work": {
        "WorkingDirectory": "/path/to/plotter/working/directory",
        "ArchiveProgressFiles": true,
        "ThrowOnMissingCacheSpace": true,
        "Caches": [
          {
            "Directory": "/path/to/cache/",
            "Distribution": 1.0
          },
          {
            "Directory": "/path/to/temp/cache/",
            "Distribution": 1.0
          }
        ]  
      },
      "Delay": [
        {
          "Name": "ProgressFile",
          "Arguments": {
            "Filter": "Phase 1 took"
          }
        }
      ]
    }
  ],
  "Drives": [
    {
      "Directory": "/path/to/plot/directory",
      "Priority": 1,
      "Alias": "ChiaDriveOne",
      "Enabled": true,
      "Timeout": null,
      "MaxInstances": null
    }
  ]
}
```

## Configuration
In this section we'll go over each setting and explain what they do and give some examples.

### Settings
This section contains some global settings that are used by all Plotters and Drives. <br/>

#### PoolKey
This is the old PoolKey used to create plots. Shouldn't be used anymore since nft plots don't need it but left in for compatibility.

**Can be used a plot command parameter**

##### Example
```json
"PoolKey": "MyPoolKey"
```

#### PoolContractAddress
The pool contract address used to create nft plots.

**Can be used a plot command parameter**

##### Example
```json
"PoolContractAddress": "MyPoolContractAddress"
```

#### FarmerKey
The farmer key used to create plots. Is used to create both og and nft plots.

**Can be used a plot command parameter**

##### Example
```json
"FarmerKey": "MyFarmerKey"
```

#### DefaultPlotCommand
The default plot command used by Plotters when they don't have one defined. Can be used to share a plot command between Plotters.

See the PlotCommand setting for a Plotter [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#plotcommand) on how to create the plot command.

### PlotSizes
In this array we can define multiple custom plot sizes that can be assigned to a Plotter.

#### Name
This is the name for the plot size.

**Can be used a plot command parameter**

##### Example
```json
"Name": "32"
```

#### CreationSize
This is the total amount of space used to create the plot size. This way Plot Bot knows how much cache space is needed to create one plot of this size.

**Size is in the GiB format**
**Can be used a plot command parameter**

##### Example
```json
"CreationSize": 220.0
```

#### FinalSize
This is how large the plot will be once fully plotted. Plot Bot will use this to see if a drive can fit a plot of this size.

**Size is in the GiB format**
**Can be used a plot command parameter**

##### Example
```json
"FinalSize": 101.4
```
### DriveClearers
In this array we can define drive clearers which will attempt to clear disk space when a drive doesn't have enough disk space for a plot. For example Plot Bot can delete Og plots to make room for Nfs plots.

See a list of all drive clearers [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-Drive-Clearers) and how to configure them.



### Plotters
In this array we can define multiple Plotters that each have their own settings on how a plot should be created.

#### Alias
This is a unique name for the Plotter. Plot Bot will use this to identifiy each plotter.

**Modifiying this while the service is running will cause Plot Bot to not start any new plotting instances and wait for the current ones to finish before reloading the config. It's best to not modify this so pick a good name at the start.**

##### Example
```json
"Alias": "MainPlotter"
```

#### Enabled
Setting to enable or disable a Plotter. Can be useful if you don't want Plot Bot to use this plotter but don't want to delete the settings.

##### Example
```json
"Enabled": true
```
| Value| Description |
| --- | --- |
| true | Plot Bot will use this Plotter to create plots |
| false | Plot Bot will ignore this Plotter |

#### Timeout
After how many hours a plotting instance is considered timed out and will be cancelled. Some Plotters like MadMax will get stuck when it runs out of disk space, ram, ... This assures Plot Bot will raise an error and start new instances.

**This is an optional setting. It can be removed or set to null. If no timeout is defined Plot Bot will not cancel any instances that get stuck**

##### Example
```json
"Timeout": 12
```
| Value| Description |
| --- | --- |
| 8 | Plot Bot will cancel a plotting instance if it has been plotting longer then 8 hours |
| Not defined/ null| Plot Bot will not cancel any instances |

#### MaxInstances
How many instances this Plotter can start. Resources will be divided among all instances.

##### Example
```json
"MaxInstances": 3
```

### Command
This section contains settings for defining the plot command that this plotter will use to plot. <br/>

#### PlotSize
What size of plots to create. This should point to a name of a plot size defined in the [PlotSizes](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#plotsizes) section.

**Can be used a plot command parameter**
##### Example
```json
"PlotSize": "32"
```

#### TotalThreads
How many threads total this Plotter can utilize to create plots. Threads are divided among all instances for this plotter.

**Can be used a plot command parameter**
##### Example
```json
"TotalThreads": 4
```

#### TotalRam
How much ram total this Plotter can utilize to create plots. Ram will divided among all instances for this plotter.

**Can be used a plot command parameter**
##### Example
```json
"TotalRam": 4000
```

#### Buckets
How many buckets to use when plotting.

**Can be used a plot command parameter**
##### Example
```json
"Buckets": 128
```

#### PlotCommand
This will be the command that a plotting instance will execute to create plots. <br />
If not defined or set to null the [DefaultPlotCommand](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#defaultplotcommand) will be used. <br/>

In theory you can put down whatever you want here. Most people will put down the chia plot command or the one for the madmax plotter. <br/>
More advanced users might use custom bash scripts instead. The possiblities are endless :P 

The command can make use of parameters that Plot Bot will replace with right value before starting to plot. Here's a list of all current parameters:
| Parameter| Description |
| --- | --- |
| ${{PlotterAlias}} | Alias of Plotter that started the instance. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#alias) |
| ${{PlotterInstance}} | Follow number of the current instance. Will increase for each started instance. A third instance will have 3 as follow number and so on |
| ${{DriveAlias}} | Alias of Drive that the plot will be copied to. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#alias-1) |
| ${{PlotSize}} | Name of plot size that is used for the plot. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#name) |
| ${{PlotAmount}} | How many plots to create. **Will always default to 1 for now. There's no need for an instance to create multiple plots in 1 go.** |
| ${{Threads}} | How many threads to use while plotting. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#totalthreads) |
| ${{Buckets}} | How many buckets to use while plotting. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#buckets) |
| ${{Ram}} | How many ram to use while plotting. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#totalram) |
| ${{Destination}} | Destination directory. This should be the drive directory where the plot will be copied to. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#directory-1) |
| ${{PoolKey}} | Pool key to use for the plot. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#poolkey) |
| ${{PoolContractAddress}} | Pool contract address to use for the plot. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#poolcontractaddress) |
| ${{FarmerKey}} | Farmer key to use for the plot. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#farmerkey) |
| ${{Cache_x}} | Cache directory. **Replace the x with the right number to select the right cache**. For example if you want it to point to the first cache in the list for the Plotter, set it to 1. Want to select the second, set it to 2 and so one. [Setting](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#caches) |
| ${{ChiaCommand}} | Premade command that uses the chia plotter. Follow the instructions [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Getting-Started#chia-plotter) on how to install Chia, otherwise the premade command won't work. |
| ${{MadMaxCommand}} | Premade command that uses the Madmax plotter. Follow the instructions [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Getting-Started#madmax-plotter) on how to install the Madmax plotter, otherwise the premade command won't work. |

**Make sure each time the plot command is called it only creates 1 plot. If you don't Plot Bot won't be able to properly determine the final disk space used and you will run into disk space issues.** <br/>
**If you run Plot Bot in Test Mode it will log the command that it would have used to create plots. Use this to validate if the above parameters are replaced correctly.**

##### Examples
```json
"PlotCommand": "cd /opt/chia-blockchain && . ./activate && chia plots create --override-k -e -f ${{FarmerKey}} -c ${{PoolContractAddress}} -k ${{PlotSize}} -b ${{Ram}} -r ${{Threads}} -u ${{Buckets}} -n ${{PlotAmount}} -t ${{Cache_1}} -2 ${{Cache_2}} -d ${{Destination}}"

"PlotCommand": "/opt/chia-plotter/build/chia_plot -n ${{PlotAmount}} -r ${{Threads}} -u ${{Buckets}} -t ${{Cache_1}}/ -2 ${{Cache_2}}/ -d ${{Destination}}/ -f ${{FarmerKey}} -c ${{PoolContractAddress}} -w"

"PlotCommand": "${{ChiaCommand}}"

"PlotCommand": "${{MadMaxCommand}}"

"PlotCommand": "/scripts/MySuperCoolBashScript.sh ${{PlotAmount}} ${{Threads}} ${{Ram}} ${{Buckets}} ${{Cache_1}} ${{Destination}} ${{FarmerKey}} ${{PoolContractAddress}}"
```

### Work
This section contains what directories this Plotter can use to create plots. <br/>

#### WorkingDirectory
This is the directory where the files containing the plot command output for each instance will be placed. These files are used by the [progress parser](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#progress) to gather extra information. <br/>
Can also be used to debug why an instance isn't creating any plots.

**Could be beneficial to place it on a share on a NAS so you can easily access the files.**
##### Example
```json
"WorkingDirectory": "/share/App/Hive/PlotBot/Plotter"
```

#### ArchiveProgressFiles
If Plot Bot should save the plot command files so they can be accessed later.

**Plot Bot will create a Archive folder in the directory defined by [WorkingDirectory](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#workingdirectory)**
##### Example
```json
"ArchiveProgressFiles": true
```
| Value| Description |
| --- | --- |
| true | Plot Bot will move the output file to the Archive directory |
| false | Plot Bot will delete the output file |

#### ThrowOnMissingCacheSpace
If Plot Bot should throw an error when a cache directory doesn't have enough free disk space left.

##### Example
```json
"ThrowOnMissingCacheSpace": true
```
| Value| Description |
| --- | --- |
| true | Plot Bot will throw an error and not start a new instance when a cache directory doesn't have enough disk space |
| false | Plot Bot will not start a new plotting instance when a cache directory doesn't have enough disk space and skip the Plotter |

### Caches
Array containing what caches the Plotter can use to create plots. This should be directories on the ssd's or ram disks. (at least the fastest disk in your system) <br/>

#### Directory
What directory to use for this cache.

**Can be used a plot command parameter**
##### Example
```json
"Directory": "/mnt/cache/temp"

"Directory": "/mnt/cache"
```

#### Distribution
How much of the [creation size](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#creationsize) this cache actually uses.
Is a value between 0 and 1.

**Plot Bot uses this value to determine if a cache has enough free disk space before starting a new plotting instance.**
**Can be used a plot command parameter.**
##### Example
```json
"Distribution": 1

"Distribution": 0.2
```
| Value| Description |
| --- | --- |
| 1 | This cache will use the full creation size to create a plot |
| 0.5 | This cache will only use 50% of the creation size to create a plot |
| 0.2 | This cache will only use 20% of the creation size to create a plot |

### Progress
In this section we can define a Progress Parser that will try to extract information from the plot command output files. It will for example try and determine what plot is being created. <br/>

See a list of all progress parsers [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-Progress-Parsers) and how to configure them.

### Delay
In this array we can define plot delayers that tell Plot Bot when it is allowed to start a new instance for a Plotter. <br/>
This can be used to stagger start multiple instances for the optimal plotting speed. <br />
For example you can make it so a new instance will only start when the previous instance was started x minutes ago, the previous instance reached stage 3, the previous intance started copying the plot, ...

**This section is optional and can be removed from config.**

See a list of all plot delayers [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-Plot-Delayers) and how to configure them.



### Drives
In this array we can define multiple Drives that all enabled Plotters will attempt to fill up with plots.

#### Alias
This is a unique name for the Drive. Plot Bot will use this to identifiy each Drive.

**Modifiying this while the service is running will cause Plot Bot to not start any new plotting instances and wait for the current ones to finish before reloading the config. It's best to not modify this so pick a good name at the start.**

##### Example
```json
"Alias": "ChiaDriveOne"
```

#### Enabled
Setting to enable or disable a Drive. Can be useful if you don't want Plot Bot to use this drive but don't want to delete the settings.

##### Example
```json
"Enabled": true
```
| Value| Description |
| --- | --- |
| true | Plot Bot will fill up this drive using any enabled Plotter |
| false | Plot Bot will ignore this Drive |

#### Timeout
Can be used to overwrite the [timeout](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#timeout) defined on a Plotter. <br />
Useful when certain drives are way slower to copy to than others.

**This is an optional setting. It can be removed or set to null. If no timeout is defined Plot Bot will not cancel any instances that get stuck**

##### Example
```json
"Timeout": 12
```
| Value| Description |
| --- | --- |
| 8 | Plot Bot will cancel a plotting instance if it has been plotting longer then 8 hours to this drive |
| Not defined/ null | Plot Bot will not cancel any instances for this drive |

#### MaxInstances
How many instances can be started for this drive. <br />
Can be useful to limit if multiple copies slow down the drive.

**This is an optional setting. It can be removed or set to null.**
##### Example
```json
"MaxInstances": 3
```

#### Directory
Directory where plot files will be copied to.

##### Example
```json
"Directory": "/share/ChiaOne"
```

#### Priority
Can be used to give priority to certain drives. Drives with the lowest value will filled up first.

**This is an optional setting. It can be removed or set to null.**
##### Examples
```json
"Priority": 1

"Priority": 99
```

## Component Configuration
Many components in the config use the same structure. Settings like drive clearers, progress parsers and plot delayers are all defined like below

### Template
```json
"Name": "ComponentName",
"Arguments": {
    "Argument1": "SomeValue",
    "Argument2": true,
    "Argument3": 13
}
```

Name dictates what component will be used and Arguments contains a list of arguments used to configure the components. <br />

For which names to use and which arguments each components uses you'll have to consult the right config pages. (They will be linked when going through this page)