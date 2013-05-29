# Finding information - the HDN CRDS Patient Web Service
So, how do you find out which systems know what about a patient? That's what the HDN CRDS Patient Web Service is for. It allows one to query a registry of high-level patient data which uses the briefest of metadata to capture who knows what. In our demonstration design, we don't enforce access control check, but these could be easily added (for example, providing credentials using HTTP basic auth over client-authentication TLS) and checked (can this patient, with this kind of data, be seen by this user).

The web service is a simple REST interface with an endpoint at `http://services.developer.nhs.uk/crds/registry/patient/`. Like other HDN REST interfaces, it supports returning results as JSON, XML and JSON-P. TSV and CSV are not supported, as the data is deeply hierarchal. There's also no way to find all patients. In practice, such an use case is likely to create terrible performance problems, and expose significant security challenges. A production system will probably have features to do so, but they're likely to much more complex than any example we could produce here, and involve topics such as psuedonymisation.

It's easy to use with common HTTP tools, like `curl` or `wget`, directly from the command-line. For convenience, we've also written an open source java client that exposes it to end users. The client is such that it can be used either as a standalone program (in which case, it produces results in an internal tuple format) or as a java library (jar). To make things as easy as possible, we've also written some wrappers for POSIX and Debian/Ubuntu. Your choices, in order of decreasing convenience, are:-

* `curl` or `wget`, which you've got one or the other installed already if you a POSIX system (including Cygwin)
* Debian/Ubuntu `deb` packages, hosted in our `apt` repository at `http://services.developer.nhs.uk/repositories/apt/hdn/`
* A tar ball, which contains a complete file system to untar over your root `/`. These should work on any POSIX system, including Mac OS X and Cygwin.
* A standalone java jar, with all dependencies included, suitable for execution or as a library
* A set of java code libraries with source
* Forking from github

See below for instructions on how to install one of these.


# Making Requests
The best way to get going is to use `curl` or `wget`. We'll look later on how to use our command-line client and how to create requests programmatically using the java library.

## Using `curl` or `wget`
`curl` is commonly installed by default on most Mac OS X and BSD-based machines. `wget` is installed by default on most Debian-based Linux distributions, including Ubuntu. If you have one and want to try the other, simply install using your system's package manager (aka `apt`, `aptitude`, `yum`, `rpm`, `pkg`, etc, and things such as `homebrew` on Mac OS X). The instructions below are for `curl`, but include useful information that you should be aware of even if you're going to use `wget`.

### Using `curl`
It couldn't be easier to find patient metadata for a known patient. Searches use the NHS patient number as an unique identifier as part of the URL. For instance, for a patient with a NHS number of `1234567881`:-

    curl http://services.developer.nhs.uk/crds/registry/patient/1234567881

Which gives a response, in JSON, of:-

    [{"patientIdentifier":"1234567881","lastModified":1369820357217,"knownProviders":{"2dbf298f-eed9-474d-bf8b-d70f68b83417":{"providerIdentifier":"2dbf298f-eed9-474d-bf8b-d70f68b83417","knownRepositories":{"66dad8b0-72c7-4164-a8b2-27ae6b7467cf":{"repositoryIdentifier":"66dad8b0-72c7-4164-a8b2-27ae6b7467cf","stuffRecords":{"599dbd25-3c3e-4b7a-868b-37b653f394dd":{"stuffIdentifier":"599dbd25-3c3e-4b7a-868b-37b653f394dd","stuffEvents":[{"stuffEventIdentifier":"4e3ccfac-fa2e-4562-8320-b11fd7accd03","timestamp":1366365019,"stuffEventKind":"Created"}]}}}}}}}]

The HTTP Response Code is `200 OK`.

