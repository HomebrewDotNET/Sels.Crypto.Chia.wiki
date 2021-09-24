In this page we'll go over all the current drive clearers that can be used with Plot Bot. <br />
All drive clearers are structured as explained [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#component-configuration).

## Drive Clearers
### OgDate
This drive clearer will attempt to free disk space by checking when a plot was created.

**Sub directories will also be searched.** <br />
**In Test Mode it will log what files it would have deleted instead of deleting them.** <br />
#### Example
```json
{
"Name": "OgDate",
   "Arguments": {
       "ThresHold": "07/07/2021",
       "AdditionalDrives": "/path/to/og/plots; /path/to/other/directory/with/og/plots"
   }
}
```

#### Arguments
##### ThresHold
Plots created before this date will be cleared to make space for new plots.

**Date format is Day/Month/Year.** <br />
**Pooling was released on 07/07/2021 so if you didn't create any plots after that you can use this date to replot.** <br />

##### AdditionalDrives
Directories containing og plots. <br />
By default this drive clearer will only search the directories defined by [Drives](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#drives). <br />

**Plot Bot will check the mount point to see if 2 directories are mounted on the same drive before deleting any of plots** <br />
**Multiple directories can be defined by splitting them with ;** <br />