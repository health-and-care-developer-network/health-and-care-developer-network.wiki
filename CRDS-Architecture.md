# Why do we need CRDS?

Probably the greatest challenge facing the paperless use of NHS patient data today is finding it! Many solutions have been proposed internally, and entire international "expert groups" have proposed theoretical solutions. All of these ultimately have failed, because they start from the wrong premise: the exercise of control. Major IT projects that attempt to integrate disparate systems and share data are like Communist five-year plans: bureaucratic, detail-driven and unrealistic of the world.

In particular, in the area of health, a very significant focus is placed on modelling data down to the very last atom. Why? Personally, I believe it's an example of Parkinson's infamous law: everyone, regardless of the paucity of their technical nous, can argue about structuring a patient's address details. Those with years of suffering prefer to be distant from the action. And its where the action is, where plans change on contact with the enemy, that solutions needed to be forged.

So, CRDS, is different. It's an attempt to implement what would be needed in a real system to find NHS patient data, based on principles derived from trench experience:-

* The range of data is complex and can never be fully understood;
* Incompleteness, inexactitude and failures are inevitable, so deal with them;
* One ring can not rule them: we can not enforce change
* Many different systems, technologies and organisations will come and go
* Change is hard for organisations, and its costs perceived to be high, so needs to fit in with their time scales and be as slight as possible
* Working software over international standards, particularly for data representation

Consequently, CRDS is designed to use the absolute minimum of metadata (the data that describes what's known about, eg the kinds of systems) and to be passive. Fundamentally, it's designed like a multimeter - you hook it onto the circuit, and listen. Of course, a bit of soldering (change) is going to be needed to the wire sometimes, but it should be the bare minimum. Over time it builds a picture of what's known about a patient, and where.

For the more technically minded, CRDS is an example of the 'Registry-Repository' architectural pattern

## An Overview

### So what do we listen for?

The rites of passage of patient data: _Created_, _Updated_ and _Deleted_. We call these 'events'. An event will pertain to a particular patient, in a particular system, in a particular organisation (such as a trust, or a national service) and will affect a category of data - perhaps blood pressure readings, or and end-of-life care record. To be consistent, we use a particular taxonomy:-

* A _provider_ is an organisation such as a trust, that manages one or more _repositories_
* A _repository_ is a system, or perhaps a sub-system, database or the like, that contains patient data
* _Stuff_, a particular type of patient data, such as blood pressure readings in a _repository_.
* An _event kind_, which is either _Created_, _Updated_ or _Deleted_.
* A _stuff event_, which is a combination of all the above that happens at a particular point in time.
* A _timestamp_, which is a precise date and time that a _stuff event_ happened.

The same type of _Stuff_ might be stored in different _providers_ in different _repositories_. For instance, patient admissions in different hospital trusts. A _stuff event_ might be the creation of a patient admission record on a particular date in a particular hospital trust.

### So what does it look like?

A picture tells a thousand words. Does a short clip tell more?

<< INSERT MOVIE HERE >>

There are four important things going on here:-

1. New data is recorded when Created, wherever that is
1. Changed data is recorded when Updated, wherever that is
1. Removed data is recorded when Deleted, wherever that is
1. Patient data is queried using REST

### What do we own, and what do they own?

The registry and the queues belong to 'us'. The repositories are the responsibility of the providers. We also own the format of the messages on the wire, and the REST interface.

### How do we identify data?
Good identifiers (sometimes known as 'keys') are essential to finding data. The NHS Number is an excellent example. The very best are unique. Enforcing uniqueness can be hard, though, in a big, distributed system because it requires central control. So, we decided to use identifiers that can be unique but assigned locally without any oversight. They're known as UUIDs (Universally Unique Identifiers). In essence, an UUID is random number so large that the chance of collision is infinitesimally small. If the national lottery used them, then no one would win. Ever. For the life of the solar system. Many times over. (Footnote for pedants: strictly speaking, not all types of UUID have this property - we use the Type 4 variety, which do. And Type 4 ones _must_ be generated using a cryptographically secure random number generator to meet this criterion).


## The implementation
We've implemented a registry, including the databases, REST interfaces and the communicating queues. We've also designed two examples of the 'soldering' required for typical database repositories that might be used by trusts.

Most communication is asynchronous, notionally using AMQP (although the current implementation has used Hazelcast, a proprietary solution to get us going) and the stormmq broker; any AMQP 1.0 broker would be appropriate (versions of AMQP prior to 1.0 are NOT appropriate for future development).

### The messages
The messages are nothing more than meta-data, with a CSV payload. The use of meta-data headers (in AMQP speak, message-properties), allows for highly efficient routing, filtering and subscription. The current broker used is Hazelcast, and experiments where made with stormmq.

### The Registry
The registry consists of three pieces:-

* A distributed, NoSQL database of patient records (the patient record store)
* An in-memory 'database' of metadata as java objects
* A REST server

#### NoSQL Database
For this example, the Hazelcast product was used. In particular, the data store was chosen as a distributed, concurrent hash map (ie a map where shards are distributed to multiple nodes using a hash ring or clock hash). This is a design that makes it trivial to model the problem of concurrent change. It also allows the database to be abstracted (stubbed out) for effective unit and system testing of scenarios. It accurately represents the likely production scenario, where no one node is going to 'own' all the data, and some scale can be achieved by horizontal scale-out. A quick estimate suggests that four high-end Dell R815s could supply the entire country - at a cost of purchase of about £60,000. No need for the insanely expensive HP Superdomes of the past.

The database uses an innovative algorithm for non-blocking, unsynchronised updates to the map based on CAS operations.

A good learning point is that such databases work best when their data structures can be modelled directly as java (or any other advanced VM) objects.

#### Metadata
Loaded from flat files (TSV), and reloaded using a file watcher. Trivial to re-deploy and change, and completely apt for production.

Should a message arrive with unrecognised metadata keys, it is still added. In a large, not centrally controlled system, race conditions often occur and data may not have complete integrity. (In this example, metadata changes might have been delayed). A production design should simply raise an alert for an administrator to investigate.

#### REST Server
This uses HDN's efficient JSON (and XML) serialisation framework, REST framework (based ontop of Sun's HTTP server) and a thread-aware front-end cache. It will scale to the 1,000s of connections; beyond that, a different HTTP server technology might be needed (perhaps SprayCan).

