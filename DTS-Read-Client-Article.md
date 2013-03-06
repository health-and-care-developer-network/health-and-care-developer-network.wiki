# Data Transfer Service (DTS)
The Data Transfer Service (DTS) is used to send and receive files between NHS organisations and departments. It's widely used.

DTS itself uses polling clients with a control file format for both sending and receiving. This article addresses using the second of three open source clients we wrote. You can see how to use the first client HERE.

This second client is called 'hdn-dts-read'. It reads DTS control files (including these from DTS replies and status reports) and tries to extract useful information from them.

This client is such that it can be used either as a standalone program (in which case, it produces results in TSV format for ease of use with standard POSIX tools) or as a java library (jar). To make things as easy as possible, we've also written some wrappers for POSIX and Debian/Ubuntu. Your choices, in order of decreasing convenience, are:-

* Debian/Ubuntu `deb` packages, hosted in our `apt` repository at `http://services.developer.nhs.uk/repositories/apt/hdn/`
* A tar ball, which contains a complete file system to untar over your root `/`. These should work on any POSIX system, including Mac OS X and Cygwin.
* A standalone java jar, with all dependencies included, suitable for execution or as a library
* A set of java code libraries with source
* Forking from github

See below for instructions on how to install one of these.


# Reading Control Files
The best way to get going is to use the command line. We'll look later on how to create requests programmatically using the java library.

## Using the command line client to read control files
The way you do this varies depending on what you used above:-

* If you've installed the `deb` package or the tar ball, you'll have the program `hdn-dts-read` on your `PATH`. To use it, open a terminal console and type `hdn-dts-read`. It takes standard POSIX options.
* If you've installed the standalone jar file, you'll need to run commands from the from the folder you downloaded the file to. Open a terminal console and change folder to the folder it is in. Type `java -jar hdn-dts-read.jar`. It takes the same standard POSIX options as the program above. For the rest of this document, wherever you see `hdn-dts-read ...` you can substitute `java -jar hdn-dts-read.jar ...`
* If you've downloaded or forked source from github, you can use IntelliJ to run the main class. Open `source\subprojects.ipr` and run the main class `uk.nhs.hdn.dts.client.read.HdnDtsReadConsoleEntryPoint`. There are already some sample configurations set up for you to debug in IntelliJ. If you don't have or use IntelliJ (and really should) then you can open in Eclipse or NetBeans. You'll need to add the libraries 'annotations' (`library/annotations/VERSION/annotations.jar`) and 'jopt-simple' (`library/jopt-simple/VERSION/jopt-simple-VERSION.jar`) to the class path.

### Checking everything's OK
Before we get going, let's check that everything works as expected. Run the command `hdn-dts-read --help` (remember to substitute `java -jar hdn-dts-read.jar` if you need to). You should see a list of supported options. At the time of writing, it looks like this:-

    Option                              Description                   
    ------                              -----------                   
    --help                              Displays help for options     
    --in <File: path to a control file                                
      containing data>                                                
    --validate                          validate the control file name
    --version                           Displays version              

If the output seems a bit compressed, it's because we're formatting for a 40 character wide screen - useful if you're running this over ssh on Android. Whilst you can't see it above, help output always produces an exit code of `1`.

Since the options are regular POSIX long options (and are named similarly to those in the GNU coding standards), we can abbreviate them. Hence `hdn-dts-read -h` and `hdn-dts-read --he` will produce the same output. The only time you can't do this is if the abbreviation would be ambiguous.

Let's try out one of those options: `--version`.

### Checking the version installed
Let's run `hdn-dts-read --version`:-

    hdn-dts-read 2013.03.05.1047-development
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

### Reading a Simple Control File
This really couldn't be easier:-

    hdn-dts-read --in /PATH/TO/CONTROL/FILE

