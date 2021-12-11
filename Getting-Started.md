In this page we'll go over how to install, configure and run the applications included in this repository.

# Plot Bot service
In this section we'll go over how to install the Plot Bot service for automating the plotting of Chia plots.
All command in this section are assumed to be executed as root. Otherwise use sudo. 

## Download
Start by opening a terminal and execute the following commands to download the executable. <br/>
People who know what they are doing can install it to another directory. As a beginner it's best to follow the instructions.

```bash
# Change current directory to temp folder for downloading the binaries
cd /tmp
# Download the archive from the release page. Change the link to download the right release archive.
wget https://github.com/Jenssels1998/Sels.Crypto.Chia/releases/download/v1.0.0-pre/PlotBot.tar.gz
# Create directory for the executable and appsetting config file
mkdir -p /opt/plot_bot
# Unpack archive to the new directory. Change the name of the archive here if it doesn't match with the one on the release page
tar -vzxf PlotBot.tar.gz -C /opt/plot_bot .
# Change directory and make the file executable
cd /opt/plot_bot && chmod +x plotbot
```

## Service
With the files downloaded we can now create the systemd file so Plot Bot can run as a service.

```bash
# Create the service file with nano 
nano /etc/systemd/system/plotbot.service
```

Now copy the content below and save the file:
```
[Unit]
Description=Plot Bot for automating chia plotting
Wants=network-online.target
After=network.target network-online.target remote-fs.target
Conflicts=umount.target
Before=umount.target
StartLimitIntervalSec=0

[Service]
Type=notify
Group=1500
Restart=always
RestartSec=60
ExecStart=/opt/plot_bot/plotbot

[Install]
WantedBy=default.target
```

```bash
# Enable the new service. DO NOT START IT. We still have to configure it.
systemctl daemon-reload && systemctl enable plotbot.service
```

## Service configuration
Before we can start the service we first have to edit the appsettings.json config file. <br/>
This file contains some generic settings to change the behaviour of the service and to enable logging.

Open the file in your favorite file editor (Nano, WinScp, ...) and look into the detailed description [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-appsettings.json) so you know what each setting does.

Example for opening the file:
```bash
nano /opt/plot_bot/appsettings.json
```
## Starting the service
Once the appsettings.json file has been modified we can now finally start the service for the first time.
Make sure **Service.TestMode** is set to true if this is the first time running the service.

```bash
systemctl start plotbot.service
```

If everything is working fine you should see log files created and receive some test mails. <br/>
It should also have created a template file using **Service.ConfigFile**. <br/>
This is the file where we can start defining how Plot Bot will be able to create plots and what drives it should fill up. <br/>
It is normal for the service not to initialize the first time it is started.

## Updating
You can run the following commands to update Plot Bot. <br/>
Be sure to update the url to fetch the right version. <br/>

```bash
# Change current directory to temp folder for downloading the binaries
cd /tmp
# Download the archive from the release page. Change the link to download the right release archive.
wget https://github.com/Jenssels1998/Sels.Crypto.Chia/releases/download/v1.0.0-pre/PlotBot.tar.gz
# Stop plot bot
service plotbot stop
# Unpack the new binaries. Change the name of the archive here if it doesn't match with the one on the release page
tar -vzxf PlotBot.tar.gz 
# Overwrite old version
rm -fv /opt/plot_bot/plotbot && mv plotbot /opt/plot_bot
# Change directory and make the file executable
cd /opt/plot_bot && chmod +x plotbot
# Start plot bot
service plotbot start
```

## Optional installs
Here are some examples for installing certain components if you wish to make use of some of the premade components. <br />
These are optional if you do not wish to use the premade components.

### Chia Plotter
If you want to make use of the premade Chia plotting command execute the following commands to install the Chia plotter:

```bash
# Create directory where we will install Chia into
mkdir -p /opt && cd /opt
# Clone the git repo
git clone https://github.com/Chia-Network/chia-blockchain.git -b latest --recurse-submodules && cd chia-blockchain
# Run the installer
chmod +x ./install.sh && sh install.sh
# Active the virtual envirnment and initialze Chia
. ./activate && chia init
```

### MadMax Plotter
If you want to make use of the premade MadMax plotting command execute the following commands to install the MadMax plotter:

```bash
# Install prerequisites
apt install  -y libsodium-dev  libgmp3-dev  cmake g++ git -y
# Create directory where we will install MadMax into
mkdir -p /opt && cd /opt
# Clone repository
git clone https://github.com/madMAx43v3r/chia-plotter.git && cd chia-plotter && git submodule update --init
# Run installer
./make_devel.sh
```

## Plot Bot configuration
Now the final part will be configuring the Plotters and Drives so Plot Bot can start plotting. (And you can sit back, relax and let Plot Bot handle the dirty work :P)

Using your favorite file editor you can start editing the config file using the detailed description [here](https://github.com/Jenssels1998/Sels.Crypto.Chia/wiki/Plot-Bot-config.json)

You can leave the service running as you change the config around. (Preferably in Test mode if it's the first time) <br/>
Plot bot should reload the config. (Check logs to see if config was valid or not)

If everything seems to be working fine we can edit the appsettings.json and set **Service.TestMode** to false and restart the service:
```bash
systemctl restart plotbot.service
```

Plot Bot should now start plotting. Again check the log files to validate.

Now all that remains is to find something else to do while Plot Bot fills up your drives :P 

If you still need help after going through the guides feel free to join the Discord linked on the github code page. I'll gladly help!