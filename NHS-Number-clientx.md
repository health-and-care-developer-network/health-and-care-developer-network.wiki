# NHS Numbers
NHS Numbers are used to uniquely identify patients in the NHS. There have been several formats used since the NHS was established. For at least the last decade, all NHS Numbers have been 10 digits long.

To make it possible for both people and computers to use NHS numbers in both written and electronic records, they are internally self-consistent: they have a check digit at the end. HDN has developed a client and java code library to make it easier to model them in software.

To understand the sorts of domain rules to apply, have a look at the pop-out section to the LEFT|RIGHT.

## Overview of the format of a NHS Number
* NHS Numbers are 10 digits long.
* They consist solely of the numerals 0 through 9.
* The digits are numbered from left to right.
* The first digit is number 1, not 0, as most Java, C or .NET programmers might expect
* The final digit, 10, is the check digit.
* Some combinations of the first 9 digits are impermissible.

For convenience, we've written an open source java client that implements some of these rules. The client is such that it can be used either as a standalone program (in which case, it produces results in TSV format for ease of use with standard POSIX tools) or as a java library (jar). To make things as easy as possible, we've also written some wrappers for POSIX and Debian/Ubuntu. Your choices, in order of decreasing convenience, are:-

* Debian/Ubuntu `deb` packages, hosted in our `apt` repository at `http://services.developer.nhs.uk/repositories/apt/hdn/`
* A tar ball, which contains a complete file system to untar over your root `/`. These should work on any POSIX system, including Mac OS X and Cygwin.
* A standalone java jar, with all dependencies included, suitable for execution or as a library
* A set of java code libraries with source
* Forking from github

See below for instructions on how to install one of these.


# Making Requests
The best way to get going is to use the command line. We'll look later on how to create requests programmatically using the java library.

## Using the command line client to make requests
The way you do this varies depending on what you used above:-

* If you've installed the `deb` package or the tar ball, you'll have the program `hdn-number-client` on your `PATH`. To use it, open a terminal console and type `hdn-number-client`. It takes standard POSIX options.
* If you've installed the standalone jar file, you'll need to run commands from the from the folder you downloaded the file to. Open a terminal console and change folder to the folder it is in. Type `java -jar hdn-number-client.jar`. It takes the same standard POSIX options as the program above. For the rest of this document, wherever you see `hdn-number-client ...` you can substitute `java -jar hdn-number-client.jar ...`
* If you've downloaded or forked source from github, you can use IntelliJ to run the main class. Open `source\subprojects.ipr` and run the main class `uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint`. There are already some sample configurations set up for you to debug in IntelliJ. If you don't have or use IntelliJ (and really should) then you can open in Eclipse or NetBeans. You'll need to add the libraries 'annotations' (`library/annotations/VERSION/annotations.jar`) and 'jopt-simple' (`library/jopt-simple/VERSION/jopt-simple-VERSION.jar`) to the class path.

### Checking everything's OK
Before we get going, let's check that everything works as expected. Run the command `hdn-number-client --help` (remember to substitute `java -jar hdn-number-client.jar` if you need to). You should see a list of supported options. At the time of writing, it looks like this:-
    
    Option                              Description              
    ------                              -----------              
    --create-check-digit <9 digits to   Ronseal option 2         
      generate check digit for>                                  
    --help                              Displays help for options
    --validate <10 digit NHS number to  Ronseal option 1         
      validate>                                                  
    --version                           Displays version         

If the output seems a bit compressed, it's because we're formatting for a 40 character wide screen - useful if you're running this over ssh on Android. Whilst you can't see it above, help output always produces an exit code of `1`.

Since the options are regular POSIX long options (and are named similarly to those in the GNU coding standards), we can abbreviate them. Hence `hdn-number-client -h` and `hdn-number-client --he` will produce the same output. The only time you can't do this is if the abbreviation would be ambiguous.

Let's try out one of those options: `--version`.

### Checking the version installed
Let's run `hdn-number-client --version`:-

    hdn-number-client 2013.03.05.1047-development
    © Crown Copyright 2013
    
    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at
    
        http://www.apache.org/licenses/LICENSE-2.0
    
    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
    
    Written by Raphael Cohn (raphael.cohn@stormmq.com)

