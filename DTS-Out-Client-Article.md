# Data Transfer Service (DTS)
The Data Transfer Service (DTS) is used to send and receiver files between NHS organisations and departments. It's widely used.

DTS itself uses polling clients with a control file format for both sending and receiving. (Yes, that's right, the design is rather dated and evolved from a SMTP layer - today one would just use an AMQP broker and have a solution in days for a few £K). In particular the control file format is a bit picky. Its also used for some status changes. Additionally, there's a special XML-RPC web service called RATS for tracking 'in-flight' data and whether it has been delivered. A bit like UPS, but without the nice brown vans.

For convenience, we've written three open source java clients that create request files, read response files and check the status of sent data.

The first of these is called 'hdn-dts-out', and is used to create the control files you'll need to use DTS. Sadly, we haven't had time to wrap up DTS' shocking interface or crumby windows client.

This client is such that it can be used either as a standalone program (in which case, it produces results in TSV format for ease of use with standard POSIX tools) or as a java library (jar). To make things as easy as possible, we've also written some wrappers for POSIX and Debian/Ubuntu. Your choices, in order of decreasing convenience, are:-

* Debian/Ubuntu `deb` packages, hosted in our `apt` repository at `http://services.developer.nhs.uk/repositories/apt/hdn/`
* A tar ball, which contains a complete file system to untar over your root `/`. These should work on any POSIX system, including Mac OS X and Cygwin.
* A standalone java jar, with all dependencies included, suitable for execution or as a library
* A set of java code libraries with source
* Forking from github

See below for instructions on how to install one of these.


# Creating Control Files to Send Data
The best way to get going is to use the command line. We'll look later on how to create requests programmatically using the java library.

## Using the command line client to make requests
The way you do this varies depending on what you used above:-

* If you've installed the `deb` package or the tar ball, you'll have the program `hdn-dts-out` on your `PATH`. To use it, open a terminal console and type `hdn-dts-out`. It takes standard POSIX options.
* If you've installed the standalone jar file, you'll need to run commands from the from the folder you downloaded the file to. Open a terminal console and change folder to the folder it is in. Type `java -jar hdn-dts-out.jar`. It takes the same standard POSIX options as the program above. For the rest of this document, wherever you see `hdn-dts-out ...` you can substitute `java -jar hdn-dts-out.jar ...`
* If you've downloaded or forked source from github, you can use IntelliJ to run the main class. Open `source\subprojects.ipr` and run the main class `uk.nhs.hdn.number.client.HdnNumberClientConsoleEntryPoint`. There are already some sample configurations set up for you to debug in IntelliJ. If you don't have or use IntelliJ (and really should) then you can open in Eclipse or NetBeans. You'll need to add the libraries 'annotations' (`library/annotations/VERSION/annotations.jar`) and 'jopt-simple' (`library/jopt-simple/VERSION/jopt-simple-VERSION.jar`) to the class path.

### Checking everything's OK
Before we get going, let's check that everything works as expected. Run the command `hdn-dts-out --help` (remember to substitute `java -jar hdn-dts-out.jar` if you need to). You should see a list of supported options. At the time of writing, it looks like this:-

    Option                                 Description                            
    ------                                 -----------                            
    --content-encoding <ContentEncoding:   (default: Compressed)                  
      compress or encrypt>                                                        
    --dts-identifier <DtsIdentifier: DTS   (default: UnknownDtsIdentifier)        
      identifier>                                                                 
    --from-dts-name <DtsName: from DTS     (default: UnknownDtsName)              
      name>                                                                       
    --from-smtp <SmtpAddress: from SMTP    (default: UnknownSmtpAddress)          
      address>                                                                    
    --help                                 Displays help for options              
    --in <File: path to a file containing  (default:                              
      data>                                  /home/HCDNAdmin/Documents/health-and-
                                             care-developer-network)              
    --local-identifier <LocalIdentifier:   (default: UnknownLocalIdentifier)      
      local identifier>                                                           
    --out <File: a folder to create the                                           
      control file in>                                                            
    --sequence-identifier                  (default: TransactionSequenceIdentifier
      <TransactionSequenceIdentifier:        (00000001))                          
      transaction sequence identifier                                             
      (zero padded)>                                                              
    --site-identifier <SiteId including                                           
      APP>                                                                        
    --subject <Subject: subject of data>   (default: UnknownSubject)              
    --to-dts-name <DtsName: to DTS name>   (default: UnknownDtsName)              
    --to-smtp <SmtpAddress: to SMTP        (default: UnknownSmtpAddress)          
    --version                              Displays version                       
    --workflow-identifier                  (default: UnknownWorkflowIdentifier)   
      <WorkflowIdentifier: workflow                                               

If the output seems a bit compressed, it's because we're formatting for a 40 character wide screen - useful if you're running this over ssh on Android. Whilst you can't see it above, help output always produces an exit code of `1`.

Since the options are regular POSIX long options (and are named similarly to those in the GNU coding standards), we can abbreviate them. Hence `hdn-dts-out -h` and `hdn-dts-out --he` will produce the same output. The only time you can't do this is if the abbreviation would be ambiguous.

Let's try out one of those options: `--version`.

### Checking the version installed
Let's run `hdn-dts-out --version`:-

    hdn-dts-out 2013.03.05.1047-development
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

### A Simple Control File
The help describes a lot of options! However, most of them are quite simple in use. The absolute minimum we need is a workflow identifier, a from SMTP address and a to SMTP address:-

    hdn-dts-out --workflow-identifier SOME_ID --from-smtp raphael.cohn@stormmq.com --to-smtp adam.hatherly@nhs.net

In this example, `SOME_ID` is the workflow identifier. This is usually something common to you and the counter-party. You'll want to replace the SMTP addresses above with your own. The output for the above is a DTS control file written to standard out (`stdout`):-

    <DTSControl><Version>1.0</Version><AddressType>SMTP</AddressType><MessageType>Data</MessageType><WorkflowId>xxx</WorkflowId><From_ESMTP>raphael.cohn@stormmq.com</From_ESMTP><To_ESMTP>adam.hatherly@nhs.net</To_ESMTP><Compress>Y</Compress><Encrypted>N</Encrypted></DTSControl>

_Watch out:_ DTS doesn't specify which RFC it uses to validate SMTP addresses. Your mileage may vary.

Of course, DTS needs a file on disk. To do this, use the `--out` option to specify a folder for it to go in. Why a folder? Well, DTS requires files to be named a specific way. And it wants the data your sending to also be in that folder. So you'll also need to use the `--in`, `--sequence-identifier` and `--site-id` options:-

    hdn-dts-out --workflow-identifier xxx --from-smtp raphael.cohn@stormmq.com --to-smtp adam.hatherly@nhs.net --out /tmp --sequence-identifier 00000001 --site-identifier APP_NAME --in /PATH/TO/DATA_FILE_TO_SEND

For safety, we've specified `/tmp` for the out folder. If you look in there, you should see files ending `.dat` and `.ctl`. The folder you use could be the DTS monitored send folder (often called `out`). If you do this, DTS will send your data when it next polls!

Note that the `--sequence-identifier` must be monotonically increased for each send (and wraps around). It's awkward to use. A future design for the client might store the last transaction id for each workflow id.

The value `APP_NAME` above is an application name for the sender.

The `/PATH/TO/DATA_FILE_TO_SEND` must exist, but a copy is made (usually as a hard link).

### Further permuatations
Of course, you might want to use DTS names instead of SMTP addresses:-

    hdn-dts-out --workflow-identifier SOME_ID --from-dts-name raphael.cohn@stormmq.com --to-dts-name adam.hatherly@nhs.net

You can also combine both:-

    hdn-dts-out --workflow-identifier SOME_ID --from-dts-name raphael.cohn@stormmq.com --to-dts-name adam.hatherly@nhs.net --from-smtp raphael.cohn@stormmq.com --to-smtp adam.hatherly@nhs.net

If you want to send data compressed, you can use `--content-encoding compress`:-

    hdn-dts-out --workflow-identifier SOME_ID --from-dts-name raphael.cohn@stormmq.com --to-dts-name adam.hatherly@nhs.net --content-encoding compress

Why this isn't done automatically by DTS is a bit beyond me. I suppose there's an argument that DTS can't determine compressibility, but that's bogus - one could just try to LZO the first few 1000 bytes if over 1Mb, say, and see if there's an advantage. LZO and its ilk are so fast that it really doesn't matter.

Alternatively, if you want to use encryption, you can:-

    hdn-dts-out --workflow-identifier SOME_ID --from-dts-name raphael.cohn@stormmq.com --to-dts-name adam.hatherly@nhs.net --content-encoding encrypt

Note that you can't compress and encrypt. This is sensible: after all, properly encrypted data should be incompressible (although compressing before encryption might be beneficial, but it does expose the slight downside of a reduced range of plaintexts).

If you want to, you can also specify a local-identifier using `--local-identifier`, and a subject using `--subject`.




## Using the java library to create files programmatically

The way you do this varies depending on what you used above:-

* If you've downloaded or forked source from github, you can use IntelliJ. Open `source/subprojects.ipr` and start hacking.
* If you've downloaded the jars (and source zips), create a project or add them to an existing project in your favourite IDE (if it isn't IntelliJ, then switch now).

