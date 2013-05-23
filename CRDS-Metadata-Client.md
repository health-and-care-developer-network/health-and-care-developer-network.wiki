# Finding information - the HDN CRDS Metadata Web Service
To make it easier to find out information about the range of barcodes in use in the NHS, the CRDS Metadata Web Service has been written. It's a simple REST interface with an endpoint at `http://services.developer.nhs.uk/crds/registry/metadata/`. More details on the service are HERE.

The service provides a way to find out details (metadata) about the source of patient data. A source is usually a system (or sub-system), known as a repository, which exists inside a provider (such as a NHS trust) which provides a particular kind of patient data - known for want of a better term write now as a 'stuff identifier'. Such stuff might be patient administration records, or end of life care details. The idea is that the absolute minimum of metadata is get - just enough to identify where information is stored, where it has changed and to be able to subscribe to notifications of changes to it.

For convenience, we've written an open source java client that exposes it to end users. The client is such that it can be used either as a standalone program (in which case, it produces results in TSV format for ease of use with standard POSIX tools) or as a java library (jar). To make things as easy as possible, we've also written some wrappers for POSIX and Debian/Ubuntu. Your choices, in order of decreasing convenience, are:-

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

* If you've installed the `deb` package or the tar ball, you'll have the program `hdn-crds-registry-metadata` on your `PATH`. To use it, open a terminal console and type `hdn-crds-registry-metadata`. It takes standard POSIX options.
* If you've installed the standalone jar file, you'll need to run commands from the from the folder you downloaded the file to. Open a terminal console and change folder to the folder it is in. Type `java -jar hdn-crds-registry-metadata.jar`. It takes the same standard POSIX options as the program above. For the rest of this document, wherever you see `hdn-crds-registry-metadata ...` you can substitute `java -jar hdn-crds-registry-metadata.jar ...`
* If you've downloaded or forked source from github, you can use IntelliJ to run the main class. Open `source\subprojects.ipr` and run the main class `uk.nhs.hdn.dbs.request.client.HdnDbsRequestConsoleEntryPoint`. There are already some sample configurations set up for you to debug in IntelliJ. If you don't have or use IntelliJ (and really should) then you can open in Eclipse or NetBeans. You'll need to add the libraries 'annotations' (`library/annotations/VERSION/annotations.jar`) and 'jopt-simple' (`library/jopt-simple/VERSION/jopt-simple-VERSION.jar`) to the class path.

### Checking everything's OK
Before we get going, let's check that everything works as expected. Run the command `hdn-crds-registry-metadata --help` (remember to substitute `java -jar hdn-crds-registry-metadata.jar` if you need to). You should see a list of supported options. At the time of writing, it looks like this:-
    
    Option                                 Description                       
    ------                                 -----------                       
    --domain-name <domain name to connect  FQDN of server (default: services.
      to>                                    developer.nhs.uk)               
    --help                                 Displays help for options         
    --port <Integer: port to connect to    Port to connect on (default: 80)  
      HTTP(S) on>                                                            
    --provider <Provider Identifier UUID>  provider                          
    --repository <Repository Identifier    repository                        
      UUID>                                                                  
    --stuff <Stuff Identifier UUID>        stuff                             
    --use-https [Boolean]                  Use HTTPS (default: true)         
    --version                              Displays version                  

If the output seems a bit compressed, it's because we're formatting for a 40 character wide screen - useful if you're running this over ssh on Android. Whilst you can't see it above, help output always produces an exit code of `1`.

Since the options are regular POSIX long options (and are named similarly to those in the GNU coding standards), we can abbreviate them. Hence `hdn-crds-registry-metadata -h` and `hdn-crds-registry-metadata --he` will produce the same output. The only time you can't do this is if the abbreviation would be ambiguous.

Let's try out one of those options: `--version`.

### Checking the version installed
Let's run `hdn-crds-registry-metadata --version`:-

    hdn-crds-registry-metadata 2013.05.22.1521-development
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

Standard GNU-like stuff. It's worth understanding the version number, in this case, `2013.05.22.1521-development`. The part before the hyphen is the timestamp of the last git check in used to build the binary - you should be able to find it using `git log`. Additionally, this should match the version of the `deb` package. The part after is the git branch the code was built from. Usually this will be either `development` or `master`.

If instead it says `unknown version` then it means you're using code you've compiled yourself or wasn't released 'officially'.