Standard GNU-like stuff. It's worth understanding the version number, in this case, `2013.03.01.1537-development`. The part before the hyphen is the timestamp of the last git check in used to build the binary - you should be able to find it using `git log`. Additionally, this should match the version of the `deb` package. The part after is the git branch the code was built from. Usually this will be either `development` or `master`.

If instead it says `unknown version` then it means you're using code you've compiled yourself or wasn't released 'officially'.

### Calculating a Check Digit
If you've got 9 digits, then you have a nearly valid NHS number. To use it in other systems, you'll need all 10 digits - you need to calculate the check digit.

We can do that. Let's say your number is hdn-number-client --create-check-digit 123456788, then we could run:-

    hdn-number-client --create-check-digit 123456788

Which produces a single line, LF-terminated to standard out (`stdout`) which contains the full 10 digit number:-

    1234567881

In this case, the check digit is 1. The exit code in this case is `0`. If you just want the check digit, then you could use `cut` on POSIX systems to get it:-

    hdn-number-client --create-check-digit 123456788 | cut -b10

Which gives you just

    1

The output is also friendly to using with bash and environment variables. For instance, you might have a snippet in a script like this:-

    NHS_NUMBER="$(hdn-number-client --create-check-digit 123456788)"
    echo "$NHS_NUMBER"

As mentioned earlier, not all potential NHS numbers are valid. For instance, what happens if the 9 digits are not a valid sequence?

Let's see what happens with a slightly different 9 digits, 123456789:-

    hdn-number-client --create-check-digit 123456789

We get an exit code of `1` and a stack trace explanation on standard error (`stderr`, also known as `2`):-

    java.lang.IllegalStateException: NHS Number 123456789 (supposedly without check digit) was invalid because 'Incorrect number 123456789, could not calculate check digit'
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.generateNhsNumberWithCheckDigit(HdnNumberClientConsoleEntryPoint.java:90)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.execute(HdnNumberClientConsoleEntryPoint.java:57)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:340)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:67)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:61)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.main(HdnNumberClientConsoleEntryPoint.java:25)
    Caused by: uk.nhs.hdn.common.digits.IncorrectNumberCouldNotCalculateCheckDigitIllegalStateException: Incorrect number 123456789, could not calculate check digit
    	at uk.nhs.hdn.number.NhsNumberExtractingCheckDigitCalculator.validateDigit(NhsNumberExtractingCheckDigitCalculator.java:66)
    	at uk.nhs.hdn.number.NhsNumberExtractingCheckDigitCalculator.calculateCheckDigit(NhsNumberExtractingCheckDigitCalculator.java:45)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.generateNhsNumberWithCheckDigit(HdnNumberClientConsoleEntryPoint.java:86)
    	... 5 more

The stack trace gives a hint at how the java library might work - we can look at that latter.

It's worth pointing out that separators and anything not a digit is not allowed. For instance,

    hdn-number-client --create-check-digit 123-456-788

Produces a different error message to that above:-

    java.lang.IllegalStateException: NHS Number 123-456-788 (supposedly without check digit) was invalid because 'digit must be between 0 and 9'
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.generateNhsNumberWithCheckDigit(HdnNumberClientConsoleEntryPoint.java:90)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.execute(HdnNumberClientConsoleEntryPoint.java:57)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:340)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:67)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:61)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.main(HdnNumberClientConsoleEntryPoint.java:25)
    Caused by: java.lang.IllegalArgumentException: digit must be between 0 and 9
    	at uk.nhs.hdn.common.digits.Digit.digit(Digit.java:125)
    	at uk.nhs.hdn.common.digits.Digit.digitFromUtf16Code(Digit.java:141)
    	at uk.nhs.hdn.common.digits.Digits.<init>(Digits.java:70)
    	at uk.nhs.hdn.common.digits.Digits.digits(Digits.java:52)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.generateNhsNumberWithCheckDigit(HdnNumberClientConsoleEntryPoint.java:84)
    	... 5 more

### Verifying a Check Digit
Let's say we want to validate the number `1234567881`. We might run:-

    hdn-number-client --validate 1234567881

This seems to very little, just returning the number as a LF-terminated line on standard out:-

    1234567881

Indeed the format is deliberately identical to that for generating check digits, giving a degree of substitutability.

So what's the point? Well the exit code is set to `0`, which is what bash, test _et al_ interpret as 'true' or 'success':-

    hdn-number-client --validate 1234567881
    echo $?

Gives

    1234567881
    0

