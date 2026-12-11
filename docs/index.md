# SDMX-JSON (v2.2)

SDMX-JSON is a new data exchange format for data dissemination on the web. SDMX-JSON format conforms to the JSON standard specification, and it supports the SDMX 3.2 Information Model. SDMX-JSON is streamable from a supporting web service in order to limit the amount of server resources. It should provide fast responses from a web service: few roundtrips, small message sizes and fast parsing. In addition, the format aims to ease the development of client applications with a simple but generic message structure that supports different types of data structures. The SDMX-JSON format may be used in a wide variety of programming languages and application programs. Testing and development of the format has focused on JavaScript applications running in web browsers.

SDMX-JSON works together with the SDMX RESTful Web Services API (v2.3.0). It will assist developers to write software that requests responses in JSON from the SDMX RESTful API and processes the data and metadata in the JSON response. SDMX-JSON defines four messages:

- [Structure Message](structure_message/index.md), for structural metadata queries
- [Data Message](data_message/index.md), for data queries
- [Metadata Message](metadata_message/index.md), for reference metadata queries
- [Registry Message](registry_message/index.md), for data and reference metadata registration queries
