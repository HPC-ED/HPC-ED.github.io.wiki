# Searching tools and methods

There are five tools or methods to search and display HPC-ED metadata as shown in this graphic:

[[https://github.com/HPC-ED/HPC-ED.github.io/blob/main/assets/imgs/Search_Methods-n-Tools.png|alt=Search Methods & Tools]]

1. [Search on the ACCESS Operations Search Pilot Portal](#search-on-the-access-operation-search-pilot-portal)
1. [Search using the Globus CLI](#search-using-the-globus-cli) (Command Line Interface)
1. [Search using the Globus Python SDK](#search-using-the-globus-python-sdk) (Software Development Kit)
1. [Search using the Globus SDK for Javascript](#search-using-the-globus-sdk-for-javascript) (Software Development Kit)
1. [Search using the Globus API](#search-using-the-globus-api)

NOTE: The Globus CLI, Python SDK, and Java (script) SDK all use the Globus API. Globus API documentation includes information useful when using any of the software tools.

HPC-ED defined metadata will always appear inside a `content` attribute in Globus Search documents.

Globus Search document search results are in the [GSearchResult schema](https://docs.globus.org/api/search/reference/get_query/#gsearchresult). For example:

<pre><code>{
  "@datatype": "GSearchResult",
  "@version": "2017-09-01",
  "count": 4,
  "gmeta": [
    {
      "@datatype": "GMetaResult",
      "@version": "2019-08-27",
      "entries": [
        {
          "content": {
            &lt;<b>HPC-ED-METADATA</b>&gt;
          }
        }
      ]
    }
  ]
}</code></pre>

## Search on the ACCESS Operation Search Pilot Portal ##

The ACCESS Operations Search [Pilot Portal](https://search-pilot.operations.access-ci.org/) is built using the [Django Globus Portal Framework (DGPF)](https://github.com/globus/django-globus-portal-framework).

## Search using the Globus CLI

To search from the command line use the [Globus CLI](https://docs.globus.org/cli/). All Globus Search CLI commands start with "globus search".

**Setup**

Install the Globus CLI as detailed at <https://docs.globus.org/cli/>.

1. List available indexes:

        $ globus search index list
        Index ID                             | Display Name     | Status | Permissions
        ------------------------------------ | ---------------- | ------ | -----------
        c1b60556-b9d3-4c2a-a2e1-e297c079abbf | Globus Tutorials | open   | writer     
        0e8be9d5-99d7-4641-ae43-f72b40bb8a5c | HPC-ED Alpha v1  | open   | owner
        …

1. Define an environment variable with the INDEX ID of the catalog you want to search:

        $ export INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c

1. Display summary or all information about the index you are searching:

        $ globus search index show $INDEX_ID
        Index ID:     0e8be9d5-99d7-4641-ae43-f72b40bb8a5c
        Display Name: HPC-ED Alpha v1
        Status:       open

        $ globus search index show $INDEX_ID -F JSON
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
        
1. Commands

 Note that commands that return multiple entries have a default limit of 10, which can be changed using a command line parameter.  

 * Search using a simple query.  
 
        $ globus search query $INDEX_ID -q \*
        Text output for queries only shows the 'subject' which identifies each document.
        For more complete output, use `--format JSON`
        urn:ogf:glue2:uiuc.edu:resource:89139
        urn:ogf:glue2:uiuc.edu:resource:2088
        urn:ogf:glue2:uiuc.edu:resource:3835
        urn:ogf:glue2:uiuc.edu:resource:87713
        urn:ogf:glue2:uiuc.edu:resource:88941
        urn:ogf:glue2:uiuc.edu:resource:1648
        urn:ogf:glue2:uiuc.edu:resource:88942
        urn:ogf:glue2:uiuc.edu:resource:5010
        urn:ogf:glue2:uiuc.edu:resource:6604
        urn:ogf:glue2:uiuc.edu:resource:94192
        
 * Search for a specific Subject
 
        $ globus search subject show $INDEX_ID "urn:ogf:glue2:uiuc.edu:resource:2088"
        {
          "content": {
            <HPC-ED-METADATA>
        },
          "entry_id": null,
          "matched_principal_sets": []
        }

 * Display all search command options
 
        $ globus search query -h       
        Usage: globus search query [OPTIONS] INDEX_ID

          Query a Globus Search Index by ID using either a simple query string, or a complex query document. At least one of `-q` or `--query-document` must be provided.

        …

 

## Search using the Globus Python SDK

To [search from a Python program](https://globus-sdk-python.readthedocs.io/en/stable/services/search.html) install and use the [Globus Python SDK](https://globus-sdk-python.readthedocs.io/en/stable/).

## Search using the Globus SDK for Javascript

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

## Search using the Globus API

To [search using the Globus API](https://docs.globus.org/api/search/reference/) use an HTTP client like `curl`.


