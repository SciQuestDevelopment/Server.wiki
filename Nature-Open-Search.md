# About
The nature.com OpenSearch service provides a structured resource discovery facility for content hosted on nature.com.

It can be accessed both natively using the SRU (Search and Retrieval via URL) protocol as well as by means of the widely adopted OpenSearch conventions.

The service is queryable using CQL, the Contextual Query Language, or simple keywords (which are mapped internally to CQL). 

Results to queries are presented using the PAM (PRISM Aggregator Message) XML schema and are embedded within an SRU XML document. Alternately the SRU 2.0 parameter 'httpAccept' can be used to specify a media type for the result set.

[Live Demo](https://www.nature.com/opensearch/request?)

# SRU 
SRU- Search/Retrieve via URL - is a standard XML-based protocol for search queries, utilizing CQL - Contextual Query Language - a standard syntax for representing queries.

http://www.loc.gov/standards/sru/

# Open Search
https://github.com/dewitt/opensearch/blob/master/opensearch-1-1-draft-6.md

# Usage
Base URL http://www.nature.com/opensearch/request

## Operations

### Explain
The Explain operation allows a client to retrieve a description of the facilities available at an SRU server.

[Further info](https://www.loc.gov/standards/sru/explain/)
### searchRetrieve

The searchRetrieve operation is the main operation in SRU. It allows the client to submit a search and retrieve request for matching records from the server.

View the parameters [here](https://www.loc.gov/standards/sru/sru-1-2.html)

## Scan