Currently, both metadata and patient data is served using the same infrastructure. A production design should consider splitting it into two processes: one for metadata, and one for patient data. The former could then be hosted on separate infrastructure to avoid congestion during times of high load.

### Soldering: Example Repositories
It's essential that any integration has an absolute minimum of interference with existing systems. We demonstrate two possible examples of how this can be done.

#### Linux-based database using Postgresql
Postgresql is a typical open source database system in widespread use, and, increasingly, in COTS (off-the-shelf) software. Our example, `crds-repository-example`:-

* Installs a typical Postgresql database
* Modelling the back-end of a patient administration system
* Demonstrate that no table, stored procedure or trigger changes are required

We use Postgresql's native notifications feature, which inform a consumer when data has been changed. We listen for these changes using a Java-based daemon (using Postgresql's JDBC extensions), and route them as simple messages to a queue.

To install the example, simply install the `crds-repository-example` package from our repository. It'll start up all by itself. Then, using a database tool of your choice, eg `psql`, simply add data to the one and only table, `patients` - and see it appear later as events in the registry. The normal credentials are:-

* database: `postgres`
* user: `postgres`
* password: `postgres`

#### Windows-based database using SQL Server
SQL Server is a popular database inside the NHS, despite its high TCO, Windows Server dependencies and poor support of non-Microsoft languages (if you're going to argue with this, than either you don't know your arse from your elbow or you're a naive fool. Please resign from making important IT decisions).

SQL server requires more intrusive changes to be integrated (no real surprise there, then) but fortunately, then can be kept to a minimum. Our example installs database triggers and keeps an additional table of changed data records. These are flushed occasionally by a Java daemon using MS' JDBC driver. MS don't supply java features to access SQL Server's notifications. This design is brittle, and the chances of data loss non-trivial. An alternative would be the use of bespoke, in-database .NET application.

Regardless of the increase in difficulty (and so slightly greater cost) in adapting SQL server, it is quite possible to do so.

To install the example, untar the tar ball `crds-repository-example-windows` from our repository. Make sure you've got a local copy of SQL Server / SQL Server Express installed (with the `sa` account enable with SQL server logins and with a password of `password`). Then run the jar file `crds-repository-example-windows-application.jar`:-

    java -jar crds-repository-example-windows-application.jar

This will automatically create the database and start listening for data changes. Using SQL Server Administrator Tools, add data to the `patients` table. After a period of time, events will appear in the registry.

The normal credentials are:-

* Database: `crds`
* User: `sa`
* Password: `password`

## Extending the Design

### Routing
Whilst it's not implemented in this design, a production roll-out would require legal and practical separation of the providers from the registry. This is so one can gracefully handle downtime, outages, upgrades and legal separation of concerns (eg data privacy) with minimal impact. The way to do this is for providers to use a local queue which routes (forwards) messages to the central queue: the current design simply sends everything directly to the central queue. Should a need arise for a change in data structures, security rules or the like, then it would be simple to introduce here using a 'pipes and filters' architecture entirely under the provider's control. Such a design can scale almost infinitely to deal with the realities of integration (eg the need for horizontal partitioning because of the vast amount of data being transferred). Note that we see scaling as not just 'pick a product and use it' but as 'change the physical facts of the ground as usage changes'. One can predict, one can model, but one can never be very certain. Messaging designs, more than anything else, are scaled best by being measured heuristically.

### Dead Letter Queues: _"Dead men tell no tales"._
How do you deal with the inevitable bad messages? The classic answer is the dead letter queue. But they don't work in practice. Entire systems have failed because messages that the recipient can't handle are put in a dead letter queue. It fills up over time, and, in extremis, bloats with decay so badly it kills the entire system. Why? Simply, the owner of the dead letter queue - the infrastructure, knows nothing of how to deal with its contents. The recipient knows a bit more - the message is bad - but might not be able to inform the sender in detail. Consequently, the problem's hidden. The right way to deal with such problems is the same way Toyota deal with faulty cars: stop the assembly line. In other words, shutdown until the problem's fixed. It might seem anathema to English managerial thinking, but it might not be the first time that's been the case. After all, there's no longer Rover...

Even better, is to use a gatekeeper to shift the blame back to the sender. If one uses the routing approach above, then the central queue, the recipient of the routed messages, can simply say 'No' - and reject it. It then becomes the responsibility of the sender - the provider - who's best placed to put their house in order. Of course, a lazy provider might simply not want to - but stream event processing (see below) could be used to find, erm, repeat offenders...

### Subscriptions
The current design uses a simple queue. A queue is a first-in, first-out construct. Their can be only one consumer of the messages in it. However, with a small twist, we can provide a sophisticated opportunity to 'plug-in' providers interested in data changes. This enables are sorts of scenarios to be handled. Some 'big-ticket' examples are in the sections below, but some appetite whetters are:-

* Notifications, without the bloat, complexity and naivety of ITK;
* Allowing a GP to receive news about a patient in their care, no matter where they go and what happens;
* Enabling blood pressure readings to be discovered, whether done in an ambulance, a GP's surgery or even via tele-health at home;
* Bringing together all of a patients records even within a trust;
* Making it trivial for a patient to discover who has their care records;
* Correlating changes and trends;
* Understanding the size, scale and scope of patient data, and how it changes, by the minute;
* Correlating 'bursts' of data change to identify patients at risk and likely to be re-admitted

All these scenarios can be handled using subscriptions. Instead of first-in, first-out, we have first-in to many-out. The registry becomes just one of the many - a subscriber.

So how do we subscribe? When we publish our messages, we ensure that they have the main identifiers as meta-data headers - application-properties in AMQP-speak. In current NHS systems, these are placed in inside the payload, wrongly, - in our solution, we prominently put them on the envelope.

Each key can be thought of as a separate axis - giving rise to the concept of a tuplespace (the keys form a tuple). However, unlikely a classic tuplespace, there's the equivalent of a queue at every point, giving what I call a queued tuplespace - a powerful design capable of serving many, many needs. And trivial to implement with modern technology.

### Stream Event Processing
Imagine that we want to rapidly respond to a pattern of deaths related to discharges from A&E within 24 hours (or less dramatically, ambulance call outs). We could load up all our data in a big data warehouse every three months, and 'hunt' for patterns. But it's far more effective, and response, to hunt for patterns in the _stream_ of messages as they pass through the queue. This is known as 'stream event processing'. A near analog is the way a bass boost filter works on a hi-fi. It records the frequency and amplitude of the music passing through it over a small amount of time. If the pattern matches, then it changes the signal. A stream event processor looks for a particular sequence of events, separated by or within a certain window of time (known as a 'sliding window').

With clever design, it is also possible to capture the stream of events and then replay it 'as it was at the time' - a very powerful way of training and testing new hunters. This is exactly the way the stock markets are played by automated trading bots. Capturing the stream involves nothing more than adding a subscriber to the design above. One could even get cute, and introduce random 'jitter' into the replay, to test sensitivity to real world delays and edge cases...

### Stuff Detail
To provide for the subscriptions above, a little more data is needed. For instance, imagine a party interested in the following events:-

* A patient being fitted with a breast implant of a type known to be defective and subject to recall;
* A mental health trust monitoring for self-harm admissions to A&E at a different trust

Both of these scenarios work best if the subscription to _stuff events_ can be tailored.

In the first case, we can't stop the failure originally, as we're a reactive system (we listen as a recent historian). But we can prevent its spread - perhaps with an immediate stiff phone call to the hospital concerned to fix their inventory ASAP. In this case, _stuff_ is likely to be nothing more than 'operation' or perhaps 'breast implant'. It's impossible to discriminate from the information which manufacturer was involved (it would be desirable, but unrealistic, to think we could be more detailed - the greater the desired detail, the closer the asymptote of time approaches infinity). But without it, we'd drown in data and not find the problem. So, there's an argument to be had for an optional 'stuff value' - a free form piece of information whose meaning is in the context of the 'stuff'. In this case, a device manufacturer. Inevitably, there would be arguments and disagreements about what was the 'most important' piece of data to put here. It might even change over time. But that shouldn't matter - we should let the value evolve and change, and deal with the reality that it's missing or uncertain or poorly understood or subject to change.

In the second case, it's not enough to know about admissions to a hospital trust. We want to know to which ward, department or area they want. Was it A&E, or was it for planned surgery? We care about the first, but not the second. We can't know it was self-harm in A&E or excision of a pilonidal sinus - that would be a detail too far - but it does allow us to substantially reduce the volume of data. Of course, once we know about the list of patients, there's nothing to stop us making a direct, automated link to the trust concerned and querying their data with whatever protocol they use. Those will vary enormously - and may not even be possible - but that's then a problem that can be solved by one system, locally, rather than requiring a complex, national, all or nothing solution.

### Security
So, what of security? It's a big area, and there's no simple way we can address all the possibilities here. But some things stand out:-

* Dealing with 'sniffing' for data
* How one could limit patient data release
* Psuedonymisation

#### 'Sniffing' for data
Currently, the REST API returns a '404 Not Found' if no data is held for a patient. This allows an attacker to differentiate between known and unknown patients, and so build up a profile of NHS Numbers that are valid. A simple defence in a production system would be to ensure that instead a 'Permission Denied' is returned, with a network packet _identical_ to that for a permission failure, even with a time lag to simulate the look up of patient access credentials that would have occurred for the latter.

#### Limiting Patient Data Release
Obviously, no one wants their sexual health records released to all and sundry. There are a number of simple things that any production system should do that are trivial to implement with this design:-

* Have some data that simply isn't in scope for sharing (eg HIV tests). A gatekeeper at each provider could, using a pipes and filters architecture and a bunch of business rules, enforce such a decision
* Use Client authenticated TLS 1.2 with HTTP Basic Auth (ie HTTPS) to identify users, using the existing NHS smart cards
* Have a third-party service that, given an user credential and a NHS patient number (and optionally a set of stuff identifiers) can categorically say 'Yes' or 'No'. Such a service need be no more than a REST web service.
* Disallow iteration of all patient identifiers, and similar things
* Encrypt data to disk, perhaps per record, and so on

#### Psuedonymisation
Interestingly, the CRDS system makes an excellent place to implement psuedonymisation schemes and rules, as it is an authoritative source of most of the key identifiers that need to be protected.

## Inevitable Controversy: The 'perversion' of working software over international standards, particularly for data representation
In my experience, when an organisation embarks on a massive integration of many systems, it often starts by tying itself in knots defining the format of data on the wire, and the endpoints that will use it. Inevitably, a big, complex international standard set is picked - often one that itself is 'for that industry sector' by an industry 'body of experts'. Such a standard often simply combines many other complex standards. A lot of focus is made detailing the exact structure of either bit of data. Parkinson's law, all over again.

Instead, integration should focus on what's to be achieved. Pick simple protocols and simple, minimal data formats that are widely used. Let the users of the interactions drive the formats and protocols - not the other way around. Even use agile development and architecture to refine them. This is a perversion of classical architectural approaches, but it results in simple, just fit-for-purpose and no more technology that can be easily tested - and hence easily deployed. Such easiness gives high cost effectiveness.

It should be accepted that integration requires two, competing approaches to communication (transport of data): synchronous and asynchronous. Some data is best flowed over one, some the other. The idea that data can flow over both agnostically, is just bullshit. Then, one should simply pick those that are widely used or designed for many scenarios and aren't proprietary. In today's world, that means:-

* REST (HTTP) for synchronous communication
* AMQP (Message Queueing) for asynchronous communication

So what of those simple minimal data formats? My argument is that they are not only text-based, but genuinely human readable and widely used: so either JSON, or YAML, or TSV/CSV. XML's well out, because its structure and verbosity reduces not only its readability, but the ease with which its organisation data fits naturally with those of the users: computer programs, that model as objects and arrays and lists. Anyone processing namespaced, XSD'd XML with Perl will know exactly what's going on here. If the data packet's above a few kb, it's nearly almost carrying too much data. And essential information for routing - keys and the like - should not be hidden inside the payload (so SOAP's out). Put them in headers or URLs where they can be seen and used. Anyone claiming XML message routing is effective is either a naive fool with not enough implementation experience or a bold liar.