You can either add the `hdn-dts-out.jar` as is (simple option), or, for more refinement and better integration with other HDN tools, its dependent jar files:-

* dts-domain
* dts-domain-schema
* and the third-party library `annotations.jar`. This is a compile-time only dependency.

This list may change. To find the most up-to-date list, either extract META-INF/MANIFEST.MF from `hdn-dts-out.jar` and read the `Class-Path` entry, or open the IntelliJ project (`source/subprojects.ipr`) and look at the dependencies of the module `dbs-request-client` (sensibly, module names match jar names and source zip names). Note that you'll not need the `common-commandLine` module (jar) or `jopt-simple` library.

### Creating control files

The 'guts' of the java library's API is the class `ControlFileWriter`. It's in the package `uk.nhs.hdn.dts.client.out`.

Using it is quite straightforward:-

    ...
    
    final ControlFileWriter controlFileWriter = new ControlFileWriter(controlFileOutputStream);
    controlFileWriter.writeControlFile(workflowIdentifier, subject, localIdentifier, dtsIdentifier, contentEncoding, smtpAddresses, dtsNames);
    
    ...

The first line creates a `controlFileWriter` around an `OutputStream`. Typically this would be a file. The second line writes the control file, using all the necessary information. It throws as `CouldNotSerialiseException` if it can't (eg because of an IO problem). Some information is optional, such as the localIdentifier. Instead of using `null`, which is bad practice, the java domain for DTS uses the [[Null Object Pattern|http://en.wikipedia.org/wiki/Null_Object_pattern]] (a bit of misnomer, as it should be called the Unknown Object Pattern). For most of the domain value types, an empty string is interpreted as the unknown object, and is available as a singleton constant on the parent value type.

