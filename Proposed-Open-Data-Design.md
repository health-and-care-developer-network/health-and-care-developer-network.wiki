# Logical Stack components

## Triplestore
The choice of triplestore is [4store](http://4store.org/). This is available as Ubuntu package, in the Ubuntu package manager, that runs on the 64-bit Windows Azure Linux VM. The tooling is straight forward and works without difficulty with curl. The store itself is designed to work with graph data - it is not a relational database wrapper. The store is also capable of being used in a cluster based on distributed hashing, although since it uses Multicast-DNS for this, some sort of ipsec / VPN would be required.

Data is trivially imported using HTTP ([a one-line curl put](http://4store.org/trac/wiki/SparqlServer#ReplacedatawithPUT)) or command line tools (seem unnecessary), and may also be [http://4store.org/trac/wiki/SparqlServer#AppenddatawithPOST](updated incrementally) using curl.

## SPARQL Endpoint
The 4store triplestore provides effective SPARQL 1.1 endpoints. It provides SPARQL 1.1 update support, best exploited using tools such as curl. Additionally, there is support for adding CORS (Cross-Origin Resource Sharing) headers to the SPARQL http output, which may be needed by some web browser javascript libraries. Setting up a SPARQL endpoint for the very first time involves just 4 command line actions.

## Linked Data API
To make triplestore data accessible to web developers, the open source community (significantly influenced by data.gov.uk) have developed the [Linked Data API](http://code.google.com/p/linked-data-api/). The most commonly used implementation of this is [Elda](http://code.google.com/p/elda/). ([Documentation](http://elda.googlecode.com/hg/deliver-elda/src/main/webapp/lda-assets/docs/E1.2.16-index.html))

Using Elda gives us a complete website look-and-feel that is identical to [education.data.gov.uk](http://education.data.gov.uk/doc/school) and similar websites.

## Data manipulation tooling
Converting formats can be done by using a combination of Elda, 4store, and, if necessary, tools such as [rdfpipe](http://manpages.ubuntu.com/manpages/lucid/man1/rdfpipe.1.html) or [rapper](http://librdf.org/raptor/rapper.html) (both of which are packaged for ubuntu.

## Reverse Proxy
The SPARQL endpoints and Linked Data endpoints are exposed on different TCP ports. They have sub-urls which should not be generally accessible, and update URLs / HTTP methods, which need a degree of access control. As such, they need to site behind a reverse-proxy. nginx would be a pragmatic choice.

## Caching
SPARQL queries can be expensive, and the data changes infrequently. A simple solution is to augment, with a reverse proxy, endpoint results with standard HTTP headers - allowing clients to locally cache effectively. [nginx](http://nginx.com/) fulfils this role.

## Content Distribution Network (CDN): *NO OPTION AVAILABLE*
A Content Distribution Network allows local national caching, reducing server load and making results re-usable amongst many developers. Windows Azure apparently provides a CDN solution, but unfortunately only for static content (unlike Amazon).

# Complexities
## 4store specific
The ubuntu 4store package does not have integrations with Ubuntu upstart (necessary for daemon control, especially during reboot) and logging. Additionally, there are some minor folder structures omitted for smooth operation (eg `/var/lib/4store` is not created by default). These can be simply rectified by pushing these into a wrapper configuration package - necessary ordinarily in any event.

## elda specific
Elda wraps jetty, and does so by customising jetty's (slightly bizarre) 'package structure'. Elda will need build scripting to create a deployable package and configuration, as it does not exist in ubuntu's package manager.

## nginx
Some degree of configuration packaging is needed to add ubuntu upstart jobs. Raphael Cohn has done this previously.

## elda and 4store
Both of these services expose HTTP paths that should be hidden from public view. This is best achieved by using a proxy. Nginx would work well in this regard - and could also act as a reverse cache.