You might find it useful to pretty-print the JSON:-

    [{
    	"patientIdentifier": "1234567881",
    	"lastModified": 1369820357217,
    	"knownProviders":
    	{
    		"2dbf298f-eed9-474d-bf8b-d70f68b83417":
    		{
    			"providerIdentifier": "2dbf298f-eed9-474d-bf8b-d70f68b83417",
    			"knownRepositories":
    			{
    				"66dad8b0-72c7-4164-a8b2-27ae6b7467cf":
    				{
    					"repositoryIdentifier": "66dad8b0-72c7-4164-a8b2-27ae6b7467cf",
    					"stuffRecords":
    					{
    						"599dbd25-3c3e-4b7a-868b-37b653f394dd":
    						{
    							"stuffIdentifier": "599dbd25-3c3e-4b7a-868b-37b653f394dd",
    							"stuffEvents":
    							[{
    								"stuffEventIdentifier": "4e3ccfac-fa2e-4562-8320-b11fd7accd03",
    								"timestamp": 1366365019,
    								"stuffEventKind": "Created"
    							}]
    						}
    					}
    				}
    			}
    		}
    	}
    }]

The results are returned as an array of one object - not a single root object. Whilst this might seem unusual, it is useful, as other results returning patient data will return arrays - so one has to write and maintain one parser, not two. The fields are quite straightforward:-

* The `lastModified` is a timestamp in milliseconds since the Unix epoch (1st January 1970 00:00 UTC) when any patient data was modified. Such a timestamp is strictly monotonic; its usefulness relies on originating systems maintaining an accurate system clock. (If using NTP to maintain such a clock, then time can briefly appear to run backward or stand still under rare circumstances). The `organisationalDataServiceCode` is supposed to be an 'ODS' like code. The repository identifiers represent the systems known of to contain patient data at that provider. It is 64-bit unsigned integer.
* The `knownProviders`, `knownRepositories` and `stuffRecords` are maps, where the key is an UUID identifier. They refer to records of different kinds of metadata. Please refer to the CRDS Metadata Article for the meaning and use of these identifiers.
* The 'meat' of the response are the `stuffRecords`. Each record has a series of events - `stuffEventKind` - that has been discovered. The events may be either `Created`, `Updated` or `Deleted`. Each event is uniquely identified using a `stuffEventIdentifier` UUID, and a timestamp (with the same definition as `lastModified`) of when it occurred.

#### Errors
Please note there is no trailing slash, `/`. If you do add one, eg as

    curl http://services.developer.nhs.uk/crds/registry/patient/1234567881/

You'll get the following `404 Not Found` with a result of:-

    / is not used

The server also validates the NHS Number is validly formatted. For example:-

    curl http://hcdn-services-dev1.cloudapp.net/crds/registry/patient/1234567880

We also return a `404 Not Found` with a result of:-

    Invalid NHS Number

If there are no patient details, then a `404 Not Found` is also returned but with a different message. For example, a valid (but at the time of writing unknown) NHS number of `1234567873`:-

    curl http://hcdn-services-dev1.cloudapp.net/crds/registry/patient/1234567873

Will return:-

    Unknown NHS Number

A production system might not wish to do this, and, instead, simply return the same message and code it returns for `Permission Denied`, to prevent indiscriminate 'sniffing' of the registry. In that case, the HTTP response must be completely identical.

Lastly, it's worth noting that the `--fail` switch to curl will make it return non-zero error codes for `404 Not Found` - very useful if you're automating a process using scripts.

#### Result in other Formats
If you want to get results in a format other than JSON, you can. For example, to get a response as JSON-P, suitable for use in cross-site scripting, specify the `callback` parameter:-

    curl 'http://hcdn-services-dev1.cloudapp.net/crds/registry/patient/1234567881?callback=doSomethingWith'

Which gives the response wrapped to be called by the method `doSomethingWith`, which is the value of the `callback` parameter:-

    doSomethingWith{[{"patientIdentifier":"1234567881","lastModified":1369820357217,"knownProviders":{"2dbf298f-eed9-474d-bf8b-d70f68b83417":{"providerIdentifier":"2dbf298f-eed9-474d-bf8b-d70f68b83417","knownRepositories":{"66dad8b0-72c7-4164-a8b2-27ae6b7467cf":{"repositoryIdentifier":"66dad8b0-72c7-4164-a8b2-27ae6b7467cf","stuffRecords":{"599dbd25-3c3e-4b7a-868b-37b653f394dd":{"stuffIdentifier":"599dbd25-3c3e-4b7a-868b-37b653f394dd","stuffEvents":[{"stuffEventIdentifier":"4e3ccfac-fa2e-4562-8320-b11fd7accd03","timestamp":1366365019,"stuffEventKind":"Created"}]}}}}}}}]);

