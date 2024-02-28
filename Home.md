# HPC-ED Searching, Publishing, and Metadata

Quick links:

* [Introduction](#introduction)
* [Publishing](#publishing-metadata)
* [Searching](#searching)
* [Metadata](#metadata)

## Introduction

This document covers HPC-ED metadata publishing software tools and methods, with examples.

HPC-ED uses multiple catalogs to support development and testing efforts, each implemented using a specific version of the metadata. We anticipate a single production catalog shared by all collaborators. Catalogs are implemented using Globus Search Indexes. To browse HPC-ED catalogs (Globus Indexes) and their metadata visit:
https://search-pilot.operations.access-ci.org/

In Globus Search publishing is called ingesting documents into an index.

HPC-ED catalogs are public and can be searched without authorized credentials. Publishing requires authorized credentials. We are currently issuing a single publishing (writer) credential to each partner or beta testing institution. A coordinator at each institution is responsible for sharing that credential with other developers writing publishing software. A credential is granted writer access to specific catalogs/indexes. A credential has two parts, a client id and a client secret. Be very careful NOT to store credentials in code that is on GitHub or other public locations.

## Searching

## Publishing Metadata

Globus Search defines JSON document formats used to ingest entries and for search results. These documents include Globus Search defined metadata / fields used to manage entries in an index. See *Required by Globus* fields in the [HPC-ED Metadata Description](#metadata).

HPC-ED defined metadata will always appear inside a `content` attribute in Globus Search documents, like this:

    {
	    <Globus fields>
	    {‘content’:
	    	<HPC-ED document and fields>
	    }
    }

Globus Search ingest (`Gingest`) documents have two formats per [GIngest documentation](https://docs.globus.org/api/search/ingest/#gingest):

* GMetaEntry format to publish a single entry
* GMetaList format to publish multiple documents

As detailed in the [HPC-ED Metadata Description](#metadata) and the [Globus Search Overview](https://docs.globus.org/api/search/overview/), the Subject field is the unique ID for each entry. If an entry is published with a new Subject, it will be added to the index, but when an entry is published with a Subject that already exists in the index, that entry will be updated/replaced.

### Publish from the Command Line

To publish from the command line use the Globus CLI. All Globus Search CLI commands start with "globus search".

#### Setup

Install the Globus CLI as detailed at <https://docs.globus.org/cli/>.

1. Define environment variables with your credentials:

        $ export GLOBUS_CLI_CLIENT_ID="<client_id_value>"
        $ export GLOBUS_CLI_CLIENT_SECRET="<client_secret_value>"

1. List available indexes:

        $ globus search index list
        Index ID                             | Display Name     | Status | Permissions
        ------------------------------------ | ---------------- | ------ | -----------
        c1b60556-b9d3-4c2a-a2e1-e297c079abbf | Globus Tutorials | open   | writer     
        0e8be9d5-99d7-4641-ae43-f72b40bb8a5c | HPC-ED Alpha v1  | open   | owner
        …

   Define an environment variable with the INDEX ID of the catalog you want to publish to.

1. $ export INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c


#### Commands

**Publish using the `ingest` command**

     $ globus search ingest $INDEX_ID <FILE_NAME>

Where <FILE_NAME> is a .json file in the format described in the [Globus Ingest (GIngest)](https://docs.globus.org/api/search/ingest/#gingest) documentation and which contains ‘content’ elements in the HPC-ED Metadata Description document format. See example*.json files in [HPC-ED_Catalog-Definition GitHub repo data/ directory](https://github.com/HPC-ED/HPC-ED_Catalog-Definition/tree/main/data). It can be helpful to test your json file for syntax errors with a simple tool e.g. <https://jsonlint.com/> .

**Delete one entry using the `subject delete` command**

    $ globus search subject delete $INDEX_ID "<subject>"
    $ globus search subject delete $INDEX_ID   "urn:ogf:glue2:uiuc.edu:resource:84600"

**Delete one or more entries using the `delete-by-query` command**

    $ globus search delete-by-query -q <query_string> $INDEX_ID
    $ globus search delete-by-query -q Provider_ID:urn:ogf:glue2:uiuc.edu:provider:64 $INDEX_ID

**View Tasks**

Globus Search ingest and delete commands are generally performed as background tasks. 

* To view all tasks:

        $ globus search task list    

* To view the status of a single task:

        $ globus search task show <TASK_ID>


### Publish using the Python SDK

To publish from a Python program use the [Globus Python SDK](https://globus-sdk-python.readthedocs.io/en/stable/)

[Example](https://github.com/HPC-ED/hpc-ed-publishing-example-1) for publishing and replacing all the metadata for a single publisher (provider).

## Metadata