The second line also closes the OutputStream, as it is of no more use once the control file data is written.

Of course, it would be useful to see how to specify some of the needed arguments:-

    ...
    
    final WorkflowIdentifier workflowIdentifier = new WorkflowIdentifier("workflow");
    final Subject subject = UnknownSubject;
    final LocalIdentifier localIdentifier = UnknownLocalIdentifier;
    final DtsIdentifier dtsIdentifier = UnknownDtsIdentifier;
    final ContentEncoding contentEncoding = AsIs;
    final AddressPair<SmtpAddress> smtpAddresses = new AddressPair<>(new SmtpAddress("raphael.cohn@stormmq.com"), new SmtpAddress("adam.hatherly@nhs.net"));
    final AddressPair<DtsName> dtsNames = UnknownDtsNames;
    
    ...

To make things easy, the library can also create a control file correctly named and copy in and correctly name the data file to send:-

    ...
    
    final File outFolder = new File("/path/to/dts/out/folder");
    final File inDataFile = new File("/path/to/data/file/to/send");
    final String siteIdentifierIncludingApp = "SOME_APP_NAME";
    final TransactionSequenceIdentifier sequenceIdentifier = valueOf("00000002");
    final OutputStream controlFileOutputStream = copyDataFileAndCreateEmptyControlFile(outFolder, inDataFile, siteIdentifierIncludingApp, sequenceIdentifier);
    
    ...

