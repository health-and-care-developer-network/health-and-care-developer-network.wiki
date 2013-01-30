# Technology
The build uses orogeny, a self-parallelising build tool for java. It assumes JDK 7. It uses as its input the IntelliJ project file, `source/subprojects.ipr`, and the java build definition, `source\build\build\BuildScript.java` (sic).

# One-Off Preparation
The build is supported currently on Mac OS X and Debian/Ubuntu. The preparation ensures build dependencies are present and then clones the git repository to a standard location.

## Mac OS X
Open a terminal and paste at the prompt:-

    curl -fsSkL https://raw.github.com/health-and-care-developer-network/health-and-care-developer-network/master/source/build/prepare-to-build/prepare-mac-os-x | bash

## Linux Debian or Ubuntu
_The build assumes Ubuntu 12.04 LTS_
At a shell login or terminal prompt, paste:-

    curl -fsSkL https://raw.github.com/health-and-care-developer-network/health-and-care-developer-network/master/source/build/prepare-to-build/prepare-linux-debian-or-ubuntu | bash

# Building
To build, make sure you have no outstanding git changes. At a terminal prompt, make sure you are in the root of the repository, and paste

    ./build 'TASK_NAME'

Where TASK_NAME is the name of a build task. Note the use of single quotes - this allows the use of build tasks with spaces in them.

## Common build tasks

* `executables` - this will build all modules, jar them and their sources, and then create a special folder of standalone executable jars with dependencies embedded. These jars are designed to run with java as simply as possible:-

    java -jar XXXX.jar

Where XXXX is the name of the jar file.

# Building on a Server

curl -fsSkL https://raw.github.com/health-and-care-developer-network/health-and-care-developer-network/master/source/build/prepare-to-build/prepare-linux-debian-or-ubuntu | bash