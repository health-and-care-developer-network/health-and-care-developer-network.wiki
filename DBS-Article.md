# Background to the Demographics Batch Service
The Demographics Batch Service (DBS) allows NHS staff and systems to verify or find a patient's NHS number
. It doesn't let you discover anything confidential, such as medical history, care records or hospital visits. DBS itself is quite flexible in the way it can be used (queried). In general use, though, there are four very common queries that are used:-

_?Should we make this a definition list?_
* Cross Check 1: Verifies that a patient's NHS number is correct, given a known date of birth.
* Cross Check 2: Verifies that a patient's NHS number is correct, given uncertain date of birth and name details.
* Standard Search (also known as a Trace): Finds all possible NHS numbers for a patient given name, post code, date of birth and gender details.
* Advanced Search: Similar to a Standard Search, but it allows the use of more discriminating criteria.

# Using the Demographics Batch Service
Being an older NHS service, the DBS has a complex data format and slightly odd usage. In essence, a program creates a request file, populated with details appropriate to the query being used, and then sends this to a central service. The sending uses a 'drop box' and polling. The results are then sent back as a file using the same technique, and the client can pick them up. There is a lot more operational complexity than that described.

To make it easier to query DBS, both from the command line and from Java, we've written some code, open source, which you can use to create the request files and read the response files. To make things as easy as possible, we've also written some wrappers for POSIX and Debian/Ubuntu. Your choices, in order of decresingly convenience, are:-

* Debian/Ubuntu `deb` packages, hosted in our `apt` repository at `http://services.developer.nhs.uk/repositories/apt/hdn`
* A tar ball, which contains a complete Linux FHS to untar over your root `/`. These should work on any POSIX system, including Mac OS X and Cygwin, provided tar is GNU tar and not BSD tar (on Mac OS X, the default is BSD tar; you should install gnutar using the excellent homebrew package manager).
* A standalone java jar, with all dependencies included, suitable for execution or as a library
* Source code

# Installing the tools

## Using the `apt` repository
This is the preferred way, as it minimises the effort to use any of the other HDN provided code libraries. There are two steps:-

* Configure your system to use the `apt` repository
* Install the packages

### Configuring your system to use our `apt` repository
_If you've configured your system to use the `apt` repository before you can skip this step_



# Creating Request files for DBS

## Installing the tools

### Installing the Debian/Ubuntu `deb` package
_TODO: Follow the steps in the Deploying HTTP steps_

Adding our repository to your Debian/Ubuntu installation
The debian packages are developed on Ubuntu 12.04 LTS (Precise Pangolin), but should work on all recent Ubuntu and Debian derivatives. Their major dependency is `openjdk-7-jdk`.

BLAH, similar to deploying instructions

Forking the Code
It's very hard to write superb libraries for others to use 'in a vacuum'. The very best libraries are always extracted from real, working systems. (To some extent, this explains the exceedingly poor design of many java-supplied packages, such as collections, and the excellent third-party replacements (eg from Google)). A good counter to this is to see code as suitable to be forked, changed and shared for your projects. This is what we want with the HDN code. Without your efforts, and changes for your environments, we can't improve things. 

One can see the impact of the vacuum in this code. In many places, the Java code exposes fields as public final values. There are types which do no more than wrap strings. For those brought up used to 'bean-style' java programming, this might seem odd. However, it makes it far easier for you to find the place for your functionality, and add it. We can't encapsulate properties and provide behaviours as methods as we don't know your use cases - but we don't want to commit to an anaemic domain full of getters and setters that do nothing but add noise. Indeed, we don't want setters - we want you to use immutability, and constructor injection. Treat the arrays as immutable, and the collections, and it becomes simple to work with.