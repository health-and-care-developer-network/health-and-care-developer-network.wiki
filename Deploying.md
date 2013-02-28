# Overview
The build outputs a naive, unsigned apt repository which contains only the latest packages. Some of these packages may be effectively duplicates of previously built ones - the build system has no way of knowing. A sophisticated package manager on top of, say, `reprepro`, can do, but this is not currently in scope. The build does not keep an archive of previous builds.

Deployment involves remotely synchronising this apt repository onto the target machine, updating apt, and then installing (or, for an upgrade, using dist-upgrade) the desired package. The desired package will automatically pull in all of its dependencies and install suitable configuration.

Deployment does not currently make use of machine profiles, but this would be a logical next step.

# Deployment Steps

## Preparing for a First Installation
1. Make sure `ssh` is running on the server to be deployed on
2. Make sure `.ssh` has been created, and `authorized_keys` exists in it with the correct public key for your local account.
3. `ssh` to the the server to be deployed on
4. Make sure apt is up-to-date and the server is current: `sudo apt-get update && sudo apt-get --yes --purge --auto-remove --no-install-recommends dist-upgrade && apt-get --yes --purge autoremove` (the final steps removes any relict packages from Azure's build). You may have to make decisions about config files (choose N) and grub (choose sda1). Sorry - that's a flaw in Azure / Ubuntu's cloud-init software.
5. In a terminal prompt, create a skeleton folder structure: `mkdir -p ~/Documents/health-and-care-developer-network/release/packages`.
6. Check the hostname matches that externally. On Azure, in a terminal, run `sudo hostname SERVER_NAME` to set the hostname.
7. On Azure, check that your administrator has configured the locale correctly. To be safe, run the following `sudo dpkg-reconfigure locales && sudo apt-get --yes install language-pack-en && sudo locale-gen en_GB.UTF-8`
8. Exit ssh and then log back on with ssh. Reboot if so directed with `sudo shutdown -r now`
9. Install a reference to the secure apt repository (see below) then follow the steps from 'Installing a package'
10. _On all servers on Azure_: Create a file `/etc/hdn-hostname-internal` and put in the *internal* IP address (on Azure, this is usually a 10.0.0.0/8 address). This is because Azure is a broken set up.
11. _Only for production servers_: Create a file `/etc/hdn-hostname` and put the production full host name in, eg for data, put `data.developer.nhs.uk` and for services `services.developer.nhs.uk`. Do not put in a trailing new line (not that `vi` does. The simplest way is, as root, to do `printf 'CHOSEN_HOSTNAME.developer.nhs.uk' >/etc/hdn-hostname`).

_Note_: Step 4 is not quite perfect. It is possible for a build server to have a different set of referenced packages to the deployment server. This is a weakness in Ubuntu / Debian's deployment system. There are solutions to this, but this is out-of-scope.

### Installing a reference to the Secure Apt Repository
The secure apt repository can be served over http and https, but, due to a lack of suitable infrastructure, this is not the way we can configure servers currently. Follow the instructions for Configuring by hand.

#### Configuring by hand
1. `ssh` on to the server to be deployed onto, and `mkdir -p ~/Documents/health-and-care-developer-network/release/secure-apt-repositories/hdn/archive/`
2. Exit from ssh
3. `ssh` on to the build server
4. `rsync` the secure apt repository to the server to be deployed onto: `rsync -a -v ~/Documents/health-and-care-developer-network/release/secure-apt-repositories/hdn/archive/ USER@SERVER:Documents/health-and-care-developer-network/release/secure-apt-repositories/hdn/archive/` where `USER` is the remote user and `SERVER` is the server to be deployed onto. If the operation times out, check that the firewall is not barring outbound ssh (turn is off with `sudo hdn-firewall off`, repeat, then turn on with `sudo hdn-firewall on`).
5. Exit from ssh
6. `ssh` on to the server to be deployed onto, and run `~/Documents/health-and-care-developer-network/release/secure-apt-repositories/hdn/archive/hdn.sh file`. Follow password prompts.

_Note: A sophisticated user should be able to reduce the steps above if using multiple terminals_

#### Configuring to use a remote http repository
1. Choose the remote repository to use. In this case, we shall call it `HTTP_SERVER`
2. `ssh` on to the server to be deployed on
3. Type `curl -fsSkL http://HTTP_SERVER/repositories/apt/hdn/hdn.sh | bash`
4. Follow the password prompts

## Installing the Latest Build Repository
1. `ssh` on to the build server, or any other server acting as a build archive.
2. If configured by hand, and only if configured by hand, `rsync` the secure apt repository to the server to be deployed onto: `rsync -a -v ~/Documents/health-and-care-developer-network/release/secure-apt-repositories/hdn/archive/ USER@SERVER:Documents/health-and-care-developer-network/release/secure-apt-repositories/hdn/archive/` where `USER` is the remote user and `SERVER` is the server to be deployed onto. If the operation times out, check that the firewall is not barring outbound ssh (turn is off with `sudo hdn-firewall off`, repeat, then turn on with `sudo hdn-firewall on`). Note that this command will _not_ delete any existing packages, although they won't be listed as installable packages.
3. `sudo apt-get update`

## Installing a package
1. Follow the steps for Installing the Latest Build Repository
2. `sudo apt-get --yes --purge --auto-remove --no-install-recommends dist-upgrade`
3. `sudo apt-get install PACKAGE_NAME` where `PACKAGE_NAME` is the appropriate package, usually one of:-

* `hdn-services` for the services
* `hdn-data` for the data

## Upgrading a package
1. Follow the steps for Installing the Latest Build Repository
2. `sudo apt-get --yes --purge --auto-remove --no-install-recommends apt-get dist-upgrade`

# Troubleshooting

* The `hdn-firewall` triggers have been known not to fire, causing services to be blocked. This can be remedied by `sudo restart hdn-firewall`. If this fails, try `sudo hdn-firewall off` (note the different syntax; the latter bypasses Ubuntu's upstart system).
* It is highly recommended to restart the server if an apt `dist-upgrade` or `upgrade` is performed, and after a package is installed for the first time.
