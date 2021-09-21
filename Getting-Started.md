In this page we'll go over how to install, configure and run the application included in this repository.

# Plot Bot service
In this section we'll go over how to install the Plot Bot service for automating the plotting of Chia plots.

## Download
Start by opening a terminal and execute the following commands to download the executable. 
People who know what they are doing can install it to another directory. As a beginner it's best to follow the instructions.

```shellscript
# Change current directory to temp folder for downloading the binaries
cd /tmp
# Download the archive from the release page. Change the link to download the right release archive.
wget https://github.com/Jenssels1998/Sels.Crypto.Chia/releases/download/v0.1.0-pre.1/PlotBot_64Bit.tar.gz
# Create directory for the executable and appsetting config file
mkdir -p /opt/plot_bot
# Unpack archive to the new directory. Change the name of the archive here if it doesn't match with the one on the release page
tar -vzxf PlotBot_64Bit.tar.gz -C /opt/plot_bot --strip-components=1
# Change directory and make the file executable
cd /opt/plot_bot && chmod +x Sels.Crypto.Chia.PlotBot
```
