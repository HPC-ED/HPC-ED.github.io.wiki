# Prerequisites to Publish

* Get a Provider_ID and credentials (a Client_ID and a Client_Secret) by sending an email to hpc.edu.train@gmail.com 
* Install Python 3 (>= 3.7) and Python package `globus-cli`. Windows users should do [these additional steps](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Publish-Metadata#windows-extra-steps-for-globus-cli) to complete the setup.

# Publishing Formats

Prepare a JSON document that describes the resource you want to publish to the HPC-ED catalog.   Details on the fields in the JSON document can be found in the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description) and the [Globus Search Overview](https://docs.globus.org/api/search/overview/).  

* The JSON file must include fields required by Globus that contain identifying information, similar to an address on an envelope.  See *Required by Globus* fields in the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description).
    * The `Subject` field (one of the Globus required fields) represents the unique ID for each published entry.  If an entry is published with a new Subject, it will be added to the catalog, but when an entry is published with a Subject that already exists in the catalog, that entry will be updated/replaced. 
* The JSON document must also contain fields required by HPC-ED which describe the resource or event you want to add to the catalog.  HPC-ED defined metadata will always appear inside a `content` attribute in Globus Search documents.
* Example JSON files:
    * To publish a *single entry* ([Example](https://raw.githubusercontent.com/HPC-ED/HPC-ED_Catalog-Definition/main/data/example1_gmetaentry.json))
    * To publish *multiple entries* ([Example](https://raw.githubusercontent.com/HPC-ED/HPC-ED_Catalog-Definition/main/data/example1_gmetalist.json))

# Publish from the Command Line

1. Define environment variables with the Client_ID and Client_Secret as described in the prerequisites section.
     * In macOS and Linux:  
    
            $ export GLOBUS_CLI_CLIENT_ID=<Client_Id>  
            $ export GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>  

     * In Windows:

            > set GLOBUS_CLI_CLIENT_ID=<Client_Id>  
            > set GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>

1. With credentials set, you now can see indexes, or catalogs, you have access to.  You may only publish to indexes you are either a writer or an owner of.  List available indexes (for macOS, Linux, and Windows):

            globus search index list

    This should bring up a message like below.

        Index ID                             | Display Name     | Status | Permissions
        ------------------------------------ | ---------------- | ------ | -----------
        c1b60556-b9d3-4c2a-a2e1-e297c079abbf | Globus Tutorials | open   | writer     
        0e8be9d5-99d7-4641-ae43-f72b40bb8a5c | HPC-ED Alpha v1  | open   | owner
        …

1. Define an environment variable `INDEX_ID` with the Index ID of the catalog you want to publish to.

   * In macOS and Linux:

            $ export INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c

   * In Windows:

            > set INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c

#### Publish using the `ingest` command

* In macOS and Linux:

        $ globus search ingest $INDEX_ID <FILE_NAME>

* In Windows:

        > globus search ingest %INDEX_ID% <FILE_NAME>


#### Check your task

The commands shown in these examples are generally performed as background tasks, and there is a `<TASK_ID>` in the output after issuing these commands. Alternatively, you may find your `<TASK_ID>` by viewing all tasks. The progress of these tasks can be tracked with the commands below.

* To view all tasks:

        globus search task list  

* To view the status of a single task:

        globus search task show <TASK_ID>


#### Check your entries

After using `ingest` to add a resource to the catalog and checking that the task has been completed, you can also check the entry by using [ACCESS Operation Search Pilot Portal](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#search-on-the-access-operation-search-pilot-portal) or [search using the Globus CLI](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#search-using-the-globus-cli).  An example below shows how to search for a `<SUBJECT>` in the catalog. `<SUBJECT>` should be replaced with an appropriate string, such as `"urn:ogf:glue2:uiuc.edu:resource:84600"`.

* In macOS and Linux:

        $ globus search subject show $INDEX_ID <SUBJECT>

* In Windows:

        > globus search subject show %INDEX_ID% <SUBJECT>


#### Update an entry

The `Subject` field in your JSON file contains the unique ID for each published entry.  If you publish an entry with a Subject that already exists in the index, that entry will be replaced with the new entry.

#### Remove one or more entries

* Delete one entry using the `subject delete` command:  
`<SUBJECT>` should be replaced with an appropriate string, such as `"urn:ogf:glue2:uiuc.edu:resource:84600"`.

    * In macOS and Linux:

            $ globus search subject delete $INDEX_ID <SUBJECT>

    * In Windows:

            > globus search subject delete %INDEX_ID% <SUBJECT>


* Delete one or more entries using the `delete-by-query` command:  
All entries that match the query will be queued for deletion.  `<query_string>` should be replaced with an appropriate string, such as `'Provider_ID:"urn:ogf:glue2:uiuc.edu:provider:64"'`.  Refer to [HPC-ED Query](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#Input-Query) for details.

    * In macOS and Linux:

            $ globus search delete-by-query -q <query_string> $INDEX_ID

    * In Windows:

            > globus search delete-by-query -q <query_string> %INDEX_ID%