### Simple Query to Find out about specific metadata for a provider
To find out about a specific provider, it couldn't be easier. You'll need a provider identifier. In our system, these are modelled as UUIDs. UUIDs are used because they're a simple way to allow for distributed creation of data in large, complex systems. In real use, our system would be large and distributed. There's no current way to search for provider identifiers. (That's easily solved, but it does have a slightly unpleasant edge case to be aware of: the set of metadata has the potential to become large enough to time out or substantially reduce connectivity to a REST web server; a real system might offload metadata retrieval to a subsidiary system).

To get you going, we've already loaded some providers:-

* 2dbf298f-eed9-474d-bf8b-d70f68b83417
* b58a74c0-0b91-40d9-b460-d82d13c68b90

Let's look up the first one:-

    hdn-crds-registry-metadata --provider 2dbf298f-eed9-474d-bf8b-d70f68b83417

This will produce TSV (tab separated value) output to standard out (`stdout`) of all the known NHS organisations using GS1 company prefixes:-

    identifier	lastModified	organisationalDataServiceCode repositoryIdentifiers
    2dbf298f-eed9-474d-bf8b-d70f68b83417	1366365019	XODS111	66dad8b0-72c7-4164-a8b2-27ae6b7467cf
    ...

It starts with a header line and has one line of data. The exit code will be `0`. If you don't want the header, you can use `tail` to remove it:-

    hdn-crds-registry-metadata --provider 2dbf298f-eed9-474d-bf8b-d70f68b83417 | tail -n +2

The output can be further used in other POSIX tools, such as `awk` or `cut`. It can also be piped to `sort`.

The `lastModified` is a timestamp in milliseconds since the Unix epoch (1st January 1970 00:00 UTC). Such a timestamp is strictly monotonic; its usefulness relies on originating systems maintaining an accurate system clock. (If using NTP to maintain such a clock, then time can briefly appear to run backward or stand still under rare circumstances). The `organisationalDataServiceCode` is supposed to be an 'ODS' like code. The repository identifiers represent the systems known of to contain patient data at that provider.

If unsuccessful, the program will produce a stack trace on standard error (`stderr`) and an exit code of `2`. For example,

    hdn-crds-registry-metadata --provider 2dbf298f-eed9-474d-bf8b-d70f68b83419

Produces

    uk.nhs.hdn.common.http.client.exceptions.UnacceptableResponseException: Unacceptable response because was not a successful 2xx response code, but 404
    	at uk.nhs.hdn.common.http.client.json.JsonGetHttpResponseUser.guardResponseIsValid(JsonGetHttpResponseUser.java:89)
    	at uk.nhs.hdn.common.http.client.json.JsonGetHttpResponseUser.response(JsonGetHttpResponseUser.java:61)
    	at uk.nhs.hdn.common.http.client.JavaHttpClient.receive(JavaHttpClient.java:132)
    	at uk.nhs.hdn.common.http.client.JavaHttpClient.get(JavaHttpClient.java:101)
    	at uk.nhs.hdn.barcodes.gs1.client.ClientApplication.listCompanyPrefixForGlobalTradeItemNumber(ClientApplication.java:57)
    	at uk.nhs.hdn.barcodes.gs1.client.application.Demonstration.demonstrateClientApplication(Demonstration.java:52)
    	at uk.nhs.hdn.barcodes.gs1.client.application.HdnGs1ClientConsoleEntryPoint.execute(HdnGs1ClientConsoleEntryPoint.java:75)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:340)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:67)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:61)
    	at uk.nhs.hdn.barcodes.gs1.client.application.HdnGs1ClientConsoleEntryPoint.main(HdnGs1ClientConsoleEntryPoint.java:46)


### Simple Query to Find out about specific metadata for a repository
Let's explore using the repository identifier `66dad8b0-72c7-4164-a8b2-27ae6b7467cf` from the last section. Repository identifiers are UUIDs, for the same reasons that provider identifiers are (see above). Using the command-line:-

    hdn-crds-registry-metadata --repository 66dad8b0-72c7-4164-a8b2-27ae6b7467cf

Which provides a single header line and a data line:-

    identifier	lastModified	systemDescription systemLocation
    66dad8b0-72c7-4164-a8b2-27ae6b7467cf	1366365019	Repository Example	http://services.developer.nhs.uk/crds/repository/example

The `lastModified` is a timestamp in milliseconds since the Unix epoch (1st January 1970 00:00 UTC), with the same purpose as that for provider identifiers (see above). The `systemDescription` is a simple description identifying the repository's system. It might be 'South Shields Patient Admin System', for instance. The `systemLocation` is an URI identifying where the system's public endpoint, or access details or wiki is. It is not intended to be anything more than informational. Such an endpoint should capture at the very least who to talk to, who owns the data and how to get in touch (with emergency contact details if the data on it is needed urgently).

