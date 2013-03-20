# Technology
The build uses [orogeny](http://code.google.com/p/orogeny/), a self-parallelising build tool for java. It assumes JDK 7. It uses as its input the IntelliJ project file, `source/subprojects.ipr`, and the java build definition, `source\build\build\BuildScript.java` (sic) (Please note this file can actually be run in Debug by IntelliJ to produce the build). Building can also be done by IntelliJ.

The build's ultimate output is a secure apt repository. This can be referenced locally or remotely.

# One-Off Preparation
The build is supported currently on Mac OS X and Debian/Ubuntu. The preparation ensures build dependencies are present and then clones the git repository to a standard location.

For git, make sure the following is set on all machines:-

    git config --global core.autocrlf false

## OS Specific
### Mac OS X
Open a terminal and paste at the prompt:-

    curl -fsSkL https://raw.github.com/health-and-care-developer-network/health-and-care-developer-network/master/source/build/prepare-to-build/prepare-mac-os-x | bash

### Linux Debian or Ubuntu
_The build assumes Ubuntu 12.04 LTS_
At a shell login or terminal prompt, paste:-

    curl -fsSkL https://raw.github.com/health-and-care-developer-network/health-and-care-developer-network/master/source/build/prepare-to-build/prepare-linux-debian-or-ubuntu | bash

## Setting up package keys

At a shell login or terminal prompt, paste:-

    source/build/prepare-to-build/create-keyring-with-key hdn USER EMAIL

where `USER` is a user name that makes that in package files and EMAIL is your email. If you already have keys on another machine, you should rsync its `source/build/package-templates/hdn-keyring-private/hdn-keyring-private/etc/hdn-keyring-private`.

### _Warning 1_
On some virtual servers, particularly those running on Azure, there may not be enough entropy to generate keys. This is particularly acute with `gnupg`, because it uses `/dev/random`, rather than `/dev/urandom`.

If you have a locally created key using `create-keyring-with-key`, you can rsync it on to the box:-

    rsync --exclude=.hg.emptyfolder -a -v health-and-care-developer-network/source/build/package-templates/hdn-keyring-private/hdn-keyring-private/etc/hdn-keyring-private/hdn/ USER@SERVER:Documents/health-and-care-developer-network/source/build/package-templates/hdn-keyring-private/hdn-keyring-private/etc/hdn-keyring-private/hdn/

Where `USER` is the user on the server, and `SERVER` is the Azure server, eg

    rsync --exclude=.hg.emptyfolder -a -v health-and-care-developer-network/source/build/package-templates/hdn-keyring-private/hdn-keyring-private/etc/hdn-keyring-private/hdn/ HCDNAdmin@hcdn-services-dev.cloudapp.net:Documents/health-and-care-developer-network/source/build/package-templates/hdn-keyring-private/hdn-keyring-private/etc/hdn-keyring-private/hdn/

### _Warning 2_
The build uses debian package maintenance tools (unsurprisingly, as we deploy onto Ubuntu). These need to be signed. By default, packages are signed using a key in the keyring (above) with the same name as the last user to commit to git on the branch being built. If you get a build error like 'secret key not available' (see below), this is because `gpg` can't find this user in the private keyring. To fix this, either (a) add a key with the same name and email (using `create-keyring-with-key` - this can be run against an existing keyring) and re-build, or (b) ...

A typical build output fail might contain lines like:-

	stdout:Now signing changes and any dsc files...
	stdout: signfile hdn-template_2013.01.31.1057_amd64.changes Health and Care Developer Network (Raphael Cohn) <health-and-care-developer-network@stormmq.com>
	stdout:gpg: skipped "Health and Care Developer Network (Raphael Cohn) <health-and-care-developer-network@stormmq.com>": secret key not available
	stdout:gpg: /tmp/debsign.ruVPQWun/hdn-template_2013.01.31.1057_amd64.changes: clearsign failed: secret key not available
	stdout:debsign: gpg error occurred!  Aborting....
	stderr:debuild: fatal error at line 1271:
	stderr:running debsign failed

In this case, one could run `create-keyring-with-key hdn "Health and Care Developer Network (Raphael Cohn)" "health-and-care-developer-network@stormmq.com"` and rebuild.

## ITK
### _Static Content_
Currently, the ITK team do not want their outputs in source control. This means one needs to rsync a local copy to the build server, so it can correctly deploy it. For instance, use this at a terminal prompt:-

    rsync --exclude=.hg.emptyfolder -a -v health-and-care-developer-network/source/build/package-templates/hdn-itk-documentation/hdn-itk-documentation/srv/hdn-itk-documentation/itk/ USER@SERVER:Documents/health-and-care-developer-network/source/build/package-templates/hdn-itk-documentation/hdn-itk-documentation/srv/hdn-itk-documentation/itk/

Where `USER` and `SERVER` are for the remote build server.

### _ITK Samples WAR Version_
The build needs to know the version of the itk-samples war to deploy. This is controlled by the configuration variable `ITK_SAMPLES_VERSION` in the header of the `hdn-itk-samples` package's `rules` file (at `health-and-care-developer-network/source/build/package-templates/hdn-itk-samples/rules`).

# Building
To build, make sure you have no outstanding git changes. At a terminal prompt, make sure you are in the root of the repository, and paste

    ./build 'TASK_NAME'

Where `TASK_NAME` is the name of a build task. Note the use of single quotes - this allows the use of build tasks with spaces in them.

If `TASK_NAME` is omitted, the build will build the task `packages`.

## Common build tasks

* `compile MODULE` where `MODULE` is then name of a module. This compiles a module as a jar, and all its dependencies, zips up its source and then makes sure its manifest has a class path incorporating its dependencies.
* `compile` - this will compile all modules.
* `executables` - this will build all modules and their dependencies that give rise to an executable, jar them and their sources, and then create a special folder of standalone executable jars with dependencies embedded.
* `package PACKAGE_NAME` - build an individual package, where `PACKAGE_NAME` is a package template in `source/build/package-templates/PACKAGE_NAME`. Unfortunately, since it uses the debian packaging tools, it will only run successfully on Debian/Ubuntu.
* `packages` - this is the 'ultimate' build task that builds all other dependencies. Also only runs on Debian/Ubuntu. Produces an insecure and a secure apt repository.

## Building on a Server

1. ssh onto the server, eg `ssh HCDNAdmin@hcdn-services-dev.cloudapp.net`
2. `cd ~/Documents/health-and-care-developer-network`
3. `git pull`
4. `./build`

## After Building for the First Time
You may want to add the secure apt repository to the local apt sources list so you can install build outputs locally. To do this, run the generated script in `release/secure-apt-repositories/REPOSITORY_NAME/archive/REPOSITORY_NAME.sh`.

## After Building for a Subsequent Time
If you are planning to try to install a built package, make sure you at first *purge* all installed hdn packages:-

    sudo apt-get --auto-remove --yes purge hdn-*

Then make sure you update the known packages:-

    sudo apt-get --yes install PACKAGE_NAME

These steps are very important. If you built broken packages, you may find you end up in an impossible situation. Ideally, packages should be tested in a chroot.

# Build Outputs

## Structure
The structure of the build outputs is as follows:-

    <root>/
          intellij/ - 1
                    out/
                                 production/
                                             MODULE_NAME/ - 2
                                 test/
                                             MODULE_NAME/
          release/ - 3
                    MODULE_NAME/
                                 generatedSource/ - 4
                                 MODULE_NAME.source.zip - 5
                                 classes/ - 6
                                 distribution/ - 7
                                                        MODULE_NAME.jar - 8
                                                        EXTERNAL_DEPENDENCY.jar [0 .. n] - 9
                                                        MODULE_DEPENDENCY.jar [0 .. n] - 10
                    EXECUTABLE/ - 11
                                 EXECUTABLE.jar - 12
                                 EXECUTABLE-without-third-party-dependencies.jar - 13
                                 EXECUTABLE.source.jar - 14
                                 EXTERNAL_DEPENDENCY.jar [0 .. n] - 15
                    changelog-templates/ - 16
                                 changelog.template - 17
                                 NEWS.template - 18
                    packages/ - 19
                                 PACKAGE_ARCH.deb - 20
                                 PACKAGE_ARCH.changes - 21
                                 Packages - 22
                                 Packages.gz - 22
                                 Packages.bz2 - 22
                                 hdn.sources.list - 23
                    secure-apt-repositories/ - 24
                                 REPOSITORY_NAME/ - 25
                                        apt-ftparchive.config - 26
                                        cache/ - 27
                                        archive/ - 28
                                           REPOSITORY_NAME.key - 29
                                           REPOSITORY_NAME.secure.file.sources.list - 30
                                           REPOSITORY_NAME.secure.http.sources.list - 31
                                           REPOSITORY_NAME.secure.https.sources.list - 32
                                           REPOSITORY_NAME.sh - 33

1. This is not produced by the build, but is the structure used by IntelliJ when compiling code. This folder is set to be ignored by `.gitignore`.
2. IntelliJ places compiled java classes under this path, with the hierarchy reflecting java package names.
3. This is produced by the build, and is set to be ignored by `.gitignore`.
4. Currently empty - a place to put any generated source.
5. Contains a zip of all the source for this module only, including any generated source.
6. Contains compiled java classes for this module only, with a folder hierarchy reflecting java package names.
7. Contains the 'distribution' - compiled java jars suitable for use by third parties.
8. Contains a jar, with a class path embedded, of this modules class files only.
9. Third party libraries this module depends on that where originally in `library\`, eg `jopt-simple-4.4.jar`
10. Compiled modules this module depends on - and their dependencies. These will be the same as the those in their own `distribution` folders.
11. Executables, conventionally starting as `hdn-`, eg `hdn-client-rats`.
12. Despite a naming similarity, different to 8. Instead, this is a complete standalone jar, suitable for running with `java -jar`, eg `java -jar EXECUTABLE.jar`. Use the `--help` switch to see options.
13. Same as 8.
14. Different to 5. Contains the source of this module and all it module dependencies, including any generate source.
15. Same as 10.
16. Produces by the `generate changelog` task, this folder contains templated changelogs for packages contain a git revision history, truncated by the last-commit file (see later).
17. Changelog template for changelog in a debian package
18. Changelog tempalte for NEWS in a debian package
19. Created by the `packages` task, this folder contains compiled debian packages, 20 and signed changes files 21 (named similarly to those in package-templates, but with version stamps and architecture stamps; one source package-template may produce several binary packages here)
20. Binary debian packages
21. Signed changes files, suitable for upload to a Debian repository manager
22. This file, and the .gz and .bz2 variants, are a Packages file suitable for use by a local apt repository
23. An apt sources.list snippet, suitable for linking to `/etc/apt/sources.list.d` to create a local, insecure repository. It can be linked in by using `sudo ln -s /home/HCDNAdmin/Documents/health-and-care-developer-network/source/build/build/../../../release/packages/hdn.sources.list /etc/apt/sources.list.d/00hdn.sources.list` and then `sudo apt-get update`.
24. A location for secure apt repositories, which have been signed.
25. Each repository is under a different name. Currently, the only one is `hdn`.
26. The configuration file used by apt-ftparchive to create the repository.
27. A cache folder used by apt-ftparchive. No further use.
28. The 'root' of the repository if it is served over http(s) to clients.
29. A GPG public key that can be imported using `apt-key add` so that this repository is trusted. Exported from the hdn.gpg keyring.
30. An apt sources list for linking to `/etc/apt/sources.list.d` if using local `file` access to the repository.
31. As for 30, but for remote `http` access.
32. As for 31, but for remote `https` access.
33. A generate shell script that when run with an argument of `file`, `http` or `https`, installs the repository key and apt sources. It does not depend on its location or any of the other files listed above. Suitable for serving over http(s), so that clients can self-add the repository, eg:- `curl -fsSkL http://hcdn-services-dev/repositories/apt/REPOSITORY_NAME/REPOSITORY_NAME.sh | bash`

# Build Troubleshooting

## Slow Build
Usually due to the generate changelog task taking too long. See building for release below for ways to speed this up.

## 'clean' task fails with 'can not delete directory'
Usually due to the build having been done as root or another user to the one you're running as. Try `sudo rm -r ~/Documents/health-and-care-developer-network/release`.

## `cannot stat `/home/HCDNAdmin/Documents/health-and-care-developer-network/source/build/build/../../build/package-templates/hdn-keyring-private/hdn-keyring-private/etc/hdn-keyring-private/hdn/*.gpg': Permission denied`
Or similar. Similar reasons to the clean task failing. In this case, try `sudo chown -R USER:USER ~/Documents/health-and-care-developer-network/source/build/build/../../build/package-templates/hdn-keyring-private/hdn-keyring-private/etc/hdn-keyring-private/hdn` on the files `*.gpg` where `USER` is the build user.

# Build Maintenance

## Building for Release
Iterating a large number of git changelog events is very slow, so the build only iterates those from a known good last version. This uses a file, `source/build/package-templates/last-released-commit`. To update this file:-
* make sure you have nothing to commit or add.
* then run the file `source/build/prepare-to-build/change-last-released-commit.`
* check in

## Fixing a dirty build
Occasionally, build output 'dirties' the repository by mistake. To rectify this, paste at the root when the working directory is the repository's root:-

    git checkout -- .

*Be careful!* This will delete any outstanding changes.

# Understanding Packaging

## Package Templates
Packaging uses `package-templates` in `source/build/package-templates`:-

    /
     changelog.template - 1
     NEWS.template - 2
     last-released-commit - 3
     SOURCE_PACKAGE_NAME/ - 4
                         BINARY_PACKAGE_NAME/ [1..n] - 5
                                              <FHS template> - 6
                                                     .hg.emptyfolder - 7
                                                     /usr/share/BINARY_PACKAGE_NAME/diversions/ - 8
     compay, conffiles, control, copyright, lintian-overrides, postinst, prerm, preinst, postrm, rules, etc - 9

1. A template to provide the binary packages' changelog, built using git check in messages. If there is a file `changelog` in `SOURCE_PACKAGE_NAME`, it is not used.
2. A template to provide the binary packages' NEWS. If there is a file `NEWS` in `SOURCE_PACKAGE_NAME`, it is not used.
3. A file to truncate the git changelog (a large changelog slows the build to a crawl) to a known good point - typically the last major release made.
4. As named. If comparing to the debian package documentation, this is the 'DEBIAN' package root. The build transforms the file structure under here to one rooted `debian/`. This is done to avoid the fundamental flaw in debian's packaging, which defecates onto itself, making source control inordinately hard.
5. A source packages builds one or more binary packages. Typically there is only one, and it is named the same as the source package. 
6. A set of folders and files to overlay on to the server's file system. (Standard debian stuff). Permissions and owners are mostly managed via standard Debian 'rules' files.
7. Since git, mercurial _et al_ do not support empty folders (a silly design decision by Linus, but such is the C OS programming perspective), one can force the check in of an empty folder by putting a hidden file called `.hg.emptyfolder` inside it. The build system knows to ignore these.
8. Occasionally, one needs to divert files installed by other packages (eg Jetty's config). The file to replace the diverted file is placed under this root. So to divert `/etc/default/jetty`, place a file in `PACKAGE_NAME/usr/share/PACKAGE_NAME/diversions/etc/default/jetty`, and use `postinst` and `preinst` to manage it (see the `hdn-jetty` files for examples of how to do this).
9. Standard debian files for package management.

## Packages Designed
Packages are prefixed `hdn-` to avoid conflicts with those already in Debian / Ubuntu. If a package needs to be made to replace one in debian, this is also the preferred way to avoid future upgrade conflicts (eg for nginx). Binaries are typically prefixed `hdn-` for similar reasons.

### Utility Packages

* hdn-template - a small package that provides a binary, `hdn-template`, for simple replacement templating of text files.
* hdn-jstatd - a small package that provides a proper daemon wrapper and policy file for jstatd. This allows remote monitoring of any java process' heap, etc using visualvm.

### Baseline Packages

* hdn-sysctl - a package providing common sysctl settings suitable for Azure. It also installs dpkg triggers, so that files added to /etc/sysctl.d by dependant packages cause immediate reload of sysctl settings without reboot.
* hdn-smtp  - a package that installs a dummy MTA (mail transfer agent) so that other packages depending on a mail service do not accidentally install an insecure mail relay.
* hdn-apt - a package that provides useful wrappers to apt commands (`hdn-apt-` binaries) and also functions used by other package installers (postinst, prerm, etc) so that they can start and stop upstart and init daemons, divert files, etc.
* hdn-firewall - a comprehensive package wrapping iptables and ip6tables with a robust, locked down firewall profile that by default denies everything in apart from ssh, and everything out apart from DNS and HTTP 9to access Azure's insecure repositories). It also logs all suspicious activity. Provides dpkg triggers so dependant packages (eg hdn-nginx) can install additional rules and have the firewall change. Superior to ifw, etc.
* hdn-keyring-private - a non-deployed package containing the private keyring used to sign packages' changes files and repositories.

### Wrappers
Wrappers wrap standard ubuntu packages and modify config, ensure a suitable dependency graph or fix common problems with them.

* hdn-java-common - provides a common framework for java 7, including a runtime script to record JVM crashes. If needed, this is the place to install overrides of export policy for security.
* hdn-nginx - customised nginx compilation and configuration with proper upstart daemon.
* hdn-ssh-server - customisations and dependencies for ssh, including blacklists. If desired, additional ssh config and lockdowns can be deployed with this package (eg to prevent users installing their own trusted keys).
* hdn-jetty - customisation of jetty with suitable config to avoid port conflicts, etc.
* hdn-reverse-proxy - package that customises nginx and provides configuration file plugins in for upstreams (eg jetty) and locations (proxied components)

### Components
Components are intended to be deployed with each other and the reverse proxy.

* hdn-elda - installs ELDA along with a suitable web.xml configuration. Runs under jetty on port 8000.
* hdn-4store - wraps 4store, and provides suitable configuration and installation of default RDF data. Runs http (globally, unfortunately) on port 9000. RDF files are in /usr/share/4store/data
* hdn-gs1-server - runs the GS1 endpoint as a HTTP server using the Sun framework. Highly efficient single jar deployment.
* hdn-itk-samples - installs ITK's samples.war
* hdn-itk-documentation - installs ITK's documentation

### Tying it All together
* hdn-data - installs 4store, its RDFs, ELDA and the itk-documentation
* hdn-services - installs GS1 server endpoint and itk-samples war

### Clients
These provide debian packages of java jars along with simple wrapper scripts so that they can run as native linux commands. Also bundle the source code.
* hdn-gs1-client
* hdn-dts-out
* hdn-dts-read
* hdn-dts-rats
* hdn-number-client - client to validate NHS numbers and generate NHS numbers check digits
* hdn-dbs-request - client to create DBS requests
* hdn-dbs-response - client to create DBS responses

