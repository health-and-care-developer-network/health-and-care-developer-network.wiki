# Technology
The build uses orogeny, a self-parallelising build tool for java. It assumes JDK 7. It uses as its input the IntelliJ project file, `source/subprojects.ipr`, and the java build definition, `source\build\build\BuildScript.java` (sic) (Please note this file can actually be run in Debug by IntelliJ to produce the build). Building can also be done by IntelliJ.

The build's ultimate output is an insecure apt repository suitable for local use. Securing this is possible, eg using [apt-frparchive](http://cihar.com/publications/misc/debian-repository-howto/) or `reprepro`. These tools make managing staged deployments easier, but one still has to import and trust keys, so they add nothing much to local deployment.

# One-Off Preparation
The build is supported currently on Mac OS X and Debian/Ubuntu. The preparation ensures build dependencies are present and then clones the git repository to a standard location.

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

# Building
To build, make sure you have no outstanding git changes. At a terminal prompt, make sure you are in the root of the repository, and paste

    ./build 'TASK_NAME'

Where `TASK_NAME` is the name of a build task. Note the use of single quotes - this allows the use of build tasks with spaces in them.

# Building on a Server

1. ssh onto the server, eg `ssh HCDNAdmin@hcdn-services-dev.cloudapp.net`
2. `cd ~/Documents/health-and-care-developer-network`
3. `git pull`
4. `./build`

## Common build tasks

* `compile MODULE` where `MODULE` is then name of a module. This compiles a module as a jar, and all its dependencies, zips up its source and then makes sure its manifest has a class path incorporating its dependencies.
* `executables` - this will build all modules and their dependencies that give rise to an executable, jar them and their sources, and then create a special folder of standalone executable jars with dependencies embedded.
* `packages` - this is the 'ultimate' build task that builds all other dependencies. Unfortunately, since it uses the debian packaging tools, it will only run successfully on Debian/Linux.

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
                                 EXECUTABLE-without-dependencies.jar - 13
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
      