This makes sense if we return an exit code of `1` for an incorrect number. Let's try validating `1234567890`:-

    hdn-number-client --validate 1234567890

Which gives a stack trace on standard error of:-

    java.lang.IllegalStateException: NHS Number 1234567890 (supposedly with check digit) was invalid because 'Incorrect number 1234567890, could not calculate check digit'
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.validateNhsNumber(HdnNumberClientConsoleEntryPoint.java:73)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.execute(HdnNumberClientConsoleEntryPoint.java:50)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:340)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:67)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:61)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.main(HdnNumberClientConsoleEntryPoint.java:25)
    Caused by: uk.nhs.hdn.common.digits.IncorrectNumberCouldNotCalculateCheckDigitIllegalStateException: Incorrect number 1234567890, could not calculate check digit
    	at uk.nhs.hdn.number.NhsNumberExtractingCheckDigitCalculator.validateDigit(NhsNumberExtractingCheckDigitCalculator.java:66)
    	at uk.nhs.hdn.number.NhsNumberExtractingCheckDigitCalculator.calculateCheckDigit(NhsNumberExtractingCheckDigitCalculator.java:45)
    	at uk.nhs.hdn.common.digits.AbstractExtractingCheckDigitCalculator.guardCheckDigitCorrect(AbstractExtractingCheckDigitCalculator.java:67)
    	at uk.nhs.hdn.common.digits.AbstractCheckDigitNumber.<init>(AbstractCheckDigitNumber.java:38)
    	at uk.nhs.hdn.number.NhsNumber.<init>(NhsNumber.java:45)
    	at uk.nhs.hdn.number.NhsNumber.valueOf(NhsNumber.java:40)
    	at uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint.validateNhsNumber(HdnNumberClientConsoleEntryPoint.java:69)
    ... 5 more

And sets the exit code to `1`:-

    hdn-number-client --validate 1234567890 2>/dev/null
    echo $?

Gives

    1


## Using the java library to make requests programmatically

The way you do this varies depending on what you used above:-

* If you've downloaded or forked source from github, you can use IntelliJ. Open `source/subprojects.ipr` and start hacking.
* If you've downloaded the jars (and source zips), create a project or add them to an existing project in your favourite IDE (if it isn't IntelliJ, then switch now).

You can either add the `hdn-number-client.jar` as is (simple option), or, for more refinement and better integration with other HDN tools, its dependent jar files:-

* number
* common-digits
* and the third-party library `annotations.jar`. This is a compile-time only dependency.

This list may change. To find the most up-to-date list, either extract META-INF/MANIFEST.MF from `hdn-number-client.jar` and read the `Class-Path` entry, or open the IntelliJ project (`source/subprojects.ipr`) and look at the dependencies of the module `dbs-request-client` (sensibly, module names match jar names and source zip names). Note that you'll not need the `common-commandLine` module (jar) or `jopt-simple` library.

### Modelling NHS Numbers

The 'guts' of the java library's API is the class `NhsNumber`. It's in the package `uk.nhs.hdn.number`.

The simplest way to create NhsNumber is to use the static `valueOf` method:-

    ...
    
    final NhsNumber nhsNumber = NhsNumber.valueOf("1234567881");
    
    ....

Sometimes NHS Numbers are used with separators such as space or hyphen. `valueOf` supports these too, provided they delineate the standard 3-3-4 pattern of digits:-

    ...
    
    final NhsNumber nhsNumberWithSpaceSeparators = NhsNumber.valueOf("123 456 7881");
    final NhsNumber nhsNumberWithHyphenSeparators = NhsNumber.valueOf("123-456-7881");
    
    ...

You'll get an `IllegalArgumentException` if the number's format is not understood.

In addition, the number's check digit is also computed and compared with the tenth digit parsed. If they don't match, an `IllegalArgumentException` is thrown.

It's possible to format a NHS number for display purposes. To get it with spaces, use the `formattedForDisplay` method:-

    ...
    
    final String fomattedWithSpaceSeparatorsForHumanDisplay = nhsNumber.formattedForDisplay();
    
    ...

Any other separator, such as a hyphen, can be specified:-

    ...
    
    final String fomattedWithHyphenSeparatorsForHumanDisplay = nhsNumber.formattedForDisplay('-');
    
    ...


### Calculating check digits

This uses the class `NhsNumberExtractingCheckDigitCalculator`. It's in the package `uk.nhs.hdn.number`.

