# Pre-Requisites

Publishers need to be assigned a Provider_ID and have credentials authorized to publish. The Provider_ID is assigned when requested by sending email to hpc-ed-train@gmail.com and identifying which institution you will be publishing training metadata for.

The HPC-ED project will assign you a Provider_ID and give you a credential for your institution that is authorize to publish metadata. During the Alpha testing phase, the credential you are given may be shared between developers publishing at your institution.

# Publishing Formats

Globus Search defines JSON document formats used to ingest entries (i.e. publish) and for search results. These documents include Globus Search defined metadata / fields used to manage entries in an index. See *Required by Globus* fields in the [HPC-ED Metadata Description](#metadata). These Globus Search JSON documents are like the envelope containing HPC-ED metadata inside.


HPC-ED defined metadata will always appear inside a `content` attribute in Globus Search documents, like this:

    {
	    <Globus fields>
	    {‘content’:
	    	<HPC-ED document and fields>
	    }
    }


Globus Search ingest (`Gingest`) documents have two formats per [GIngest documentation](https://docs.globus.org/api/search/ingest/#gingest):

* GMetaEntry format to publish a single entry ([Example](https://github.com/HPC-ED/HPC-ED_Catalog-Definition/blob/main/data/example1_gmetaentry.json))
* GMetaList format to publish multiple documents ([Example](https://github.com/HPC-ED/HPC-ED_Catalog-Definition/blob/main/data/example1_gmetalist.json))

## What identifies each published record (unique ID)

As detailed in the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description) and the [Globus Search Overview](https://docs.globus.org/api/search/overview/), one of the Globus required fields is the "Subject" field and represents the unique ID for each published entry. If an entry is published with a new Subject, it will be added to the index, but when an entry is published with a Subject that already exists in the index, that entry will be updated/replaced.

# Publishing tools and methods

There are two primary methods and tools available for publishing as show in this graphic

[[https://github.com/HPC-ED/HPC-ED.github.io/blob/main/assets/imgs/Publishing_Methods-n-Tools.png|alt=Publishing Methods & Tools]]

## Publish from the Command Line

To publish from the command line use the Globus CLI. All Globus Search CLI commands start with "globus search".

### Setup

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


### Commands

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


## Publish using the Python SDK

To publish from a Python program use the [Globus Python SDK](https://globus-sdk-python.readthedocs.io/en/stable/)

[Example](https://github.com/HPC-ED/hpc-ed-publishing-example-1) for publishing and replacing all the metadata for a single publisher (provider). This example assumes the input includes all your metadata for your organization. It first retrieves all your existing published metadata, then publishes all input metadata, and finally deletes entries you had previously published but were not in your input.

Using both the Globus CLI and Globus SDK you can publish individual items, batches, or your entire set of metadata as in the above example.