# Overview
The build outputs a naive, unsigned apt repository which contains only the latest packages. Some of these packages may be effectively duplicates of previously built ones - the build system has no way of knowing. A sophisticated package manager on top of, say, `reprepro`, can do, but this is not currently in scope. The build does not keep an archive of previous builds.

Deployment involves remotely synchronising this apt repository onto the target machine, updating apt, and then installing (or, for an upgrade, using dist-upgrade) the desired package. The desired package will automatically pull in all of its dependencies and install suitable configuration.

Deployment does not currently make use of machine profiles, but this would be a logical next step.

# Deployment Steps

## Preparing for a First Installation
1. Make sure `ssh` is running on the server to be deployed on
2. Make sure `.ssh` has been created, and `authorized_keys` exists in it with the correct public key for your local account.
3. `ssh` to the the server to be deployed on
4. Make sure apt is up-to-date and the server is current: `sudo apt-get update && sudo apt-get --yes --purge --auto-remove --no-install-recommends apt-get dist-upgrade'. You may have to make decisions about config files and grub. Sorry - that's a flaw in Azure / Ubuntu's cloud-init software.
4. In a terminal prompt, create a skeleton folder structure: `mkdir -p ~/Documents/health-and-care-developer-network/release/packages`.
5. In a terminal prompt, type `sudo ln -s ~/Documents/health-and-care-developer-network/release/packages/hdn.sources.list /etc/apt/sources.list.d/00hdn.sources.list`
6. Check the hostname matches that externally. On Azure, in a terminal, run `sudo hostname SERVER_NAME` to set the hostname.
7. On Azure, check that the `/etc/hosts` file contains entries for the `SERVER_NAME` and the IPv6 localhosts.

_Note_: Step 4 is not quite perfect. It is possible for a build server to have a different set of referenced packages to the deployment server. This is a weakness in Ubuntu / Debian's deployment system. There are solutions to this, but this is out-of-scope.

## Installing the Latest Build Repository
1. `ssh` on to the build server, or any other server acting as a build archive.
2. `rsync` the repository to the server to be deployed onto: `rsync -a -v ~/Documents/health-and-care-developer-network/release/packages/ USER@SERVER:Documents/health-and-care-developer-network/release/packages/ where `USER` is the remote user and `SERVER` is the server to be deployed onto. Note that this command will _not_ delete any existing packages, although they won't be listed as installable packages.
3. `sudo apt-get update`

## Installing a package
1. Follow the steps for Installing the Latest Build Repository
2. `sudo apt-get --yes --purge --auto-remove --no-install-recommends apt-get dist-upgrade`
3. `sudo apt-get install PACKAGE_NAME` where `PACKAGE_NAME` is the appropriate package.

## Upgrading a package
1. Follow the steps for Installing the Latest Build Repository
2. `sudo apt-get --yes --purge --auto-remove --no-install-recommends apt-get dist-upgrade`