The `callback` parameter is validated as being a valid JSON method identifier. Note the use of single quote marks to prevent the `bash` shell from interpreting the `?` in the URL.

To get the results in XML:-

    curl 'http://hcdn-services-dev1.cloudapp.net/crds/registry/patient/1234567881?format=xml'

Which gives:-

    <?xml version="1.0" encoding="UTF-8" standalone="yes"?><patientRecord><element><patientIdentifier>1234567881</patientIdentifier><lastModified>1369830905828</lastModified><knownProviders><map-entry key="2dbf298f-eed9-474d-bf8b-d70f68b83417"><providerIdentifier>2dbf298f-eed9-474d-bf8b-d70f68b83417</providerIdentifier><knownRepositories><map-entry key="66dad8b0-72c7-4164-a8b2-27ae6b7467cf"><repositoryIdentifier>66dad8b0-72c7-4164-a8b2-27ae6b7467cf</repositoryIdentifier><stuffRecords><map-entry key="599dbd25-3c3e-4b7a-868b-37b653f394dd"><stuffIdentifier>599dbd25-3c3e-4b7a-868b-37b653f394dd</stuffIdentifier><stuffEvents><element><stuffEventIdentifier>4e3ccfac-fa2e-4562-8320-b11fd7accd03</stuffEventIdentifier><timestamp>1366365019</timestamp><stuffEventKind>Created</stuffEventKind></element></stuffEvents></map-entry></stuffRecords></map-entry></knownRepositories></map-entry></knownProviders></element></patientRecord>

### Using `wget`

The syntax for using `wget` is similar to `curl`. For example, to get data as JSON-P as above, we substitute `wget --quiet --output-document=-` for `curl`:-

    wget --quiet --output-document=- 'http://hcdn-services-dev1.cloudapp.net/crds/registry/patient/1234567881?callback=doSomethingWith'

The output is the same.

## Using the command line client to make requests
The way you do this varies depending on what you used to install the client:-

* If you've installed the `deb` package or the tar ball, you'll have the program `hdn-crds-registry-patient` on your `PATH`. To use it, open a terminal console and type `hdn-crds-registry-patient`. It takes standard POSIX options.
* If you've installed the standalone jar file, you'll need to run commands from the from the folder you downloaded the file to. Open a terminal console and change folder to the folder it is in. Type `java -jar hdn-crds-registry-patient.jar`. It takes the same standard POSIX options as the program above. For the rest of this document, wherever you see `hdn-crds-registry-patient ...` you can substitute `java -jar hdn-crds-registry-patient.jar ...`
* If you've downloaded or forked source from github, you can use IntelliJ to run the main class. Open `source\subprojects.ipr` and run the main class `uk.nhs.hdn.dbs.request.client.HdnDbsRequestConsoleEntryPoint`. There are already some sample configurations set up for you to debug in IntelliJ. If you don't have or use IntelliJ (and really should) then you can open in Eclipse or NetBeans. You'll need to add the libraries 'annotations' (`library/annotations/VERSION/annotations.jar`) and 'jopt-simple' (`library/jopt-simple/VERSION/jopt-simple-VERSION.jar`) to the class path.

### Checking everything's OK
Before we get going, let's check that everything works as expected. Run the command `hdn-crds-registry-patient --help` (remember to substitute `java -jar hdn-crds-registry-patient.jar` if you need to). You should see a list of supported options. At the time of writing, it looks like this:-
    
    Option                                 Description                       
    ------                                 -----------                       
    --domain-name <domain name to connect  FQDN of server (default: services.
      to>                                    developer.nhs.uk)               
    --help                                 Displays help for options         
    --patient <NhsNumber>                  NHS Number of Patient             
    --port <Integer: port to connect to    Port to connect on (default: 80)  
      HTTP(S) on>                                                            
    --use-https [Boolean]                  Use HTTPS (default: true)         
    --version                              Displays version                  