The normal way to use it is to do as follows:-

    ...
    
    final Digits nineDigits = Digits.digits("123456788");
    final Digit digit = NhsNumberExtractingCheckDigitCalculator.NhsNumberExtractingCheckDigitCalculatorInstance.calculateCheckDigit(nineDigits);
    
    ...

Digit is a class that models, as an enum, the digits 0 to 9. Digits is a class that models a sequence of Digit.

If it is impossible to calculate a check digit (as some sequences are unpermitted), an `IncorrectNumberCouldNotCalculateCheckDigitIllegalStateException` will be thrown.


# Installing the tools

## Using the `apt` repository
This is the preferred way, as it minimises the effort to use any of the other HDN provided code libraries. There are two steps:-

* Configure your system to use the `apt` repository
* Make sure your system is up-to-date _(Optional)_
* Install the packages

### Configuring your system to use our `apt` repository
_If you've configured your system to use the `apt` repository before you can skip this step_

1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
2. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/hdn.sh | bash` and press enter.
3. Follow the prompts; where a password is requested, it is for the current user (you).
4. Type `apt-get update` and press enter to update the system's list of available packages.

_Note:_ The repository is currently served over HTTP. It could be served over HTTPS, but there is not currently a certificate available for the server.

If you want to, you can as an alternative to the steps above you can download the entire repository using `wget`, and then set up it up locally by running `hdn.sh file`. Be aware that this will mean that you will not receive updates.

### Make sure your system is up-to-date _(Optional)_
You can skip this if your system is up-to-date or you're familiar with using `apt` and its finer points.

1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type apt-get update and press enter to update the system's list of available packages. _(You can skip this step if you're installing the `apt` repository for the first time using the instructions above)._
1. Make sure your distribution is current. Type `apt-get --auto-remove --no-install-recommends --purge --yes dist-upgrade` and press enter. You may receive prompts if your system is in an unstable state.

### Installing the `deb` packages

1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Install the client. Type `apt-get --auto-remove --no-install-recommends --purge --yes install hdn-number-client` and press enter.

These steps will install the latest versions of these packages. If you need to install an older version, browse to [http://services.developer.nhs.uk/repositories/hdn/precise/main/](http://services.developer.nhs.uk/repositories/hdn/precise/main/), find the version you want and then use `apt-get` pinning features to constrain the version. (For details, see the `apt-get` man pages).

## Using the tar balls
This way is most suitable if you're using a non Debian/Ubuntu based Linux (or one which is older than Ubuntu 12.04 LTS), a POSIX based system (eg Mac OS X) or cygwin. There are two steps:-

* Installing any necessary prerequisites
* Downloading, decompressing and installing the tar ball

### Installing Necessary Prerequisites
To use the tar balls, you'll need to make sure the following are installed on your system and are available on the `PATH` of any terminal console you'll be using:-

* bash (at least version 3.2)
* tar (ideally the GNU variant; the BSD one has been known to cause trouble)
* cURL (usually present as the curl binary; not present by default in cygwin)
* Preferably one of gzip, bzip2 or XZ Utils (usually present as the xz binary), but these are not essential

### Downloading, decompressing and installing the tar ball
Which tar ball you download and decompress depends on whether you have XZ Utils, bzip2 or gzip (or nothing at all). They all produce the same installation, but can reduce the size of the download substantially. The tar balls include a version number. You'll need to know the version number of the tar ball you wish to download. The tar balls are named `hdn-number-client_VERSION_all.tarEXT`, where `EXT` is either `xz`, `bz2`, `gz` or `` (blank). `EXT` identifiers the way the tar ball has been compressed. In the instructions below, `VERSION` refers to the version of the tar ball you are downloading. Versions are based on time stamps. If you're not sure which one you want, the latest one is always stable. Browse to [http://services.developer.nhs.uk/repositories/hdn/tarballs/](http://services.developer.nhs.uk/repositories/hdn/tarballs/) to see the possibilities.

#### If you have XZ Utils installed (it is present on all newer Linux distros)
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-number-client_VERSION_all.tar.xz >hdn-number-client_VERSION_all.tar.xz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --xz --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-number-client_VERSION_all.tar.xz --directory /`.
1. Type `rm hdn-number-client_VERSION_all.tar.xz`.

