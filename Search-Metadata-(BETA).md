# Searching tools and methods

There are five tools or methods to search and display HPC-ED metadata:

[[https://github.com/HPC-ED/HPC-ED.github.io/blob/main/assets/imgs/Search_Methods-n-Tools.png|alt=Search Methods & Tools]]

1. [Search on the ACCESS Operations Search Pilot Portal](#search-on-the-access-operation-search-pilot-portal)
1. [Search using the Globus CLI](#search-using-the-globus-cli) (Command Line Interface)
1. [Search using the Globus SDK for Python](#search-using-the-globus-sdk-for-python) (Software Development Kit)
1. [Search using the Globus SDK for Javascript](#search-using-the-globus-sdk-for-javascript) (Software Development Kit)
1. [Search using the Globus API](#search-using-the-globus-api)

NOTE: The Globus CLI, Python SDK, and Javascript SDK all use the Globus API. Globus API documentation includes information useful when using any of the software tools.

# Globus Search Query and Globus Response

After a successful Globus search, a `GSearchResult` is returned by the API. `GSearchResult` is a JSON formatted object or text that displays the metadata of the search query and the entries discovered from the catalog. 


## Globus Search Query
Globus search uses the Query API to query data from the selected catalog. Globus will take both Get Query (Simple search query) and Post Query (Complex search query). Refer to [Globus API](https://docs.globus.org/api/search/query/#api_methods) for detailed usage cases. For HPC-ED, the query introduced in this wiki page is simple search query.

1. Basic query 

   A query is essentially a string of text. It describes to Globus to find entries in the catalog that contain the text. For example, for the query string `'steve'`, Globus searches for entries with `steve` in any of the metadata fields: Abstract, Title, Authors, etc.

1. Search Provider ID

   To search for entries with specific Provider ID, the format is `'Provider_ID:"<PROVIDER_ID>"'`. The actual provider ID must be enclosed in double quotation marks.


1. Advanced Query: the `advanced` option must be true.

   1. Specific Field
  
      To specify which field Globus should search in, the query string is in the format of `'<FIELD>:<TEXT>'`. Note that capitalization matters for fields, but not for text. For example, if we want entries with `steve` in the author list, `'Authors:steve'`.

   1. AND, OR, NOT  

      You may use `AND`, `OR`, or `NOT`, and parentheses can form more complex query strings. Globus will find entries that evaluate the query string to be true. For example, to find entries with author `steve` AND with `slurm` in the title, `'Authors:steve AND Title:slurm'`

   1. Must or Must not  
      
      To exclude or include entries with specific conditions, `+` or `-` can also be used. For example, to find entries with author `steve` but not have `slurm` in the title, `'Authors:steve AND -Title:slurm'`

   1. Ranges

      For fields that are not in text, such as Duration, a query string can be specified to filter for a certain range. The format is `<FIELD>:[X to Y]`. For example, to find all entries with 10 to 30 minutes duration, the query string is `'Duration:[10 to 30]'`.


## Limit and Offset

Globus API has a limit on number of entries retrieved per commands, with the default as 10. `limit` can be changed as a parameter for all the methods described on this page. 

The `offset` parameter is used to specify the starting position for metadata discovery. It's useful for skipping entries that are discovered already, and it's combined with `limit` to manage data pagination. 

For example, if a query discovers 29 entries, running 3 commands with offsets of 0, 10, and 20 should retrieve all the entries.
 

## Globus Response
After a successful Globus search, a response in the form of GSearchResult schema is returned by the API. A GSearchResult schema is a JSON formatted text or Object (in Python) that contains details about the search itself and if discovered, possibly some responses in the GMetaResults schema format, which holds one HPC-ED Metadata entry and its subject. Refer to [GSearchResult schema](https://docs.globus.org/api/search/reference/get_query/#gsearchresult) and [GMetaResult schema](https://docs.globus.org/api/search/reference/get_query/#gmetaresult) for details. 

Below is an example GSearchResult returned from Globus CLI. 

<pre><code>
{
  "@datatype": "GSearchResult",
  "@version": "2017-09-01",
  "total": 21,
  "count": 10,
  "offset": 0,
  "has_next_page": true,
  "gmeta": [
    {
      "@datatype": "GMetaResult",
      "@version": "2019-08-27",
      "subject": "urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:898:CVW:gpu-architecture"
      "entries": [
        {
          "content": {
            &lt;<b>HPC-ED-METADATA</b>&gt;
          }
        }
      ]
    },
    {
      ...
    }
  ]
}</code></pre>

**Fields of GSearchResult:**
1. **"@datatype"**: The schema of response
1. **"total"**: Total number of entries discovered in the index
1. **"count"**: The number of entries in this GSearchResult
1. **"offset"**: The offset as specified in search parameter
1. **"has_next_page"**: If there are more entries that can be returned
1. **"gmeta"**: GMetaResults if entries are discovered

In the example, Globus API has discovered 21 entries with the search query. However, this single response does not contain all 21 entries, as the limit is 10. Because there are more entries, `"has_next_page"` is true, and more entries can be retrieved by specifying the `offset`. To retrieve the rest, search again with `offset` changed to 10 and 20, to retrieve entries 11 to 20, and 21. It is possible to set the `limit` to 21 to retrieve the entries at once. 


# Search on the ACCESS Operation Search Pilot Portal

The ACCESS Operations Search [Pilot Portal](https://search-pilot.operations.access-ci.org/) is built using the [Django Globus Portal Framework (DGPF)](https://github.com/globus/django-globus-portal-framework).

# Search using the Globus CLI

To search from the command line, use the [Globus CLI](https://docs.globus.org/cli/). All Globus Search CLI commands start with "globus search".

**Setup**

Install the Globus CLI as detailed in the [HPC-ED Wiki page (fix link here)](google.com).

1. Define environment variables with the Client_ID and Client_Secret:

     * In macOS and Linux:  
    
           $ export GLOBUS_CLI_CLIENT_ID=<Client_Id>  
           $ export GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>  

     * In Windows:

           > set GLOBUS_CLI_CLIENT_ID=<Client_Id>  
           > set GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>

1. With credentials set, you now can see indexes, or catalogs, you have access to. List available indexes (for macOS, Linux, and Windows):

       globus search index list

   This should bring up a message like below.

       Index ID                             | Display Name     | Status | Permissions
       ------------------------------------ | ---------------- | ------ | -----------
       c1b60556-b9d3-4c2a-a2e1-e297c079abbf | Globus Tutorials | open   | writer     
       0e8be9d5-99d7-4641-ae43-f72b40bb8a5c | HPC-ED Alpha v1  | open   | owner
       …

1. Define an environment variable `INDEX_ID` with the Index ID of the catalog you want to search.

   * In macOS and Linux:

         $ export INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c

   * In Windows:

         > set INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c


1. Display a summary or all information about the index you are searching:

   * In macOS and Linux:

         globus search index show $INDEX_ID

         globus search index show $INDEX_ID -F JSON

   * In Windows:

         globus search index show %INDEX_ID%
         
         globus search index show %INDEX_ID% -F JSON

   These should bring up these two message, respectively.
        
         Index ID:     0e8be9d5-99d7-4641-ae43-f72b40bb8a5c
         Display Name: HPC-ED Alpha v1
         Status:       open

   <pre>    
     {
        "@datatype": "GSearchIndex",
        "@version": "2017-09-01",
        "creation_date": "2023-11-28 14:38:26",
        "description": "HPC-ED Training Materials Catalog Alpha v1",
        "display_name": "HPC-ED Alpha v1",
        "id": "0e8be9d5-99d7-4641-ae43-f72b40bb8a5c",
        "is_trial": false,
        "max_size_in_mb": 1000,
        "num_entries": 7984,
        "num_subjects": 7982,
        "size_in_mb": 35,
        "status": "open",
        "subscription_id": null
     }
  </pre>

**Search Commands**
 * Search for a specific `<SUBJECT>`:

   * In macOS and Linux:

         globus search subject show $INDEX_ID <SUBJECT>

   * In Windows:

         globus search subject show %INDEX_ID% <SUBJECT>

   For the subject `"urn:ogf:glue2:uiuc.edu:resource:2088"`, the search outputs the following:

       {
         "content": {
           <HPC-ED-METADATA>
         },
         "entry_id": null,
         "matched_principal_sets": []
       }

 * Display all query search command options:
 
       globus search query -h       
       Usage: globus search query [OPTIONS] INDEX_ID

         Query a Globus Search Index by ID using either a simple query string, or a complex query document. At least one of `-q` or `--query-document` must be provided.

        …
  
 * Search using a simple query. The command returns a list of subjects that match the query string `<QUERY_STRING>`. Include `--format JSON` for complete output with all the metadata.
 
    * In macOS and Linux:

          globus search query $INDEX_ID -q <QUERY_STRING>

   * In Windows:

         globus search query %INDEX_ID% -q <QUERY_STRING>


   For a query string of `'steve'`, the search outputs the following:

        Text output for queries only shows the 'subject' which identifies each document.
        For more complete output, use `--format JSON`
        urn:ogf:glue2:uiuc.edu:resource:3181
        urn:ogf:glue2:uiuc.edu:resource:6958
        urn:ogf:glue2:uiuc.edu:resource:2518
        urn:ogf:glue2:uiuc.edu:resource:1363
        urn:ogf:glue2:uiuc.edu:resource:2937
        urn:ogf:glue2:uiuc.edu:resource:5772
        urn:ogf:glue2:uiuc.edu:resource:90472
        urn:ogf:glue2:uiuc.edu:resource:83594
        urn:ogf:glue2:uiuc.edu:resource:5771
        urn:ogf:glue2:uiuc.edu:resource:5774

 

# Search using the Globus SDK for Python

To [search from a Python program](https://globus-sdk-python.readthedocs.io/en/stable/services/search.html), install and use the [Globus SDK for Python.](https://globus-sdk-python.readthedocs.io/en/stable/).

**Setup**

Install Python 3 and the package `globus-sdk` as detailed in the [HPC-ED wiki page (fix link here)](google.com). Then, start a Python program. 

It is not necessary to provide a Client ID nor a Client secret, as an Index_ID is sufficient. Similar to publishing metadata, a `SearchClient` performs the Globus search functions.

```python
import globus_sdk

INDEX_ID = "0e8be9d5-99d7-4641-ae43-f72b40bb8a5c"
search_client = globus_sdk.SearchClient()
```

**Search Commands**

 * Search for a specific `<SUBJECT>`:

    ```python
    search_client.get_subject(INDEX_ID, <SUBJECT>)
    ```
   For the subject `"urn:ogf:glue2:uiuc.edu:resource:2088"`, the function returns the following:

       {
         "@datatype": "GMetaResult",
         "subject": "urn:ogf:glue2:uiuc.edu:resource:2088",
         "@version": "2019-08-27",
         "entries": [
           {
             "content": {...},
             "entry_id": null,
             "matched_principal_sets": []
           }
         ]
       }


 * Search using a simple query. The function returns a `GlobusHTTPResponse` with entries matching the query string `<QUERY_STRING>`. Refer to [Globus Search Documentation](https://globus-sdk-python.readthedocs.io/en/stable/services/search.html#globus_sdk.SearchClient.search) for details of all the optional parameters. 

    ```python
    search_client.search(INDEX_ID, <QUERY_STRING>)
    ```

   For a query string of `'steve'`, limit of `30`, offset of `20`, the search outputs the following:

       {
         "total": 102,
         "gmeta": [ ... ],
         "@datatype": "GSearchResult",
         "@version": "2017-09-01",
         "offset": 20,
         "count": 30,
         "has_next_page": true
       }


# Search using the Globus SDK for Javascript

(I don't have too much experience with javascript, will look into this later if needed)

To [search from Java script](https://globus.github.io/globus-sdk-javascript/modules/_globus_sdk.search.html) install and use the [Globus Java (script) SDK](https://github.com/globus/globus-sdk-javascript#readme).

Simple Java script example: <https://codepen.io/joe-globus/pen/BabPqRE>

Basic React example with Next.js routing:

```javascript
import { useEffect, useState, FormEvent } from "react";
import NextLink from "next/link";
import { search, authorization } from "@globus/sdk";
import {
  Input,
  Container,
  Box,
  Card,
  CardHeader,
  CardBody,
  Text,
  Heading,
  VStack,
  HStack,
  Image,
  LinkBox,
  Stat,
  StatLabel,
  StatNumber,
} from "@chakra-ui/react";
import { contents } from "../../static.json";
import { useRouter } from "next/router";
import { useSearchParams } from "next/navigation";
export default function Index() {
  const router = useRouter();
  const searchParams = useSearchParams();
  const query = searchParams.get("q");
  const [results, setResults] = useState(null);
  const updateQueryParam = (key: string, value: string) => {
    const currentParams = new URLSearchParams(searchParams.toString());
    currentParams.set(key, value);
    router.replace(`?${currentParams.toString()}`);
  };
  useEffect(() => {
    const fetchResults = async () => {
      if (!query) {
        setResults(null);
        return;
      }
      const response = await search.query.get(contents.globus.search.index, {
        query: {
          q: query,
        },
      });
      const results = await response.json();
      setResults(results);
    };
    fetchResults();
  }, [query]);
  return (
    <>
      <Box bg="brand.800">
        <HStack p={4} spacing="24px">
          <Image
            src={contents.logo.src}
            alt={contents.logo.alt}
            boxSize="100px"
            objectFit="contain"
          />
          <Heading size="md" color="white">
            {contents.headline}
          </Heading>
        </HStack>
      </Box>
      <Container maxW="container.xl">
        <main>
          <Box p={4}>
            <Input
              type="search"
              placeholder="Start your search here..."
              value={query || ""}
              onInput={(e: FormEvent<HTMLInputElement>) => {
                updateQueryParam("q", e.currentTarget.value);
              }}
            />
          </Box>
          <Box>
            {results && (
              <Stat size="sm">
                <StatLabel>Results</StatLabel>
                <StatNumber>{results.total} datasets found</StatNumber>
              </Stat>
            )}
            <VStack py={2} spacing={5} align="stretch">
              {results &&
                results.gmeta.map((gmeta, i) => {
                  const entry = gmeta.entries[0];
                  return (
                    <LinkBox
                      as={NextLink}
                      href={`/results/${gmeta.subject}`}
                      key={i}
                    >
                      <Card size="sm" w="full">
                        <CardHeader>
                          <Heading size="md" color="brand">
                            {entry.content.title}
                          </Heading>
                        </CardHeader>
                        <CardBody>
                          <Text noOfLines={[3, 5, 10]}>
                            {entry.content.summary}
                          </Text>
                        </CardBody>
                      </Card>
                    </LinkBox>
                  );
                })}
            </VStack>
          </Box>
        </main>
      </Container>
    </>
  );
}
```

# Search using the Globus API

To [search using the Globus API](https://docs.globus.org/api/search/reference/) use an HTTP client like `curl`. It is pre-installed on macOS, Linux, and newer versions of Windows. Searching with Globus API does not require a Client ID nor a Client secret, as an Index_ID is sufficient.

Globus API takes a URL as input. The URL contains the Index ID, the query string to search for, [limit and offset](#limit-and-offset), and whether the search is advanced. Below is the format with all the components marked with `<>`.

```
curl -XGET 'https://search.api.globus.org/v1/index/<INDEX_ID>/search?q=<QUERY_STRING>&advanced=<ADVANCED>&limit=<LIMIT>&offset=<OFFSET>'
```

If there are special characters in `<QUERY_STRING>` such as `:`, `+`, and so on, they must be converted to valid ASCII format (UTC-8). If you search `today's weather` on Google, you will notice `'` is encoded as `%27` in the URL. [Here](https://www.w3schools.com/tags/ref_urlencode.ASP) is the list of URL encodings. 

For example, if the query string is `Authors:Steve AND Provider_ID:"urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:898"`, which means the search returns entries that belong to Cornell University Center for Advanced Computing and written by Steve. It is converted to `Authors%3ASteve%20AND%20Provider%5FID%3A%22urn%3Aogf%2Eorg%3Aglue2%3Aaccess%2Dci%2Eorg%3Aresource%3Acider%3Ainfrastructure%2Eorganizations%3A898%22` and the Globus API command is:

```
curl -XGET 'https://search.api.globus.org/v1/index/0e8be9d5-99d7-4641-ae43-f72b40bb8a5c/search?q=Authors%3ASteve%20AND%20Provider%5FID%3A%22urn%3Aogf%2Eorg%3Aglue2%3Aaccess%2Dci%2Eorg%3Aresource%3Acider%3Ainfrastructure%2Eorganizations%3A898%22&advanced=true&limit=10&offset=0'                      
```

NOTE: For Windows users experiencing an error with the Port number, use double quotation marks instead of single quotation marks around the URL.

NOTE: The output of Globus API is unstructured JSON format. It is recommended to redirect the output to a file and re-format the file in a text editor. 