### Simple Query to Find out about 'stuff'
'Stuff' is the catch-all term we're using to describe the kind of patient data held on a repository. It might be end of life care records, or just blood pressure measurements. It doesn't really matter. A repository might contain more than one kind of stuff. Whenever a record of 'stuff' changes, an event is raised and broadcast to the registry. Events simply record which stuff changed, and, in very broad terms how (Created, Updated or Deleted). Currently, we don't capture anything more detailed than 'stuff', although an argument could be made for an (optional) 'what' stuff key. So what's 'what'? Well, imagine the fitting of medical implants. The what might refer to a medical implant batch number, and the stuff might be 'breast implant fitting'. This then leverages the ability to subscribe and, in real-time, identify, the fitting of knowingly defective implants - even after a recall has been issued. Since the metadata above captures repository contact details, a vigilant administrator can intercept within minutes violations and make the necessary sharp phone calls.

To see data about stuff, we query using a stuff identifiers. Stuff identifiers are UUIDs for the same reasons providers and repository identifiers are. Let's use a known good one, `599dbd25-3c3e-4b7a-868b-37b653f394dd`:-

    hdn-crds-registry-metadata --stuff 599dbd25-3c3e-4b7a-868b-37b653f394dd

Which gives a single head row and data row:-

	identifier	lastModified	stuffDescription
	599dbd25-3c3e-4b7a-868b-37b653f394dd	1366365019	Palliative Care Record

Obviously, a useful extension to this functionality would be to search through stuff, and to be able to assign access controls to it (so that certain users couldn't obtain sensitive stuff, eg sexual health records).



## Using the java library to make requests programmatically

The way you do this varies depending on what you used above:-

* If you've downloaded or forked source from github, you can use IntelliJ. Open `source/subprojects.ipr` and start hacking.
* If you've downloaded the jars (and source zips), create a project or add them to an existing project in your favourite IDE (if it isn't IntelliJ, then switch now).

You can either add the `hdn-crds-registry-metadata.jar` as is (simple option), or, for more refinement and better integration with other HDN tools, its dependent jar files. The best way to discover theser (there's a lot of them) is to check the dependencies of the `hdn-crds-registry-metadata` module in IntelliJ. You could also extract the extract META-INF/MANIFEST.MF from `hdn-crds-registry-metadata.jar` and read the `Class-Path` entry (and then all its child jars' Class-Path entries).


### Simple Query to Find out about specific metadata for a provider

The 'guts' of the java library's API is the class `ConcreteCrdsRestApi`. It's in the package `uk.nhs.hdn.crds.registry.client`.

A simple code snippet might look like:-

    ...
    
    final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    final ProviderIdentifier providerIdentifier = new ProviderIdentifier(UUID.fromString("2dbf298f-eed9-474d-bf8b-d70f68b83417"));
    final ApiMethod<ProviderMetadataRecord> providerMetadataRecordApiMethod = crdsRestApi.providerMetadataRecord(providerIdentifier);
    final ProviderMetadataRecord providerMetadataRecord = providerMetadataRecordApiMethod.execute();
    
    ...

The first line creates an instance of the default `CrdsRestApi`. This object is immutable and thread-safe. It can also be constructed using its constructor or a static helper method, for more control over where the REST endpoint resides. The default points to `services.developer.nhs.uk`.

The second line creates an immutable, thread-safe provider identifier from a string representing an UUID.

The third line creates an immutable, thread-safe object for retrieving results from the endpoint.

The fourth line gets results (if successful). This method is thread-safe and side-effect free; it can be called many times to get the latest data. If it fails, it may throw one of three exceptions:-

* `UnacceptableResponseException`: This should not normally occur. It implies that the web service returned a non-200 OK response code.
* `CorruptResponseException`: The returned response was corrupt in some way. If this occurs consistently, then the web server is broken. Intermittently, it may be due to unreliable network topology.
* `CouldNotConnectHttpException`: A ronseal exception. Usually indicative of poor network conditions or that the remote server is unavailable. Being hosted on azure, pinging the server will not work to try to isolate the cause.