#### If you have bzip2 installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-number-client_VERSION_all.tar.bz2 >hdn-number-client_VERSION_all.tar.bz2` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --bzip2 --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-number-client_VERSION_all.tar.bz2 --directory /`.
1. Type `rm hdn-number-client_VERSION_all.tar.bz2`.

#### If you have gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-number-client_VERSION_all.tar.gz >hdn-number-client_VERSION_all.tar.gz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --gzip --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-number-client_VERSION_all.tar.gz --directory /`.
1. Type `rm hdn-number-client_VERSION_all.tar.gz`.

#### If you don't have XZ Utils, Bzip2 or Gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl --compressed -fsSkL http://services.developer.nhs.uk/repositories/hdn/precise/main/hdn-number-client_VERSION_all.tar >hdn-number-client_VERSION_all.tar` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-number-client_VERSION_all.tar --directory /`.
1. Type `rm hdn-number-client_VERSION_all.tar`.

## Using the standalone jars
The jars are listed under a version number (`VERSION` below). You'll need to know the version number of the jar you wish to download. Browse to [http://services.developer.nhs.uk/repositories/hdn/jars/](http://services.developer.nhs.uk/repositories/hdn/jars/) to see the possibilities. The jar you'll need is called `hdn-number-client.jar`.

This jar is _standalone_. This means that it:-

* has a manifest so you can run as just `java -jar FILE_NAME.jar`
* includes all dependent jars, including third party dependencies.

Once you have downloaded the _standalone_ jar file you want, you can run it:-

    java -jar hdn-number-client.jar

If for some reason, you don't want the embedded dependencies, you can download them without as `hdn-number-client-without-third-party-dependencies.jar`.

This is not to be recommended. If you don't want the dependencies because you want to use the underlying libraries or source (or both), jump to the next section.

## Using the Java libraries with source
The jars are listed under a version number (`VERSION` below). The sources are named the same as the jar, but with a `.zip` extension. You'll need to know the version number of the jar and zip you wish to download. Browse to [http://services.developer.nhs.uk/repositories/hdn/jars/](http://services.developer.nhs.uk/repositories/hdn/jars/) to see the possibilities.

These jar files are _not standalone_, but they do have a `Class-Path` annotation in their manifest which resolves to the other jar files they depend on. This includes a modicum of third-party dependencies (which, for the libraries, are a compile time dependency on annotations.jar, and for the executable clients, jopt-simple at runtime as well). The 'Class-Path' is set so that the dependencies are in the same folder.

The easiest thing to do is probably to `wget` all the jar files and sources for a particular version:-

    wget --no-parent --recursive 1 --no-directories --no-host-directories http://services.developer.nhs.uk/repositories/hdn/jars/VERSION/ FOLDER_TO_SAVE_IN/ && rm -r FOLDER_TO_SAVE_IN/index.html

Where `VERSION` is the version (above) and `FOLDER_TO_SAVE_IN` is a local path. You may want to make sure there's nothing in `FOLDER_TO_SAVE_IN` before downloading. We recommend naming it after the `VERSION`.

_*Note:* The source is designed to be compiled using Java 7, in particular `javac`, and has only been tested using OpenJDK 7. There shouldn't be issues with other JDKs, but your mileage may vary. In particular, the Eclipse compiler has been known in the past to differ in its compilation of annotations._

##Forking and Hacking on GitHub
It's very hard to write superb libraries for others to use 'in a vacuum'. The very best libraries are always extracted from real, working systems. (To some extent, this explains the exceedingly poor design of many java-supplied packages, such as collections, and the excellent third-party replacements (eg from Google)). A good counter to this is to see code as suitable to be forked, changed and shared for your projects. This is what we want with the HDN code. Without your efforts, and changes for your environments, we can't improve things. 

One can see the impact of the vacuum in this code. In many places, the Java code exposes fields as public final values. There are types which do no more than wrap strings. For those brought up used to 'bean-style' java programming, this might seem odd. However, it makes it far easier for you to find the place for your functionality, and add it. We can't encapsulate properties and provide behaviours as methods as we don't know your use cases - but we don't want to commit to an anaemic domain full of getters and setters that do nothing but add noise. Indeed, we don't want setters - we want you to use immutability, and constructor injection. Treat the arrays as immutable, and the collections, and it becomes simple to work with.

We'd encourage you to fork from github. The repository is at `https://github.com/health-and-care-developer-network/health-and-care-developer-network`. Take a look at [[Building]] to see how to get using it.