If the output seems a bit compressed, it's because we're formatting for a 40 character wide screen - useful if you're running this over ssh on Android. Whilst you can't see it above, help output always produces an exit code of `1`.

Since the options are regular POSIX long options (and are named similarly to those in the GNU coding standards), we can abbreviate them. Hence `hdn-crds-registry-patient -h` and `hdn-crds-registry-patient --he` will produce the same output. The only time you can't do this is if the abbreviation would be ambiguous.

Let's try out one of those options: `--version`.

### Checking the version installed
Let's run `hdn-crds-registry-patient --version`:-

    hdn-crds-registry-patient 2013.05.29.0901-development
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

Standard GNU-like stuff. It's worth understanding the version number, in this case, `2013.05.29.0901-development`. The part before the hyphen is the timestamp of the last git check in used to build the binary - you should be able to find it using `git log`. Additionally, this should match the version of the `deb` package. The part after is the git branch the code was built from. Usually this will be either `development` or `master`.

If instead it says `unknown version` then it means you're using code you've compiled yourself or wasn't released 'officially'.

### Simple Query to find patient data
It couldn't be easier. Let's use the same NHS Number as we did above, `1234567881`:-

    hdn-crds-registry-patient --patient 1234567881

This will produce a string representation to standard out (`stdout`) of the patient record:-

    SimplePatientRecord(NhsNumber(NhsNumberExtractingCheckDigitCalculator(10), 1234567881), 1369830905828, {ProviderIdentifier(2dbf298f-eed9-474d-bf8b-d70f68b83417)=ProviderRecord(ProviderIdentifier(2dbf298f-eed9-474d-bf8b-d70f68b83417), {RepositoryIdentifier(66dad8b0-72c7-4164-a8b2-27ae6b7467cf)=RepositoryRecord(RepositoryIdentifier(66dad8b0-72c7-4164-a8b2-27ae6b7467cf), {StuffIdentifier(599dbd25-3c3e-4b7a-868b-37b653f394dd)=StuffRecord(StuffIdentifier(599dbd25-3c3e-4b7a-868b-37b653f394dd), [StuffEvent(StuffEventIdentifier(4e3ccfac-fa2e-4562-8320-b11fd7accd03), 1366365019, Created)])})})})

The exit code will be `0`. Unlike other HDN command line tools, we don't display the output as tab-separated values (TSV). This is because the data is strongly hierarchial. Instead, the client exists to show a simple way one could build tooling using our java code library to access patient data.

If unsuccessful, the program will produce a stack trace on standard error (`stderr`) and an exit code of `2`. For example,

    hdn-crds-registry-patient ----patient 1234567873

Produces:-

    uk.nhs.hdn.common.http.client.exceptions.UnacceptableResponseException: Unacceptable response because was not a successful 2xx response code, but 404
    	at uk.nhs.hdn.common.http.client.json.JsonGetHttpResponseUser.guardResponseIsValid(JsonGetHttpResponseUser.java:89)
    	at uk.nhs.hdn.common.http.client.json.JsonGetHttpResponseUser.response(JsonGetHttpResponseUser.java:61)
    	at uk.nhs.hdn.common.http.client.JavaHttpClient.receive(JavaHttpClient.java:132)
    	at uk.nhs.hdn.common.http.client.JavaHttpClient.get(JavaHttpClient.java:101)
    	at uk.nhs.hdn.common.http.client.json.JsonApiMethod.execute(JsonApiMethod.java:47)
    	at uk.nhs.hdn.crds.registry.client.ConcreteCrdsRestApi$1.execute(ConcreteCrdsRestApi.java:78)
    	at uk.nhs.hdn.crds.registry.client.ConcreteCrdsRestApi$1.execute(ConcreteCrdsRestApi.java:71)
    	at uk.nhs.hdn.crds.registry.client.patient.PatientRecordStoreConsoleEntryPoint.execute(PatientRecordStoreConsoleEntryPoint.java:98)
    	at uk.nhs.hdn.crds.registry.client.patient.PatientRecordStoreConsoleEntryPoint.execute(PatientRecordStoreConsoleEntryPoint.java:90)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:354)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:68)
    	at uk.nhs.hdn.common.commandLine.AbstractConsoleEntryPoint.execute(AbstractConsoleEntryPoint.java:62)
    	at uk.nhs.hdn.crds.registry.client.patient.PatientRecordStoreConsoleEntryPoint.main(PatientRecordStoreConsoleEntryPoint.java:51)

