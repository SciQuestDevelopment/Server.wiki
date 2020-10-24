# About
The nature.com OpenSearch service provides a structured resource discovery facility for content hosted on nature.com.

It can be accessed both natively using the SRU (Search and Retrieval via URL) protocol as well as by means of the widely adopted OpenSearch conventions.

The service is queryable using CQL, the Contextual Query Language, or simple keywords (which are mapped internally to CQL). 

Results to queries are presented using the PAM (PRISM Aggregator Message) XML schema and are embedded within an SRU XML document. Alternately the SRU 2.0 parameter 'httpAccept' can be used to specify a media type for the result set.

Base URL
http://www.nature.com/opensearch/request