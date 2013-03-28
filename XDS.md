#The Challenge: Set-up a usable, real XDS repository

Hey-hum. How hard can this be? XDS is an open standard, and I was sure the open source community would have responded to the challenge. There are lots of guys out there how want to make a name for themselves. What better way than to get on the coat tails of a new standard, write the first implementation and get bought out for millions? Even compatriots of mine have done that. Or may be there's the open source classic, a health care organisation or charitably founded hospital, say Sacred Heat and Hope Hospital, built an implementation to share with the world.

So, firstly, off to google to understand more about the standards involved.

##First Stop: IHE
XDS is one of the IHE profiles. For those not in the know, IHE is an international body trying to take other open standards and apply them to healthcare. Seems simple enough. I've worked on organisations like that - we publish a profile to maximise interop, or how one maps GIS data to message topics.

IHE, on the other hand, rapidly descends into a complexity all of its own. Committees, sub-standards, bodies, the whole lot. Every standard under the sun is pulled in to do things. For a not-for-profit, there's a lot of time and money being used. Eventually, I get a grasp on some it and decide to look into the underlying standards and their state of implementation. Should give some insight into how people might build XDS solutions. The biggest one to check out is ebXML.

##Second Stop: ebXML
Ok, let's start looking at ebXML. Turns out to be a suite of standards published by none other than OASIS, an organisation I myself belong to (I Co-Chair the OASIS MQTT TC). Little bells tinkle a gentle warning. OASIS standards are often a little overblown with the real meat in the 'extensions' - it is a favourite of IBM and Microsoft, after all. There are quite a lot of publications and a lot of versions. XDS makes use of just about all of them. Lets take a look. I'll start with the messaging stuff. After all, MQs are in my blood - I've designed and written two in my career.

Oh boy. These guys really don't know what a MQ is. They've taken reams of XML, invented their own MQ jargon and stuck it all ontop of what? HTTP? For an asynchronous transport? That means callbacks are going to be used with long polling. Nah-nah - that doesn't scale well and is a nightmare to maintain. Clients end up operating as servers.

Ok, onto ebXML's registry's and repositories. Gosh, hard going. This is the sort of problem everyone was rushing to solve in the early 2000s with technology like Apache Xindice. Oh, wait, ebXML dates from then.  So what's the state of play in the Java world? Always a good barometer for standard popularity.


##Third stop: Java ebXML
Googling made it clear that Java supported the JAXR API. Never heard of it, and I've done a lot of Java. It's yet another of the old Sun SPI-style plugin but with our own reference implementation APIs. Great. Let's take a deeper look on the new Oracle pages. Ok, seems it supports ebXML 2.0. Let's cross-reference that with ebXML... Oh, no, they're onto 4.0. When was this last updated? Seems to date from about 2007. Let's dig deeper on the Oracle web site. Oh, I can't. The links are broken. Ok, back to Google.

Googling again reveals just one extant implementation freebXML. Only it seems to have gone dormant in about 2007. This is not encouraging. Let's see what we can find for XDS.


##Fourth Stop: Eclipse
Googling shows that Eclipse has a few XDS-like projects with several TLAs: ODF, OHT and OHT. Going through the forums and the like, I find that they're all dead projects. Seems the code went from one to another and then to an organisation called OHT. So who wrote the code here? Who was active on the forums. Ah, I see. IBM. Not much of a surprise here. Eclipse's Junta has always made a good proxy organisation for them. I wonder why they moved it? Something political. Must be.


##Fifth Stop: OHT
The OHT stands for Open Health Tools, a not-for-profit, that seems dedicated to implementing IHE Profiles. A quick scan of the projects shows a 'Charter Project' implementing XDS. Goody. Checking up shows a Charter Project is one of their flagships with a lot of good stuff about IP, licenses, supportability, etc. Let's get a copy. Hmm. Slightly complex check out, looks like a form of collabnet. Still, there's a recent-ish download. No there's 4 downloads. Right. Which one do I want. Nothing anywhere states anything. Oh well, likes take them all.

What? 160Mb of downloads? What is this thing? Let's unzip. Right, looks like a Java war with WTF? What's an AAR? Or a MAR? Let's take a look... oh, it's a zip containing... more zips. OK, this looks like massive over-engineering. Not surprising really for a standard built on top of WS-DeathStar. Let's find some running instructions.

