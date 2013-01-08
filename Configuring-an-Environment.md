# Using the Windows Azure Portal to Create a Server

* Open a web browser and login to the [Windows Azure Portal](https://manage.windowsazure.com)
* Click the Virtual Machines tab on the left-hand side
* At the bottom left of the page, click the "+ New" button
* Choose Virtual Machine
* Click Quick Create
* For the DNS name, enter a 15 letter or less name (`DNS_NAME`)
* Select the Ubuntu 12.04.1 LTS image (may be .2 or later when you come to this step)
* Ensure the username is azureuser
* Use a strong password generator (eg strongpasswordgenerator.com, with punctuation and 100-characters)
* Choose West Europe as the location

You will then need to start the virtual machine.

## SSH Access
Windows Azure machines can be accessed using OpenSSH:-

    ssh -l azureuser DNS_NAME.cloudapp.net

You will then need to use the password you chose to ssh to the box. `DNS_NAME` is the name of the server as above.

## Security
These Azure machines are not secure the any real use and need to be hardened.

# Command Line SDK

## Installation
### Mac OS X Installation
The Azure SDK is broken on most Macs.

#### Install homebrew

#### Install Node.JS using homebrew

    brew install nodejs

Add `/usr/local/share/npm/bin` to your PATH, ensuring it occurs before any Mac OS X standard locations. Edit `~/.bashrc`, and either edit the line exporting PATH or add one, for instance, you might want to add

    export PATH=/usr/local/sbin:/usr/local/share/npm/bin:"$PATH"

(`/usr/local/sbin` will be present as part of configuring homebrew).

#### Install the SDK

    npm install azure-cli -g

## Configure the SDK
At a terminal, type:-

    azure account download

Login to any web browser that appears

Then import the .publishsettings file that was automatically downloaded (check your web browsers downloads) - it will have some name prefixed to it (try `ls -la ~/Downloads/*.publishsettings` to find it on a Mac)

    azure account import PATH_TO_publishsettings

Where PATH_TO_publishsettings is the path to the .publishsettings file.
Ignore any 'access is denied errors' - they may be spurious. Check things work by typing:-

    azure account storage list

Further commands are at [this page](http://www.windowsazure.com/en-us/manage/linux/other-resources/command-line-tools/).