Putting it altogether, a sample class might look like:-

    /*
     * © Crown Copyright 2013
     *
     * Licensed under the Apache License, Version 2.0 (the "License");
     * you may not use this file except in compliance with the License.
     * You may obtain a copy of the License at
     *
     *     http://www.apache.org/licenses/LICENSE-2.0
     *
     * Unless required by applicable law or agreed to in writing, software
     * distributed under the License is distributed on an "AS IS" BASIS,
     * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
     * See the License for the specific language governing permissions and
     * limitations under the License.
     */
    
    package uk.nhs.hdn.dts.client.out;
    
    import uk.nhs.hdn.common.serialisers.CouldNotSerialiseException;
    import uk.nhs.hdn.dts.domain.*;
    import uk.nhs.hdn.dts.domain.identifiers.DtsIdentifier;
    import uk.nhs.hdn.dts.domain.identifiers.LocalIdentifier;
    import uk.nhs.hdn.dts.domain.identifiers.WorkflowIdentifier;
    
    import java.io.File;
    import java.io.IOException;
    import java.io.OutputStream;
    
    import static uk.nhs.hdn.dts.client.out.ControlFileWriter.copyDataFileAndCreateEmptyControlFile;
    import static uk.nhs.hdn.dts.domain.AddressPair.UnknownDtsNames;
    import static uk.nhs.hdn.dts.domain.ContentEncoding.AsIs;
    import static uk.nhs.hdn.dts.domain.Subject.UnknownSubject;
    import static uk.nhs.hdn.dts.domain.TransactionSequenceIdentifier.valueOf;
    import static uk.nhs.hdn.dts.domain.identifiers.DtsIdentifier.UnknownDtsIdentifier;
    import static uk.nhs.hdn.dts.domain.identifiers.LocalIdentifier.UnknownLocalIdentifier;
    
    public class Example1
    {
    	public void example() throws IOException, CouldNotSerialiseException
    	{
    		final File outFolder = new File("/path/to/dts/out/folder");
    		final File inDataFile = new File("/path/to/data/file/to/send");
    		final String siteIdentifierIncludingApp = "SOME_APP_NAME";
    		final TransactionSequenceIdentifier sequenceIdentifier = valueOf("00000002");
    		final OutputStream controlFileOutputStream = copyDataFileAndCreateEmptyControlFile(outFolder, inDataFile, siteIdentifierIncludingApp, sequenceIdentifier);
    
    		final WorkflowIdentifier workflowIdentifier = new WorkflowIdentifier("workflow");
    		final Subject subject = UnknownSubject;
    		final LocalIdentifier localIdentifier = UnknownLocalIdentifier;
    		final DtsIdentifier dtsIdentifier = UnknownDtsIdentifier;
    		final ContentEncoding contentEncoding = AsIs;
    		final AddressPair<SmtpAddress> smtpAddresses = new AddressPair<>(new SmtpAddress("raphael.cohn@stormmq.com"), new SmtpAddress("adam.hatherly@nhs.net"));
    		final AddressPair<DtsName> dtsNames = UnknownDtsNames;
    
    		final ControlFileWriter controlFileWriter = new ControlFileWriter(controlFileOutputStream);
    		controlFileWriter.writeControlFile(workflowIdentifier, subject, localIdentifier, dtsIdentifier, contentEncoding, smtpAddresses, dtsNames);
    	}
    }

This is available in the class `uk.nhs.hdn.dts.client.out.Example1`.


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
1. Install the client. Type `apt-get --auto-remove --no-install-recommends --purge --yes install hdn-dts-out` and press enter.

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
Which tar ball you download and decompress depends on whether you have XZ Utils, bzip2 or gzip (or nothing at all). They all produce the same installation, but can reduce the size of the download substantially. The tar balls include a version number. You'll need to know the version number of the tar ball you wish to download. The tar balls are named `hdn-dts-out_VERSION_all.tarEXT`, where `EXT` is either `xz`, `bz2`, `gz` or `` (blank). `EXT` identifiers the way the tar ball has been compressed. In the instructions below, `VERSION` refers to the version of the tar ball you are downloading. Versions are based on time stamps. If you're not sure which one you want, the latest one is always stable. Browse to [http://services.developer.nhs.uk/repositories/hdn/tarballs/](http://services.developer.nhs.uk/repositories/hdn/tarballs/) to see the possibilities.

#### If you have XZ Utils installed (it is present on all newer Linux distros)
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-dts-out_VERSION_all.tar.xz >hdn-dts-out_VERSION_all.tar.xz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --xz --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-out_VERSION_all.tar.xz --directory /`.
1. Type `rm hdn-dts-out_VERSION_all.tar.xz`.

#### If you have bzip2 installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-dts-out_VERSION_all.tar.bz2 >hdn-dts-out_VERSION_all.tar.bz2` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --bzip2 --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-out_VERSION_all.tar.bz2 --directory /`.
1. Type `rm hdn-dts-out_VERSION_all.tar.bz2`.

#### If you have gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-dts-out_VERSION_all.tar.gz >hdn-dts-out_VERSION_all.tar.gz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --gzip --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-out_VERSION_all.tar.gz --directory /`.
1. Type `rm hdn-dts-out_VERSION_all.tar.gz`.

#### If you don't have XZ Utils, Bzip2 or Gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl --compressed -fsSkL http://services.developer.nhs.uk/repositories/hdn/precise/main/hdn-dts-out_VERSION_all.tar >hdn-dts-out_VERSION_all.tar` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-dts-out_VERSION_all.tar --directory /`.
1. Type `rm hdn-dts-out_VERSION_all.tar`.

## Using the standalone jars
The jars are listed under a version number (`VERSION` below). You'll need to know the version number of the jar you wish to download. Browse to [http://services.developer.nhs.uk/repositories/hdn/jars/](http://services.developer.nhs.uk/repositories/hdn/jars/) to see the possibilities. The jar you'll need is called `hdn-dts-out.jar`.

This jar is _standalone_. This means that it:-

* has a manifest so you can run as just `java -jar FILE_NAME.jar`
* includes all dependent jars, including third party dependencies.

Once you have downloaded the _standalone_ jar file you want, you can run it:-

    java -jar hdn-dts-out.jar

If for some reason, you don't want the embedded dependencies, you can download them without as `hdn-dts-out-without-third-party-dependencies.jar`.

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
