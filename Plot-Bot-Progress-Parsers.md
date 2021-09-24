In this page we'll go over all the current progress parsers that can be used with Plot Bot. <br />
All progress parsers are structured as explained [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json#component-configuration).

## Progress Parsers
### Chia
This progress parser is premade to work with the official Chia plotter.

#### Example
```json
{
"Name": "Chia",
   "Arguments": {
   }
}
```

### MadMax
This progress parser is premade to work with the MadMax plotter.

#### Example
```json
{
"Name": "MadMax",
   "Arguments": {
   }
}
```

### Shared Arguments
Following arguments can be used with all of the below Progress Parsers.

#### TransferExtension
What extension is used when moving a plot to the destination drive.

**Must include the .**

### String
This progress parser will attempt to find the plot that's being created by checking if a word contains a sequence.

#### Example
```json
{
"Name": "String",
   "Arguments": {
       "Filter": "plot-",
       "TransferExtension": ".plot.tmp"
   }
}
```

#### Arguments
##### Filter
The sequence a word must contain before it is considered the plot file name. <br />

For example if you set it to "plot-" and the output files contains the following line: <br />
"Plot Name: plot-k32-2021-09-22-18-43-ddd04edc53daa80558e3647d2962168534c2be320b3599f46b4e83b0f5f7a111" <br />
**plot-k32-2021-09-22-18-43-ddd04edc53daa80558e3647d2962168534c2be320b3599f46b4e83b0f5f7a111** will be used as the plot file name because it contains **plot-**.

### Regex
This progress parser will attempt to find the plot that's being created by checking if a word matches a regex.

#### Example
```json
{
"Name": "Regex",
   "Arguments": {
       "Filter": ".+\.plot",
       "TransferExtension": ".plot.tmp"
   }
}
```

#### Arguments
##### Filter
The regex a word must contain before it is considered the plot file name. <br />
