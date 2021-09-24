In this page we'll go over all the settings in the config file that dictates how Plot Bot will create plots.

**Plot Bot will reload the config if it detects changes. A service restart is NOT required for the changes to take affect. Some settings will only be used by newly started instances**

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
        "Name": "OgDate",
        "Arguments": {
          "Threshold": "07/07/2021"
        }
      }
    ]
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
        "Caches": [
          {
            "Directory": "/path/to/cache/",
            "Distribution": 1.0
          },
          {
            "Directory": "/path/to/temp/cache/",
            "Distribution": 1.0
          }
        ],
        "WorkingDirectory": "/path/to/plotter/working/directory",
        "ArchiveProgressFiles": true,
        "ThrowOnMissingCacheSpace": true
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