Produces tab separated value output (TSV) on standard out (`stdout`):-

    Version	AddressType	MessageType	WorkflowIdentifier	FromSmtpAddress	ToSmtpAddress	FromDtsName	ToDtsName	Subject	LocalIdentifier	DtsIdentifier	ProcessIdentifier	Compress	Encrypted	IsCompressed	DataChecksum	PartnerIdentifier	StatusRecordDateTime	StatusRecordEvent	StatusRecordStatus	StatusRecordStatusCode	StatusRecordDescription
    1.0	SMTP	Data	xxx	raphael.cohn@stormmq.com		adam.hatherly@nhs.net						Y	N				

It has a header row, and always exactly one body row. The exit code will be `0`. In this case, the file used was `APP_NAME00000001.ctl` created by `dts-client-out` in the previous article. Where an item of data isn't known, an empty column is produced.

If you don't want the header row, you can use `tail` to get rid of it on POSIX systems:-

    hdn-dts-read --in /PATH/TO/CONTROL/FILE | tail -n +2

Produces:-

    1.0	SMTP	Data	xxx	raphael.cohn@stormmq.com		adam.hatherly@nhs.net						Y	N				

The output is ideally suited to be used with `cut` and `awk`. For instance, to extract only the workflow identifier, you could do:-

    hdn-dts-read --in /PATH/TO/CONTROL/FILE | tail -n +2 | cut -f4

Which results in

    xxx

_Note_: Unlike a lot of other HDN tools, hdn-dts-read doesn't support data sent to standard in (`stdin`). This is because responses from DTS are always files - they don't occur any other way. Consequently, the `--in` option is mandatory.

### Validating a Control File's name
DTS uses a specific naming scheme for its control files. If you want to validate that you've been provided with a correct one, you can do so with the `--validate` option:-

    hdn-dts-read --in /PATH/TO/CONTROL/FILE --validate

Produces for a valid file name the same results as above:-

    Version	AddressType	MessageType	WorkflowIdentifier	FromSmtpAddress	ToSmtpAddress	FromDtsName	ToDtsName	Subject	LocalIdentifier	DtsIdentifier	ProcessIdentifier	Compress	Encrypted	IsCompressed	DataChecksum	PartnerIdentifier	StatusRecordDateTime	StatusRecordEvent	StatusRecordStatus	StatusRecordStatusCode	StatusRecordDescription
    1.0	SMTP	Data	xxx	raphael.cohn@stormmq.com		adam.hatherly@nhs.net						Y	N				

The exit code will be `0`. So what's the point? Well, if the file is not valid, this additional check will make the exit code `1`, even if the file contents are correct. For instance,

    hdn-dts-read --in /PATH/TO/CONTROL/FILE/WRONG/NAME --validate

Would produce a warning on standard error (`stderr`), as well as setting the exit code to `1`:-

    --in x.bad because the file name was not valid (Filename x.bad has an unrecognised file extension bad)

The best to use the command in this mode is with `stderr` redirected to `/dev/null`, eg

    hdn-dts-read --in /PATH/TO/CONTROL/FILE/WRONG/NAME --validate 2>/dev/null





## Using the java library to create files programmatically

The way you do this varies depending on what you used above:-

* If you've downloaded or forked source from github, you can use IntelliJ. Open `source/subprojects.ipr` and start hacking.
* If you've downloaded the jars (and source zips), create a project or add them to an existing project in your favourite IDE (if it isn't IntelliJ, then switch now).

You can either add the `hdn-dts-read.jar` as is (simple option), or, for more refinement and better integration with other HDN tools, its dependent jar files:-

* dts-domain
* dts-domain-schema
* common
* common-serialisers-separatedValues
* and the third-party library `annotations.jar`. This is a compile-time only dependency.

This list may change. To find the most up-to-date list, either extract META-INF/MANIFEST.MF from `hdn-dts-read.jar` and read the `Class-Path` entry, or open the IntelliJ project (`source/subprojects.ipr`) and look at the dependencies of the module `dbs-request-client` (sensibly, module names match jar names and source zip names). Note that you'll not need the `common-commandLine` module (jar) or `jopt-simple` library.

### Reading control files

The 'guts' of the java library's API is the class `ControlFileSchemaParser`. It's in the package `uk.nhs.hdn.dts.domain.schema`.