The exit code is `1`.




## Using the java library to make requests programmatically

The way you do this varies depending on what you used above:-

* If you've downloaded or forked source from github, you can use IntelliJ. Open `source/subprojects.ipr` and start hacking.
* If you've downloaded the jars (and source zips), create a project or add them to an existing project in your favourite IDE (if it isn't IntelliJ, then switch now).

You can either add the `hdn-crds-registry-patient.jar` as is (simple option), or, for more refinement and better integration with other HDN tools, its dependent jar files. The best way to discover theser (there's a lot of them) is to check the dependencies of the `hdn-crds-registry-patient` module in IntelliJ. You could also extract the extract META-INF/MANIFEST.MF from `hdn-crds-registry-patient.jar` and read the `Class-Path` entry (and then all its child jars' Class-Path entries).


### Simple Query to find patient data

The 'guts' of the java library's API is the class `ConcreteCrdsRestApi`. It's in the package `uk.nhs.hdn.crds.registry.client`.

A simple code snippet might look like:-

    ...
    
    final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    final NhsNumber patientNhsNumber = NhsNumber.valueOf("123456881");
    final ApiMethod<SimplePatientRecord> simplePatientRecordApiMethod = crdsRestApi.simplePatientRecord(patientNhsNumber);
    final SimplePatientRecord simplePatientRecord = simplePatientRecordApiMethod.execute();
    
    ...

The first line creates an instance of the default `CrdsRestApi`. This object is immutable and thread-safe. It can also be constructed using its constructor or a static helper method, for more control over where the REST endpoint resides. The default points to `services.developer.nhs.uk`.

The second line creates an immutable, thread-safe NHS number for a patient from a string.

The third line creates an immutable, thread-safe object for retrieving results from the endpoint.

The fourth line gets results (if successful). This method is thread-safe and side-effect free; it can be called many times to get the latest data. If it fails, it may throw one of three exceptions:-

* `UnacceptableResponseException`: This should not normally occur. It implies that the web service returned a non-200 OK response code.
* `CorruptResponseException`: The returned response was corrupt in some way. If this occurs consistently, then the web server is broken. Intermittently, it may be due to unreliable network topology.
* `CouldNotConnectHttpException`: A ronseal exception. Usually indicative of poor network conditions or that the remote server is unavailable. Being hosted on azure, pinging the server will not work to try to isolate the cause.

The result is a `SimplePatientRecord` which is equivalent to the string returned by the command line client. A patient record is a graph of data, at the leaf of which are `StuffEventRecords`, representing changes to data for the patient discovered in different systems (repositories) operated by providers (eg NHS Trusts) which are related to particular kinds of data (Stuff):-

    final NhsNumber patientIdentifier = simplePatientRecord.patientIdentifier;
    @MillisecondsSince1970 final long lastModified = simplePatientRecord.lastModified;
    final HazelcastAwareLinkedHashMap<ProviderIdentifier,ProviderRecord> knownProviders = simplePatientRecord.knownProviders;
    for (final ProviderRecord providerRecord : knownProviders.values())
    {
    	final ProviderIdentifier providerIdentifier = providerRecord.providerIdentifier;
    	final HazelcastAwareLinkedHashMap<RepositoryIdentifier,RepositoryRecord> knownRepositories = providerRecord.knownRepositories;
    	for (final RepositoryRecord repositoryRecord : knownRepositories.values())
    	{
    		final RepositoryIdentifier repositoryIdentifier = repositoryRecord.repositoryIdentifier;
    		final HazelcastAwareLinkedHashMap<StuffIdentifier,StuffRecord> stuffRecords = repositoryRecord.stuffRecords;
    		for (final StuffRecord stuffRecord : stuffRecords.values())
    		{
    			final StuffIdentifier stuffIdentifier = stuffRecord.stuffIdentifier;
    			final HazelcastAwareLinkedHashSet<StuffEvent> stuffEvents = stuffRecord.stuffEvents;
    			for (final StuffEvent stuffEvent : stuffEvents)
    			{
    				final StuffEventIdentifier stuffEventIdentifier = stuffEvent.stuffEventIdentifier;
    				@MillisecondsSince1970 final long timestamp = stuffEvent.timestamp;
    				final StuffEventKind stuffEventKind = stuffEvent.stuffEventKind;
    			}
    		}
    	}
    }