The result is a `ProviderMetadataRecord` which is equivalent to a data row returned by the command line client. A provider metadata record has four main values:-


    final ProviderIdentifier providerIdentifierIdenticalToThatQueriedFor = providerMetadataRecord.identifier;
    final long lastModified = providerMetadataRecord.lastModified;
    final String organisationalDataServiceCode = providerMetadataRecord.organisationalDataServiceCode;
    final LinkedHashSet<RepositoryIdentifier> repositoryIdentifiers = providerMetadataRecord.repositoryIdentifiers;

The `repositoryIdentifiers` are consistently ordered but not in any particular sort order.

Putting it all together, a simple sample class might look like:-

    package uk.nhs.hdn.crds.registry.client.metadata;
    
    import uk.nhs.hdn.common.http.client.ApiMethod;
    import uk.nhs.hdn.common.http.client.exceptions.CorruptResponseException;
    import uk.nhs.hdn.common.http.client.exceptions.CouldNotConnectHttpException;
    import uk.nhs.hdn.common.http.client.exceptions.UnacceptableResponseException;
    import uk.nhs.hdn.crds.registry.client.ConcreteCrdsRestApi;
    import uk.nhs.hdn.crds.registry.client.CrdsRestApi;
    import uk.nhs.hdn.crds.registry.domain.identifiers.ProviderIdentifier;
    import uk.nhs.hdn.crds.registry.domain.identifiers.RepositoryIdentifier;
    import uk.nhs.hdn.crds.registry.domain.metadata.ProviderMetadataRecord;
    
    import java.util.LinkedHashSet;
    import java.util.UUID;
    
    public final class Example1
    {
    	public void example() throws UnacceptableResponseException, CouldNotConnectHttpException, CorruptResponseException
    	{
    		final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    		final ProviderIdentifier providerIdentifier = new ProviderIdentifier(UUID.fromString("2dbf298f-eed9-474d-bf8b-d70f68b83417"));
    		final ApiMethod<ProviderMetadataRecord> providerMetadataRecordApiMethod = crdsRestApi.providerMetadataRecord(providerIdentifier);
    		final ProviderMetadataRecord providerMetadataRecord = providerMetadataRecordApiMethod.execute();
    
    		final ProviderIdentifier providerIdentifierIdenticalToThatQueriedFor = providerMetadataRecord.identifier;
    		final long lastModified = providerMetadataRecord.lastModified;
    		final String organisationalDataServiceCode = providerMetadataRecord.organisationalDataServiceCode;
    		final LinkedHashSet<RepositoryIdentifier> repositoryIdentifiers = providerMetadataRecord.repositoryIdentifiers;
    	}
    }


To see it in code, look at the class `uk.nhs.hdn.crds.registry.client.metadata.Example1`.


### Simple Query to Find out about specific metadata for a repository

A simple code snippet might look like:-

    ...
    
    final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    final RepositoryIdentifier repositoryIdentifier = new RepositoryIdentifier(UUID.fromString("2dbf298f-eed9-474d-bf8b-d70f68b83417"));
    final ApiMethod<RepositoryMetadataRecord> repositoryMetadataRecordApiMethod = crdsRestApi.repositoryMetadataRecord(repositoryIdentifier);
    final RepositoryMetadataRecord repositoryMetadataRecord = repositoryMetadataRecordApiMethod.execute();
    
    ...

The first line creates an instance of the default `CrdsRestApi`. This object is immutable and thread-safe. It can also be constructed using its constructor or a static helper method, for more control over where the REST endpoint resides. The default points to `services.developer.nhs.uk`.

The second line creates an immutable, thread-safe repository identifier from a string representing an UUID.

The third line creates an immutable, thread-safe object for retrieving results from the endpoint.

The fourth line gets results (if successful). This method is thread-safe and side-effect free; it can be called many times to get the latest data. If it fails, it may throw one of three exceptions:-

* `UnacceptableResponseException`: This should not normally occur. It implies that the web service returned a non-200 OK response code.
* `CorruptResponseException`: The returned response was corrupt in some way. If this occurs consistently, then the web server is broken. Intermittently, it may be due to unreliable network topology.
* `CouldNotConnectHttpException`: A ronseal exception. Usually indicative of poor network conditions or that the remote server is unavailable. Being hosted on azure, pinging the server will not work to try to isolate the cause.

The result is a `RepositoryMetadataRecord` which is equivalent to a data row returned by the command line client. A repository metadata record has four main values:-

    final RepositoryIdentifier repositoryIdentifierIdenticalToThatQueriedFor = repositoryMetadataRecord.identifier;
    final long lastModified = repositoryMetadataRecord.lastModified;
    final String systemDescription = repositoryMetadataRecord.systemDescription;
    final URI systemLocation = repositoryMetadataRecord.systemLocation;