Using it is quite straightforward:-

    ...
    
    controlFile = ControlFileSchemaParserInstance.parse(inputStream);
    
    ...

If parsing fails, you'll have to handle exceptions `IOException` (because of I/O failure) and `SAXException` (control files are XML-based; this exception occurs if the control file is invalid). If it succeeds, it creates an instance of `ControlFile`. This is a highly anaemic domain object. You can access its properties as public final fields. You'll probably want to fork the code and encapsulate behaviours. For instance, one can easily get the WorkflowIdentifier off it:-

    ...
    
    final WorkflowIdentifier workflowIdentifier = controlFile.workflowIdentifier;
    
    ...

The input to parsing is an `InputStream` - normally a `FileInputStream`:-

   ...
   
   final String filePath = "/PATH/TO/CONTROL/FILE";
   final InputStream inputStream = new FileInputStream(filePath);
   
   ...

Since there's only one record in a control file, you should close the stream as soon as possible:-

    ...
    
    try
    {
    	controlFile = ControlFileSchemaParserInstance.parse(inputStream);
    }
    finally
    {
    	try
    	{
    		inputStream.close();
    	}
    	catch (IOException ignored)
    	{
    	}
    }
    
    ...

This code swallows the close failure. It really isn't useful in this situation, as we've read all the data we need to, and we're not going to access the file again. It also prevents any early exceptions thrown in parse to preserved on the stack - we don't want to mask failure.

Putting it altogether, a sample class might look like:-

    package uk.nhs.hdn.dts.client.read;
    
    import org.xml.sax.SAXException;
    import uk.nhs.hdn.dts.domain.ControlFile;
    import uk.nhs.hdn.dts.domain.identifiers.WorkflowIdentifier;
    
    import java.io.FileInputStream;
    import java.io.IOException;
    import java.io.InputStream;
    
    import static uk.nhs.hdn.dts.domain.schema.ControlFileSchemaParser.ControlFileSchemaParserInstance;
    
    public class Example1
    {
    	public void example() throws IOException, SAXException
    	{
    		final String filePath = "/PATH/TO/CONTROL/FILE";
    		final InputStream inputStream = new FileInputStream(filePath);
    		final ControlFile controlFile;
    		try
    		{
    			controlFile = ControlFileSchemaParserInstance.parse(inputStream);
    		}
    		finally
    		{
    			try
    			{
    				inputStream.close();
    			}
    			catch (IOException ignored)
    			{
    			}
    		}
    
    		final WorkflowIdentifier workflowIdentifier = controlFile.workflowIdentifier;
    	}
    }
    

This is available in the class `uk.nhs.hdn.dts.client.read.Example1`.

### Validating control file names

The file name for control files is formatted a specific way. Validating it is quite easy:-

    ...
    
    final FileName fileName = parseFileName(name);
    
    ...

If it fails to validate, an `IllegalArgumentException` will occur. In some rare instances, it might be something else, so it's wise to just catch `RuntimeException` if you really care - most of the time, this code should be seen more as an assert rather than as a test.

The name is easily obtained:-

    ...
    final String filePath = "/PATH/TO/CONTROL/FILE";
    final File controlFile = new File(filePath);
    final String name = controlFile.getName();
    
    ...

The parsing code for file names supports both control files and data files. To absolutely check this is a control file, one final extra piece of logic is needed:-

    ...
    
    if (!fileName.hasFileExtension(ctl))
    {
    	throw new IllegalArgumentException(format(ENGLISH, "Control file named %1$s (in file %2$s) does not have a .ctl extension", fileName, controlFile));
    }
    
    ...

Useful information about the application name (site identifier) and transaction sequence identifier is in the control file name, and is easily obtained:-

    ...
    
    final String siteIdentifierIncludingAppName = fileName.siteIdentifierIncludingApp();
    final TransactionSequenceIdentifier sequenceIdentifier = fileName.sequenceIdentifier();
    
    ...