The `stuffRecords` are consistently ordered but not in any particular sort order.

Putting it all together, a simple sample class might look like:-

    package uk.nhs.hdn.crds.registry.client.patient;
    
    import uk.nhs.hdn.common.MillisecondsSince1970;
    import uk.nhs.hdn.common.hazelcast.collections.HazelcastAwareLinkedHashMap;
    import uk.nhs.hdn.common.hazelcast.collections.HazelcastAwareLinkedHashSet;
    import uk.nhs.hdn.common.http.client.ApiMethod;
    import uk.nhs.hdn.common.http.client.exceptions.CorruptResponseException;
    import uk.nhs.hdn.common.http.client.exceptions.CouldNotConnectHttpException;
    import uk.nhs.hdn.common.http.client.exceptions.UnacceptableResponseException;
    import uk.nhs.hdn.crds.registry.client.ConcreteCrdsRestApi;
    import uk.nhs.hdn.crds.registry.client.CrdsRestApi;
    import uk.nhs.hdn.crds.registry.domain.*;
    import uk.nhs.hdn.crds.registry.domain.identifiers.ProviderIdentifier;
    import uk.nhs.hdn.crds.registry.domain.identifiers.RepositoryIdentifier;
    import uk.nhs.hdn.crds.registry.domain.identifiers.StuffEventIdentifier;
    import uk.nhs.hdn.crds.registry.domain.identifiers.StuffIdentifier;
    import uk.nhs.hdn.number.NhsNumber;
    
    public class Example1
    {
    	public void example() throws UnacceptableResponseException, CouldNotConnectHttpException, CorruptResponseException
    	{
    		final CrdsRestApi crdsRestApi = ConcreteCrdsRestApi.DefaulConcreteCrdsRestApi;
    
    		final NhsNumber patientNhsNumber = NhsNumber.valueOf("123456881");
    		final ApiMethod<SimplePatientRecord> simplePatientRecordApiMethod = crdsRestApi.simplePatientRecord(patientNhsNumber);
    		final SimplePatientRecord simplePatientRecord = simplePatientRecordApiMethod.execute();
    
    		final NhsNumber patientIdentifier = simplePatientRecord.patientIdentifier;
    		@MillisecondsSince1970 final long lastModified = simplePatientRecord.lastModified;
    		final HazelcastAwareLinkedHashMap<ProviderIdentifier,ProviderRecord> knownProviders = simplePatientRecord.knownProviders;
    		for (final ProviderRecord providerRecord : knownProviders.values())
    		{
    			final ProviderIdentifier providerIdentifier = providerRecord.providerIdentifier;
    			final HazelcastAwareLinkedHashMap<RepositoryIdentifier,RepositoryRecord> knownRepositories = providerRecord.knownRepositories;
    			for (final RepositoryRecord repositoryRecord : knownRepositories.values())
    			{
    				final RepositoryIdentifier repositoryIdentifier = repositoryRecord.repositoryIdentifier;
    				final HazelcastAwareLinkedHashMap<StuffIdentifier,StuffRecord> stuffRecords = repositoryRecord.stuffRecords;
    				for (final StuffRecord stuffRecord : stuffRecords.values())
    				{
    					final StuffIdentifier stuffIdentifier = stuffRecord.stuffIdentifier;
    					final HazelcastAwareLinkedHashSet<StuffEvent> stuffEvents = stuffRecord.stuffEvents;
    					for (final StuffEvent stuffEvent : stuffEvents)
    					{
    						final StuffEventIdentifier stuffEventIdentifier = stuffEvent.stuffEventIdentifier;
    						@MillisecondsSince1970 final long timestamp = stuffEvent.timestamp;
    						final StuffEventKind stuffEventKind = stuffEvent.stuffEventKind;
    					}
    				}
    			}
    		}
    	}
    }