Putting it all together, a simple sample class might look like:-

    package uk.nhs.hdn.crds.registry.client.metadata;
    
    import uk.nhs.hdn.common.http.client.ApiMethod;
    import uk.nhs.hdn.common.http.client.exceptions.CorruptResponseException;
    import uk.nhs.hdn.common.http.client.exceptions.CouldNotConnectHttpException;
    import uk.nhs.hdn.common.http.client.exceptions.UnacceptableResponseException;
    import uk.nhs.hdn.crds.registry.client.ConcreteCrdsRestApi;
    import uk.nhs.hdn.crds.registry.client.CrdsRestApi;
    import uk.nhs.hdn.crds.registry.domain.identifiers.RepositoryIdentifier;
    import uk.nhs.hdn.crds.registry.domain.metadata.RepositoryMetadataRecord;
    
    import java.net.URI;
    import java.util.UUID;
    
    public final class Example2
    {
    	public void example() throws UnacceptableResponseException, CouldNotConnectHttpException, CorruptResponseException
    	{
    		final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    		final RepositoryIdentifier repositoryIdentifier = new RepositoryIdentifier(UUID.fromString("66dad8b0-72c7-4164-a8b2-27ae6b7467cf"));
    		final ApiMethod<RepositoryMetadataRecord> repositoryMetadataRecordApiMethod = crdsRestApi.repositoryMetadataRecord(repositoryIdentifier);
    		final RepositoryMetadataRecord repositoryMetadataRecord = repositoryMetadataRecordApiMethod.execute();
    
    		final RepositoryIdentifier repositoryIdentifierIdenticalToThatQueriedFor = repositoryMetadataRecord.identifier;
    		final long lastModified = repositoryMetadataRecord.lastModified;
    		final String systemDescription = repositoryMetadataRecord.systemDescription;
    		final URI systemLocation = repositoryMetadataRecord.systemLocation;
    	}
    }


To see it in code, look at the class `uk.nhs.hdn.crds.registry.client.metadata.Example2`.


### Simple Query to Find out about 'stuff'

A simple code snippet might look like:-

    ...
    
    final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    final StuffIdentifier stuffIdentifier = new StuffIdentifier(UUID.fromString("2dbf298f-eed9-474d-bf8b-d70f68b83417"));
    final ApiMethod<StuffMetadataRecord> stuffMetadataRecordApiMethod = crdsRestApi.stuffMetadataRecord(stuffIdentifier);
    final StuffMetadataRecord stuffMetadataRecord = stuffMetadataRecordApiMethod.execute();
    
    ...

The first line creates an instance of the default `CrdsRestApi`. This object is immutable and thread-safe. It can also be constructed using its constructor or a static helper method, for more control over where the REST endpoint resides. The default points to `services.developer.nhs.uk`.

The second line creates an immutable, thread-safe stuff identifier from a string representing an UUID.

The third line creates an immutable, thread-safe object for retrieving results from the endpoint.

The fourth line gets results (if successful). This method is thread-safe and side-effect free; it can be called many times to get the latest data. If it fails, it may throw one of three exceptions:-

* `UnacceptableResponseException`: This should not normally occur. It implies that the web service returned a non-200 OK response code.
* `CorruptResponseException`: The returned response was corrupt in some way. If this occurs consistently, then the web server is broken. Intermittently, it may be due to unreliable network topology.
* `CouldNotConnectHttpException`: A ronseal exception. Usually indicative of poor network conditions or that the remote server is unavailable. Being hosted on azure, pinging the server will not work to try to isolate the cause.

The result is a `StuffMetadataRecord` which is equivalent to a data row returned by the command line client. A stuff metadata record has three main values:-

    final StuffIdentifier stuffIdentifierIdenticalToThatQueriedFor = stuffMetadataRecord.identifier;
    final long lastModified = stuffMetadataRecord.lastModified;
    final String stuffDescription = stuffMetadataRecord.stuffDescription;

