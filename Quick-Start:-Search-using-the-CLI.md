# Prerequisites to Search

* If you do not have an Index ID, get a Provider_ID and credentials (a Client_ID and a Client_Secret) by sending an email to hpc-ed-train@gmail.com
* Install Python 3 (>= 3.7) and Python package `globus-cli`. Windows users should do [these additional steps](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Publish-Metadata#windows-extra-steps-for-globus-cli) to complete the setup.


# Search with Globus CLI

## Search Query
Globus search uses the Query API to fetch data from the selected catalog. A query requests data from a data storage system, like Globus. When a Globus receives a data request through a query, it finds and sends back all entries in the catalog that match the query specification. We will describe what kind of query is possible in HPC-ED, and provide examples in each search tool below.

Globus will take both Get Query (Simple search query) and Post Query (Complex search query). Refer to [Globus API](https://docs.globus.org/api/search/query/#api_methods) for detailed usage cases. For HPC-ED, the query introduced in this quick start page is the simple search query.

### Basic query 

A query is a string. For the query `<QUERY_STRING>`, we request Globus to find entries in the catalog that contain `<QUERY_STRING>`. For example, for the query `'steve'`, Globus searches for entries with `steve` in any of the metadata fields: Abstract, Title, Authors, etc.

### Search in Field

To search for entries that have a specific string `<STRING>` in a `<FIELD>`, the query becomes `'<FIELD>:"<STRING>"'`. `<FIELD>` must match HPC-ED metadata field, including capitalization. The double quotation marks must be inside and single quotation marks should be used outside. 

For example, to search for entries with specific Provider ID `<PROVIDER_ID>`, the format is `'Provider_ID:"<PROVIDER_ID>"'`. 

### Advanced Query

For advanced query, the `advanced` option must be set to true.

   1. AND, OR, NOT  

      You may use `AND`, `OR`, `NOT`, and parentheses to form a more complex query. Globus will find entries that evaluate the entire query string to be true. 
      
      For example, to find entries with author `steve` AND with `slurm` in the title, the query is `'Authors:"steve" AND Title:"slurm"'`.

      For example, to find entries with author `steve` OR with author `chris` but NOT with `cluster` in the title, the query is `'Authors:"steve" OR Authors:"chris" NOT Title:"cluster"'`.

   1. Must or Must not  
      
      To exclude or include entries with specific conditions, `+` or `-` can also be used in front of strings. 
      
      For example, to find entries with author `steve` but not have `slurm` in the title, `'Authors:"steve" AND -Title:"slurm"'`. This query is equivalent to `'Authors:"steve" AND (-Title:"slurm")'`

<!-- THIS DOESN'T WORK BECAUSE EVERYTHING IS STORED AS STRING
   1. Ranges
      For fields that are not in text, , a query can be specified to filter for a certain range of numbers. The format is `<FIELD>:[X to Y]`. For example, to find all entries with 10 to 30 minutes duration, the query string is `'Duration:[10 to 30]'`. -->

## Limit

Globus API can find all entries that match the query in a single request, but it has a limit on the number of entries retrieved per request, with the default being 10. The `limit` option can be used to change the limit, by specifying the limit parameter. 

# Publish from the Command Line

If you do not have an index ID, follow the steps [below](#get-index-id-if-you-do-not-have-one). Otherwise, start [here](#define-environment-variable) to set the environment variable.

## Get Index ID (If you do not have one)

1. Define environment variables with the Client_ID and Client_Secret.
     * In macOS and Linux:  
    
           $ export GLOBUS_CLI_CLIENT_ID=<Client_Id>  
           $ export GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>  

     * In Windows:

           > set GLOBUS_CLI_CLIENT_ID=<Client_Id>  
           > set GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>

1. With credentials set, you now can see indexes, or catalogs, you have access to. List available indexes and choose an index to search from (for macOS, Linux, and Windows):

       globus search index list

    This should bring up a message like below.

       Index ID                             | Display Name     | Status | Permissions
       ------------------------------------ | ---------------- | ------ | -----------
       c1b60556-b9d3-4c2a-a2e1-e297c079abbf | Globus Tutorials | open   | writer     
       0e8be9d5-99d7-4641-ae43-f72b40bb8a5c | HPC-ED Alpha v1  | open   | owner
       …

## Define Environment Variable

1. Define an environment variable `INDEX_ID` with the Index ID of the catalog you want to search from.

   * In macOS and Linux:

         $ export INDEX_ID=<INDEX_ID>

   * In Windows:

         > set INDEX_ID=<INDEX_ID>

## Search by subject

Search for entries with Subject of `<SUBJECT>`

* In macOS and Linux:

      $ globus search subject show $INDEX_ID <SUBJECT>

* In Windows:

      > globus search subject show %INDEX_ID% <SUBJECT>

## Search by Query

Search with query `<QUERY_STRING>`, limit `<LIMIT>`, and advanced `<ADVANCED>`

* In macOS and Linux:

      $ globus search query $INDEX_ID -q <QUERY_STRING> --limit <LIMIT> --advanced <ADVANCED>

* In Windows:

      > globus search query %INDEX_ID% -q <QUERY_STRING> --limit <LIMIT> --advanced <ADVANCED>