# Searching tools and methods

There are five tools or methods to search and display HPC-ED metadata:

[[https://github.com/HPC-ED/HPC-ED.github.io/blob/main/assets/imgs/Search_Methods-n-Tools.png|alt=Search Methods & Tools]]

1. [Search on the ACCESS Operations Search Pilot Portal](#search-on-the-access-operation-search-pilot-portal)
1. [Search using the Globus CLI](#search-using-the-globus-cli) (Command Line Interface)
1. [Search using the Globus SDK for Python](#search-using-the-globus-sdk-for-python) (Software Development Kit)
1. [Search using the Globus SDK for Javascript](#search-using-the-globus-sdk-for-javascript) (Software Development Kit)
1. [Search using the Globus API](#search-using-the-globus-api)

NOTE: The Globus CLI, Python SDK, and Javascript SDK all use the Globus API. Globus API documentation includes information useful when using any of the software tools.

# Globus Search Query

## Search Query
Globus search uses the Query API to fetch data from the selected catalog. A query requests data from a data storage system, like Globus. When a Globus receives a data request through a query, it finds and sends back all entries in the catalog that match the query specification. We will describe what kind of query is possible in HPC-ED, and provide examples in each search tool below.

Globus will take both Get Query (Simple search query) and Post Query (Complex search query). Refer to [Globus API](https://docs.globus.org/api/search/query/#api_methods) for detailed usage cases. For HPC-ED, the query introduced in this wiki page is the simple search query.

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

## Limit and Offset

Globus API can find all entries that match the query in a single request, but it has a limit on the number of entries retrieved per request, with the default being 10. The `limit` option can be used to change the limit, by specifying the limit parameter. This applies to all search methods described on this page. 

The `offset` parameter is used to specify the starting position for entry retrieval. It's useful for skipping entries that are already returned, and the combination of `offset` and `limit` can manage data pagination. 

For example, if a query can return 29 entries, 3 requests with a limit of 10 and with offsets of 0 (to get entries 1 to 10), 10 (to get entries 11 to 20), and 20 (to get entries 21 to 29) should retrieve all the entries.
 
## Globus Response
After a successful Globus search, a response in the form of GSearchResult schema is returned by Globus. A GSearchResult schema is a JSON formatted text or an Object (in Python) that contains details about the search itself. If anything was discovered, it contains responses in the GMetaResults schema, which hold HPC-ED metadata about the entry. Refer to [GSearchResult schema](https://docs.globus.org/api/search/reference/get_query/#gsearchresult) and [GMetaResult schema](https://docs.globus.org/api/search/reference/get_query/#gmetaresult) for details. 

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
1. **"count"**: The number of entries returned in this GSearchResult
1. **"offset"**: The offset as specified in search parameter
1. **"has_next_page"**: If there are more entries that can be returned
1. **"gmeta"**: GMetaResults if any entries are discovered

In the example, Globus API has discovered 21 entries with the search query. However, this single response does not contain all 21 entries, as the limit is set to 10. Since there are more entries, `"has_next_page"` is true, and more entries can be retrieved by specifying the `offset`. To retrieve the rest, search with the same query again with `offset` changed to 10 and 20, to retrieve entries 11 to 20. Change `offset` again to get entry 21. It is also possible to set the `limit` to 21 to retrieve the entries at once. 


# Search on the ACCESS Operation Search Pilot Portal

The ACCESS Operations Search [Pilot Portal](https://search-pilot.operations.access-ci.org/) is built using the [Django Globus Portal Framework (DGPF)](https://github.com/globus/django-globus-portal-framework).

# Search using the Globus CLI

To search from the command line, use the [Globus CLI](https://docs.globus.org/cli/). All Globus Search CLI commands start with "globus search".

## Setup

Install Globus CLI as detailed in the [HPC-ED Wiki Reference page](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Publish-Metadata#reference).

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

## Search Commands
### Search a Subject
Search for a specific `<SUBJECT>`:

   * In macOS and Linux:

         globus search subject show $INDEX_ID <SUBJECT>

   * In Windows:

         globus search subject show %INDEX_ID% <SUBJECT>

For the subject `"urn:ogf:glue2:uiuc.edu:resource:2088"`, the search outputs the following:

    {
      "content": {
         <HPC-ED-METADATA>…
      },
      "entry_id": null,
      "matched_principal_sets": []
    }

### Search with Query

Searching with query is done with `globus search query`. See all query search command options with:
 
    $ globus search query -h       
    Usage: globus search query [OPTIONS] INDEX_ID

      Query a Globus Search Index by ID using either a simple query string, or a 
      complex query document. At least one of `-q` or `--query-document` must be 
      provided.

      …
  
Search with query `<QUERY_STRING>`, with options `<LIMIT>` and `<ADVANCED>`. The output is a list of subjects that match the query. Include `--format JSON` at end for an output with all the metadata instead.

   * In macOS and Linux:

          globus search query $INDEX_ID -q <QUERY_STRING> --limit <LIMIT> --advanced <ADVANCED>

   * In Windows:

         globus search query %INDEX_ID% -q <QUERY_STRING> --limit <LIMIT> --advanced <ADVANCED>


For the query string `'steve'`, limit of 10, and advanced is false, the search outputs the following:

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

To [search from a Python script](https://globus-sdk-python.readthedocs.io/en/stable/services/search.html), install and use the [Globus SDK for Python.](https://globus-sdk-python.readthedocs.io/en/stable/).

## Setup

Install Python 3 (>=3.7) and the package `globus-sdk` as detailed in the [HPC-ED Wiki Reference page](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Publish-Metadata#reference). Then, start a Python interpreter or start a Python file. 

For public catalogs like HPC-ED, Searching with Globus API does not require a Client ID nor a Client secret; an Index_ID is sufficient. Similar to publishing metadata with Python, a `SearchClient` is needed to perform the Globus search functions.

```python
import globus_sdk

INDEX_ID = "0e8be9d5-99d7-4641-ae43-f72b40bb8a5c"
search_client = globus_sdk.SearchClient()
```

## Search Commands
### Search a Subject
Search for a specific `<SUBJECT>`:

```python
search_client.get_subject(INDEX_ID, <SUBJECT>)
```
   
For the subject `"urn:ogf:glue2:uiuc.edu:resource:2088"`, the function returns the following:
```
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
```
### Search with Query

Search with query `<QUERY_STRING>`, with options `<LIMIT>`, offset `<Offset>` and `<ADVANCED>`. The function returns a `GlobusHTTPResponse` with entries that match the query `<QUERY_STRING>`. Refer to [Globus Search Documentation](https://globus-sdk-python.readthedocs.io/en/stable/services/search.html#globus_sdk.SearchClient.search) for details of all the optional parameters. 


```python
search_client.search(INDEX_ID, <QUERY_STRING>, offset=<OFFSET>, limit=<LIMIT>, advanced=<ADVANCED>)
```

   For a query string of `'steve'`, limit of `30`, offset of `20`, and advanced is false, the function returns the following:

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

Javascript is useful if you want to display HPC-ED metadata on the webpage. Here is a simple Javascript example: <https://codepen.io/joe-globus/pen/BabPqRE>


## Setup

To [search from Javascript](https://globus.github.io/globus-sdk-javascript/modules/_globus_sdk.search.html), install Node.js and the npm package manager. Then install  [Globus SDK Javascript](https://github.com/globus/globus-sdk-javascript#readme). 

## Search Commands
### Search a Subject
Search for a specific `<SUBJECT>`:

```js
const response = await globus.search.entry.get(NDEX_ID, {
    query: {
      subject: <SUBJECT>
    }
})
```

For the subject `"urn:ogf:glue2:uiuc.edu:resource:2088"`, the function returns the following:
```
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
```
### Search with Query

Search with query `<QUERY_STRING>`, with options `<LIMIT>`, offset `<Offset>` and `<ADVANCED>`. Refer to [Globus Search Javascript Documentation](https://globus.github.io/globus-sdk-javascript/functions/_globus_sdk.search.query.get.html) for details of all the optional parameters. 


```js
const response = await globus.search.entry.get(NDEX_ID, {
    query: {
      subject: <SUBJECT>,
      limit: <LIMIT>,
      offset: <OFFSET>,
      advanced: <ADVANCED>
    }
})
```

   For a query string of `'steve'`, limit of `30`, offset of `20`, and advanced is false, the function returns the following:

    {
      "total": 102,
      "gmeta": [ ... ],
      "@datatype": "GSearchResult",
      "@version": "2017-09-01",
      "offset": 20,
      "count": 30,
      "has_next_page": true
    }


### Complete Example Code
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

# Search Using the Globus API

To [search using the Globus API](https://docs.globus.org/api/search/reference/), use an HTTP client like `curl`. It is pre-installed on macOS, Linux, and newer versions of Windows. For public catalogs like HPC-ED, Searching with Globus API does not require a Client ID nor a Client secret; an Index_ID is sufficient.


## Search Format
Globus API parses parts of a URL as input. The URL contains the Index ID and the type of search to be done: entry or query. 

The output of Globus API is in JSON format, but it has no white spacing, newlines, and indentation that make JSON readable. It is recommended to redirect the output to a JSON file and re-format the file in a text editor. 

NOTE: For Windows users experiencing an error with the Port number, use double quotation marks instead of single quotation marks around the URL.

### Entry
To search for an entry with a specific subject, the format is shown below. Here is a detailed [GET Entry API reference](https://docs.globus.org/api/search/reference/get_entry/).

```
curl -XGET 'https://search.api.globus.org/v1/index/<INDEX_ID>/entry?subject=<SUBJECT>'
```

### Query
To search with a query and optional parameters limit, offset, and advanced, the format is shown below. Here is a detailed [GET Query API reference](https://docs.globus.org/api/search/reference/get_query/).

```
curl -XGET 'https://search.api.globus.org/v1/index/<INDEX_ID>/search?q=<QUERY_STRING>&advanced=<ADVANCED>&limit=<LIMIT>&offset=<OFFSET>'
```
Optional parameters are separated by `&` and can be omitted if not needed.


## Special Characters and URL-Encoding

As noted in the Globus API references, all search through Globus API must be URL-encoded. URL encoding, officially known as [percent-encoding](https://en.wikipedia.org/wiki/Percent-encoding), encodes special characters such as `:` and `+` to the valid ASC-II format. 

If you search `today's weather` on Google, you will notice that in the URL, `'` is represented as `%27`. This is an example of URL-encoding we encounter daily. This encoding is necessary because some of these characters may have special meanings. 

To show an example of why this URL-encoding is necessary for Globus, take the query `random&random`. At a glance, this query is not very special and certainly not meaningful. If we put this query in, it will look like this: 

```
curl -XGET '...search?q=random&random&advanced=...'
```

The problem here is that Globus interprets the second `random` as a parameter due to the placement of `&`, and returns an error because `random` is not a parameter for search. If we encode `&` to its URL-encoding `%26`, Globus recognizes it as an encoded character and decodes it internally to search with the query. To avoid similar issues, all special characters are URL-encoded. A full list of encoding can be found [here](https://www.w3schools.com/tags/ref_urlencode.ASP).

To see examples where URL-encoding is used, see examples 1 and 3 below. 

## Search Example

1. Suppose we would like to search for an entry with the subject `urn:ogf:glue2:uiuc.edu:resource:5582`. There are two characters we need to URL-encode: `.` and `:`. The encodings are: 

    Character| Encoding
    ----|-----
    `.` | %2E
    `:` | %3A

    The curl command is:

    ```
    curl -XGET 'https://search.api.globus.org/v1/index/0e8be9d5-99d7-4641-ae43-f72b40bb8a5c/entry?subject=urn%3Aogf%3Aglue2%3Auiuc%2Eedu%3Aresource%3A5582'
    ```

1. Suppose the query is `python` and limit is 2, the command may look like this:
    ```
    curl -XGET 'https://search.api.globus.org/v1/index/0e8be9d5-99d7-4641-ae43-f72b40bb8a5c/search?q=python&limit=2'
    ```

1. Suppose the query string is `Authors:Steve AND Provider_ID:"urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:898"`, which means the search returns entries that belong to Cornell University Center for Advanced Computing and written by Steve. There are several characters we need to URL-encode. The encodings are: 

    Character| Encoding
    ----|-----
    SPACE | %20
    `.` | %2E
    `:` | %3A
    `_` | %5F
    `"` | %22
    `-` | %2D

    The curl command is:
    ```
    curl -XGET 'https://search.api.globus.org/v1/index/0e8be9d5-99d7-4641-ae43-f72b40bb8a5c/search?q=Authors%3ASteve%20AND%20Provider%5FID%3A%22urn%3Aogf%2Eorg%3Aglue2%3Aaccess%2Dci%2Eorg%3Aresource%3Acider%3Ainfrastructure%2Eorganizations%3A898%22&advanced=true&limit=10&offset=0'                      
    ```