Putting it altogether, a sample class might look like:-

    package uk.nhs.hdn.dts.client.read;
    
    import uk.nhs.hdn.dts.domain.TransactionSequenceIdentifier;
    import uk.nhs.hdn.dts.domain.fileNames.FileName;
    
    import java.io.File;
    
    import static java.lang.String.format;
    import static java.util.Locale.ENGLISH;
    import static uk.nhs.hdn.dts.domain.fileNames.FileExtension.ctl;
    import static uk.nhs.hdn.dts.domain.fileNames.FileName.parseFileName;
    
    public class Example2
    {
    	public void example()
    	{
    		final String filePath = "/PATH/TO/CONTROL/FILE";
    		final File controlFile = new File(filePath);
    		final String name = controlFile.getName();
    
    		final FileName fileName = parseFileName(name);
    		if (!fileName.hasFileExtension(ctl))
    		{
    			throw new IllegalArgumentException(format(ENGLISH, "Control file named %1$s (in file %2$s) does not have a .ctl extension", fileName, controlFile));
    		}
    
    		final String siteIdentifierIncludingAppName = fileName.siteIdentifierIncludingApp();
    		final TransactionSequenceIdentifier sequenceIdentifier = fileName.sequenceIdentifier();
    	}
    }

This is available in the class `uk.nhs.hdn.dts.client.read.Example2`.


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
1. Install the client. Type `apt-get --auto-remove --no-install-recommends --purge --yes install hdn-dts-read` and press enter.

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
Which tar ball you download and decompress depends on whether you have XZ Utils, bzip2 or gzip (or nothing at all). They all produce the same installation, but can reduce the size of the download substantially. The tar balls include a version number. You'll need to know the version number of the tar ball you wish to download. The tar balls are named `hdn-dts-read_VERSION_all.tarEXT`, where `EXT` is either `xz`, `bz2`, `gz` or `` (blank). `EXT` identifiers the way the tar ball has been compressed. In the instructions below, `VERSION` refers to the version of the tar ball you are downloading. Versions are based on time stamps. If you're not sure which one you want, the latest one is always stable. Browse to [http://services.developer.nhs.uk/repositories/hdn/tarballs/](http://services.developer.nhs.uk/repositories/hdn/tarballs/) to see the possibilities.

#### If you have XZ Utils installed (it is present on all newer Linux distros)
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-dts-read_VERSION_all.tar.xz >hdn-dts-read_VERSION_all.tar.xz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --xz --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-read_VERSION_all.tar.xz --directory /`.
1. Type `rm hdn-dts-read_VERSION_all.tar.xz`.

#### If you have bzip2 installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-dts-read_VERSION_all.tar.bz2 >hdn-dts-read_VERSION_all.tar.bz2` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --bzip2 --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-read_VERSION_all.tar.bz2 --directory /`.
1. Type `rm hdn-dts-read_VERSION_all.tar.bz2`.

#### If you have gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-dts-read_VERSION_all.tar.gz >hdn-dts-read_VERSION_all.tar.gz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --gzip --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-read_VERSION_all.tar.gz --directory /`.
1. Type `rm hdn-dts-read_VERSION_all.tar.gz`.

#### If you don't have XZ Utils, Bzip2 or Gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl --compressed -fsSkL http://services.developer.nhs.uk/repositories/hdn/precise/main/hdn-dts-read_VERSION_all.tar >hdn-dts-read_VERSION_all.tar` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-read_VERSION_all.tar --directory /`.
1. Type `rm hdn-dts-read_VERSION_all.tar`.

## Using the standalone jars
The jars are listed under a version number (`VERSION` below). You'll need to know the version number of the jar you wish to download. Browse to [http://services.developer.nhs.uk/repositories/hdn/jars/](http://services.developer.nhs.uk/repositories/hdn/jars/) to see the possibilities. The jar you'll need is called `hdn-dts-read.jar`.

This jar is _standalone_. This means that it:-

* has a manifest so you can run as just `java -jar FILE_NAME.jar`
* includes all dependent jars, including third party dependencies.

Once you have downloaded the _standalone_ jar file you want, you can run it:-

    java -jar hdn-dts-read.jar

If for some reason, you don't want the embedded dependencies, you can download them without as `hdn-dts-read-without-third-party-dependencies.jar`.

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