Putting it all together, a simple sample class might look like:-

    package uk.nhs.hdn.crds.registry.client.metadata;
    
    import uk.nhs.hdn.common.http.client.ApiMethod;
    import uk.nhs.hdn.common.http.client.exceptions.CorruptResponseException;
    import uk.nhs.hdn.common.http.client.exceptions.CouldNotConnectHttpException;
    import uk.nhs.hdn.common.http.client.exceptions.UnacceptableResponseException;
    import uk.nhs.hdn.crds.registry.client.ConcreteCrdsRestApi;
    import uk.nhs.hdn.crds.registry.client.CrdsRestApi;
    import uk.nhs.hdn.crds.registry.domain.identifiers.StuffIdentifier;
    import uk.nhs.hdn.crds.registry.domain.metadata.StuffMetadataRecord;
    
    import java.util.UUID;
    
    public final class Example3
    {
    	public void example() throws UnacceptableResponseException, CouldNotConnectHttpException, CorruptResponseException
    	{
    		final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    		final StuffIdentifier stuffIdentifier = new StuffIdentifier(UUID.fromString("2dbf298f-eed9-474d-bf8b-d70f68b83417"));
    		final ApiMethod<StuffMetadataRecord> stuffMetadataRecordApiMethod = crdsRestApi.stuffMetadataRecord(stuffIdentifier);
    		final StuffMetadataRecord stuffMetadataRecord = stuffMetadataRecordApiMethod.execute();
    
    		final StuffIdentifier stuffIdentifierIdenticalToThatQueriedFor = stuffMetadataRecord.identifier;
    		final long lastModified = stuffMetadataRecord.lastModified;
    		final String stuffDescription = stuffMetadataRecord.stuffDescription;
    	}
    }


To see it in code, look at the class `uk.nhs.hdn.crds.registry.client.metadata.Example3`.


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
1. Install the GS1 client. Type `apt-get --auto-remove --no-install-recommends --purge --yes install hdn-crds-registry-metadata` and press enter.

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
Which tar ball you download and decompress depends on whether you have XZ Utils, bzip2 or gzip (or nothing at all). They all produce the same installation, but can reduce the size of the download substantially. The tar balls include a version number. You'll need to know the version number of the tar ball you wish to download. The tar balls are named `hdn-crds-registry-metadata_VERSION_all.tarEXT`, where `EXT` is either `xz`, `bz2`, `gz` or `` (blank). `EXT` identifiers the way the tar ball has been compressed. In the instructions below, `VERSION` refers to the version of the tar ball you are downloading. Versions are based on time stamps. If you're not sure which one you want, the latest one is always stable. Browse to [http://services.developer.nhs.uk/repositories/hdn/tarballs/](http://services.developer.nhs.uk/repositories/hdn/tarballs/) to see the possibilities.

#### If you have XZ Utils installed (it is present on all newer Linux distros)
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-crds-registry-metadata_VERSION_all.tar.xz >hdn-crds-registry-metadata_VERSION_all.tar.xz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --xz --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-metadata_VERSION_all.tar.xz --directory /`.
1. Type `rm hdn-crds-registry-metadata_VERSION_all.tar.xz`.

#### If you have bzip2 installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-crds-registry-metadata_VERSION_all.tar.bz2 >hdn-crds-registry-metadata_VERSION_all.tar.bz2` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --bzip2 --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-metadata_VERSION_all.tar.bz2 --directory /`.
1. Type `rm hdn-crds-registry-metadata_VERSION_all.tar.bz2`.

#### If you have gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-crds-registry-metadata_VERSION_all.tar.gz >hdn-crds-registry-metadata_VERSION_all.tar.gz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --gzip --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-metadata_VERSION_all.tar.gz --directory /`.
1. Type `rm hdn-crds-registry-metadata_VERSION_all.tar.gz`.

#### If you don't have XZ Utils, Bzip2 or Gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl --compressed -fsSkL http://services.developer.nhs.uk/repositories/hdn/precise/main/hdn-crds-registry-metadata_VERSION_all.tar >hdn-crds-registry-metadata_VERSION_all.tar` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-metadata_VERSION_all.tar --directory /`.
1. Type `rm hdn-crds-registry-metadata_VERSION_all.tar`.

## Using the standalone jars
The jars are listed under a version number (`VERSION` below). You'll need to know the version number of the jar you wish to download. Browse to [http://services.developer.nhs.uk/repositories/hdn/jars/](http://services.developer.nhs.uk/repositories/hdn/jars/) to see the possibilities. The jar you'll need is called `hdn-crds-registry-metadata.jar`.

This jar is _standalone_. This means that it:-

* has a manifest so you can run as just `java -jar FILE_NAME.jar`
* includes all dependent jars, including third party dependencies.

Once you have downloaded the _standalone_ jar file you want, you can run it:-

    java -jar hdn-crds-registry-metadata.jar

If for some reason, you don't want the embedded dependencies, you can download them without as `hdn-crds-registry-metadata-without-third-party-dependencies.jar`.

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