"This Product has only been tested in Tomcat"
Ok, install Tomcat. Drop war and sub folders in webapps. Drop conf in conf as directed. Start. Doesn't work. Check logs. WTF? 'Can not find file in /usr/bin/C:\Projects\prahant\". I'm running on a Mac. Further log grepping reveals similar nonsense. Even "Found 14 files in /" and 'comment by Guy: Loading". OK, let's hack up a symlink. Nope - the app wipes out those folders on start. Blast. Finally discover a system property to set. OK, start tomcat with system property. Can't load dependant files - turns out file resolution is not relative to the conf file or the conf folder. Fix.

Now, how the heck do we deploy software that requires a system property, when it uses a container technology that has other apps. We don't want to start having patched tomcat installs. Ah, there's a solution. Use jetty, and drop a piece of XML into its conf folders on installation that sets said system property. OK, so we can now package this beast and deploy and undeploy reliably.

Next up, how do we talk to it? Oh there's a client. Let's code that up. Oh my giddy aunt? What a disaster of an API. Reams of anaemic domain non-logic with getters and setters. No validation of combinations. Intermediate invalid object states can be created. Great Scot. More 90s Java bean like nonsense. and the documents are passed as strings. What sort? base64. Ok. But then there's an argument between XDS devs debating whether they should line break at 80 characters. Worrying. These guys are amateurs. Some programmers really should work for the council. Filling empty bins with rubbish. It'll seem so logical to them.

OK, so let's get this baby talking to the server. Where do I supply the URL? Nope. Ok, host name or port? Nope. What? There isn't a method? Oh wait. I set a system property to some conf files, which must be the same ones as one the server?!? Ok. Where's the URL? It's not. It's hardcoded to some IBM test servers. Now hang on, what is this thing? Yep, that's what it is. An IBM toolkit to bring the suckers in. That's open sourced to satisfy some contract arrangement or another, but is really proprietary.

Let's google again.

##Sixth Stop: NIST
The NIST have an online server! And clients! Oh good. Let's download them and take a look. Now how does this client work... Eh? It's just a test script runner. OK, where's their server - maybe I can get hold of another client. It's online, there's a web gui, I can download the web gui, ok looking good, looking good. Nope. Unusuable. Broken. Weird. Seems to have been setup for some connect-a-thons, nothing more. And the web pages are over three sites. Weird. Mind you, there's a look to Sourceforge for their downloads.

Lots of downloads. Seems to be 4 different projects from 2007, worked on for a while, then abandoned. No installation instructions. Ok, we'll have to move on. Let's search Sourceforge for 'XDS'

##Seventh Stop: HIEOS
Sensible website and wiki. Install instructions. Let's crack on.

What the? It needs a J2EE container, relational database, JNDI and a message queue? OK, we can get those. There's SQL install scripts. Let's run them. Oh, no, I can't. There's some set up stuff missing. But there are instructions - but for a GUI tool?!? Why can't they script their install? I'm instantly suspicious. Developers shouldn't be using GUI tools for release.

This is just the start. There are lots of install instructions. A review of the design shows that it won't scale. And my work shows that it is almost impossible to script and package so that it'll just work, without weeks of effort. Not a good sign.

Move on. 

#Eighth Stop: OpenXDs
Bizarrely, I end up back on the OHT site. There's a non-Charter project called OpenXDS. Downloads and runs as a single jar. Good. Easy to deploy. Is a bout 40Mb, because XDS needs just about every java jar written. Now, let's try and generate a client from WSDL. OK, which WSDL? In fact, which endpoint? Why is it listening on about 5 ports, none of which I can configure? And seems to be IPv4 only?

At this point, I search again for a client.

##Last Stop
I give up. I can't find a client. I can't generate one. I can't get my head round what's needed. And that's a poor sign. The idea of XDS is so simple. In fact, two of us could implement a prototype it without all the protocol garbage in a matter of weeks. And have it scale better than any of the above solutions. So how would I do it?

##How I'd do it
Storage is an implicitly distributable large scale file store. Say Amazon S3. Or A distributed NFS. Meta data is stored next to each file. Indexing in an incremental task, perhaps on top of Lucerne. Files are added and changed either synchronously over REST, or using a message queue with the open AMQP protocol. Security uses file meta data and integrates with existing NHS services, perhaps using SAML tokens or OPENID.

This problem isn't hard - but XDS makes it very hard, very clumsy and almost impossible to scale. No wonder there aren't effective open source solutions. It's a problem created by consultancies to sell a solution.