To see it in code, look at the class `uk.nhs.hdn.crds.registry.client.patient.Example1`.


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
1. Install the GS1 client. Type `apt-get --auto-remove --no-install-recommends --purge --yes install hdn-crds-registry-patient` and press enter.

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
Which tar ball you download and decompress depends on whether you have XZ Utils, bzip2 or gzip (or nothing at all). They all produce the same installation, but can reduce the size of the download substantially. The tar balls include a version number. You'll need to know the version number of the tar ball you wish to download. The tar balls are named `hdn-crds-registry-patient_VERSION_all.tarEXT`, where `EXT` is either `xz`, `bz2`, `gz` or `` (blank). `EXT` identifiers the way the tar ball has been compressed. In the instructions below, `VERSION` refers to the version of the tar ball you are downloading. Versions are based on time stamps. If you're not sure which one you want, the latest one is always stable. Browse to [http://services.developer.nhs.uk/repositories/hdn/tarballs/](http://services.developer.nhs.uk/repositories/hdn/tarballs/) to see the possibilities.

#### If you have XZ Utils installed (it is present on all newer Linux distros)
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-crds-registry-patient_VERSION_all.tar.xz >hdn-crds-registry-patient_VERSION_all.tar.xz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --xz --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-patient_VERSION_all.tar.xz --directory /`.
1. Type `rm hdn-crds-registry-patient_VERSION_all.tar.xz`.

#### If you have bzip2 installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-crds-registry-patient_VERSION_all.tar.bz2 >hdn-crds-registry-patient_VERSION_all.tar.bz2` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --bzip2 --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-patient_VERSION_all.tar.bz2 --directory /`.
1. Type `rm hdn-crds-registry-patient_VERSION_all.tar.bz2`.

#### If you have gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl -fsSkL http://services.developer.nhs.uk/repositories/hdn/tarballs/hdn-crds-registry-patient_VERSION_all.tar.gz >hdn-crds-registry-patient_VERSION_all.tar.gz` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --gzip --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-patient_VERSION_all.tar.gz --directory /`.
1. Type `rm hdn-crds-registry-patient_VERSION_all.tar.gz`.

#### If you don't have XZ Utils, Bzip2 or Gzip installed
1. Open a terminal console (command prompt or command line) or ssh onto your chosen computer.
1. Type `curl --compressed -fsSkL http://services.developer.nhs.uk/repositories/hdn/precise/main/hdn-crds-registry-patient_VERSION_all.tar >hdn-crds-registry-patient_VERSION_all.tar` where `VERSION` is substituted as above.
1. Type `sudo tar --extract --numeric-owner --preserve --same-owner --no-overwrite-dir --verbose --file hdn-crds-registry-patient_VERSION_all.tar --directory /`.
1. Type `rm hdn-crds-registry-patient_VERSION_all.tar`.

## Using the standalone jars
The jars are listed under a version number (`VERSION` below). You'll need to know the version number of the jar you wish to download. Browse to [http://services.developer.nhs.uk/repositories/hdn/jars/](http://services.developer.nhs.uk/repositories/hdn/jars/) to see the possibilities. The jar you'll need is called `hdn-crds-registry-patient.jar`.

This jar is _standalone_. This means that it:-

* has a manifest so you can run as just `java -jar FILE_NAME.jar`
* includes all dependent jars, including third party dependencies.

Once you have downloaded the _standalone_ jar file you want, you can run it:-

    java -jar hdn-crds-registry-patient.jar

If for some reason, you don't want the embedded dependencies, you can download them without as `hdn-crds-registry-patient-without-third-party-dependencies.jar`.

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
