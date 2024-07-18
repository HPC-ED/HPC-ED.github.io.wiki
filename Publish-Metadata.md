# Prerequisites to Publish

Publishers need (1) a Provider_ID and (2) credentials (a Client_ID and a Client_Secret) that are authorized to publish metadata to the HPC-ED catalog.  To obtain these, send an email to hpc-ed-train@gmail.com identifying which institution you will be publishing training metadata for.  During the Alpha testing phase, the credentials you are given may be shared between developers publishing at your institution.  

Python 3 and Python packages (`globus-cli` or `globus-sdk`) must be installed to publish.  [Detailed instructions](#reference) are included below for reference.

Depending on context, these documents may be using the generic term or the globus term command for a given action.
| Generic Term       | Globus Command   |
|--------------------|------------------|
| catalog            | index            |
| search, discover   | search           |
| publish, share     | ingest           |

# Publishing Formats

A JSON document is used to publish information on resources and events to the HPC-ED catalog.  The JSON document is defined by Globus Search, and specifies metadata describing the materials.  Details on the fields in the JSON document can be found in the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description) and the [Globus Search Overview](https://docs.globus.org/api/search/overview/).  

* **Fields required by Globus:** The JSON document includes fields required by Globus that contain identifying information, similar to an address on an envelope.  See *Required by Globus* fields in the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description).

    * The `Subject` field (one of the Globus required fields) represents the unique ID for each published entry.  If an entry is published with a new Subject, it will be added to the catalog, but when an entry is published with a Subject that already exists in the catalog, that entry will be updated/replaced. 

* **Fields required by HPC-ED:** The JSON document also contains fields required by HPC-ED which describe the resource or event you want to add to the catalog.  HPC-ED defined metadata will always appear inside a `content` attribute in Globus Search documents, like this:

      {
          <Globus fields>
          {‘content’:
              <HPC-ED document and fields>
          }
      }

An minimalist JSON document may look like this:
      
      {
          "subject": "urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:898:localid_456",
          "visible_to": ["public"],
          "id": "std",
          "content": {
            "Title": "C++ Essential Training for Career Changers GMetaEntry",
            "URL": "https://www.lynda.com/C-tutorials/C-Essential-Training-Career-Changers/572157-2.html",
            "Resource_URL_Type": "URL",
            "Language": "en",
            "Cost": null,
            "Provider_ID": "urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:898"
          }
      }


Globus Search ingest (`Gingest`) documents have two formats per [GIngest documentation](https://docs.globus.org/api/search/ingest/#gingest):

* GMetaEntry format to publish a *single entry* ([Example](https://raw.githubusercontent.com/HPC-ED/HPC-ED_Catalog-Definition/main/data/example1_gmetaentry.json))
* GMetaList format to publish *multiple entries* ([Example](https://raw.githubusercontent.com/HPC-ED/HPC-ED_Catalog-Definition/main/data/example1_gmetalist.json))


# Publishing Tools and Methods

There are two primary methods and tools available for publishing as shown in this graphic:
1. [Using Globus Search metadata and HPC-ED metadata and the Globus CLI](#Publish-from-the-Command-Line)
1. [Using any metadata and Python with the Python SDK](#publish-with-globus-sdk)

[[https://github.com/HPC-ED/HPC-ED.github.io/blob/main/assets/imgs/Publishing_Methods-n-Tools.png|alt=Publishing Methods & Tools]]


# Publish from the Command Line

To publish from the command line, use Globus CLI. You will need  


### Environment Setup

1. Download Python and Globus CLI.

1. Define environment variables with the `<Client_ID>` and `<Client_Secret>` as described in the prerequisites section.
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


### Prepare a JSON File to Publish

First prepare a JSON file as described earlier in [Publishing Formats](#publishing-formats).  <FILE_NAME> will be used for this file in the example below.   Before running the example commands below, it can be helpful to test your JSON file for syntax errors with a simple tool e.g. <https://jsonlint.com/>.

### Commands to Publish
#### Publish Using the `ingest` Command

* In macOS and Linux:

      $ globus search ingest $INDEX_ID <FILE_NAME>

* In Windows:

      > globus search ingest %INDEX_ID% <FILE_NAME>


#### Check Your Task

The commands shown in these examples are generally performed as background tasks.  The progress of the tasks can be tracked with these commands.  There is a `<TASK_ID>` in the output after issuing one of the commands, or you may find your `<TASK_ID>` by viewing all tasks. You can then view the progress of that task. 

* To view all tasks:

      globus search task list  

* To view the status of a single task:

      globus search task show <TASK_ID>


#### Check Your Entries

After using `ingest` to add a resource to the catalog, then checking that the task has been completed, you can also check the entry by using [ACCESS Operation Search Pilot Portal](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#search-on-the-access-operation-search-pilot-portal) or [search using the Globus CLI](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#search-using-the-globus-cli).  An example below shows how to search for a `<SUBJECT>` in the catalog. `<SUBJECT>` should be replaced with an appropriate string, such as `"urn:ogf:glue2:uiuc.edu:resource:84600"`.

* In macOS and Linux:

      $ globus search subject show $INDEX_ID <SUBJECT>

* In Windows:

      > globus search subject show %INDEX_ID% <SUBJECT>


#### Update an Entry

The "Subject" field in your JSON file contains the unique ID for each published entry.  If you publish an entry with a Subject that already exists in the index, that entry will be replaced with the new entry.

#### Remove One or More Entries

* Delete one entry using the `subject delete` command:  
`<SUBJECT>` should be replaced with an appropriate string, such as `"urn:ogf:glue2:uiuc.edu:resource:84600"`.

    * In macOS and Linux:

          $ globus search subject delete $INDEX_ID <SUBJECT>

    * In Windows:

          > globus search subject delete %INDEX_ID% <SUBJECT>


* Delete one or more entries using the `delete-by-query` command:  
All entries that match the query will be queued for deletion.  `<query_string>` should be replaced with an appropriate string, such as `'Provider_ID:"urn:ogf:glue2:uiuc.edu:provider:64"'`.  Refer to [Globus Search Query](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Search-Metadata-(BETA)#globus-search-query) for details.

    * In macOS and Linux:

          $ globus search delete-by-query -q <query_string> $INDEX_ID

    * In Windows:

          > globus search delete-by-query -q <query_string> %INDEX_ID%




# Publish with Globus SDK

HPC-ED metadata can also be published using Python.  While metadata can be described in a JSON file and be published with Globus CLI, Globus SDK for Python allows publishing metadata that are formatted as Python dictionaries.  With this method, you may load data from any file, convert into appropriate Python dictionaries, and publish to HPC-ED.  Refer to the [Python documentation](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) to learn more about dictionaries.  See [here](https://github.com/HPC-ED/ExampleCode/blob/main/HPC-ED_Publish_Example.py) for the full file of the Python example below. 

### Environment Setup

To publish, import package globus-sdk and assign the required variables.  If you do not have an `INDEX_ID`, follow the first four steps in [Environment setup](#environment-setup) and obtain an `INDEX_ID` you have permission for.  You do not need to continue after getting the `INDEX_ID`.  To protect your credentials, never put this information on GitHub or other public locations. 


```python
import globus_sdk
 
CLIENT_ID     = "..."
CLIENT_SECRET = "..."
INDEX_ID      = "..."
PROVIDER_ID   = "..."
```

Run the following lines exactly as shown to set up a Globus Search client.  `search_client` will be used for all Globus operations.  If you encounter any exceptions or errors, check the variables above are set correctly. 

```python
SCOPES = "urn:globus:auth:scope:search.api.globus.org:ingest urn:globus:auth:scope:search.api.globus.org:search"
confidential_client = globus_sdk.ConfidentialAppAuthClient(CLIENT_ID, CLIENT_SECRET)
cc_authorizer = globus_sdk.ClientCredentialsAuthorizer(confidential_client, SCOPES)
search_client = globus_sdk.SearchClient(authorizer = cc_authorizer)
```

### Prepare an Entry to Publish

Each entry published in the catalog must follow the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description) format. The content of an entry needs to be a Python dictionary, with the keys as HPC-ED metadata fields and the values as the content of the corresponding fields. Create a dictionary variable `content` for the content of an entry.

The keys of the dictionary `content` need to match the metadata fields, including capitalization. The values for each key should be in the correct format type. The section below lists the fields and contents required by HPC-ED, and provides part of an example entry content.

Note: Use `None` for `null` if needed.

```python
content = {}
content['Title']             = "Introduction to Advanced Cluster Architectures"
content['URL']               = "https://cvw.cac.cornell.edu/clusterarch"
content['Resource_URL_Type'] = "URL"
content['Language']          = "en"
content['Cost']              = None
content['Provider_ID']       = PROVIDER_ID
```

The section below lists the fields and content that are optional to HPC-ED but are useful for searching, and provides part of an example entry content. As described in [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-suggested-by-hpc-ed-optional), some fields can be lists of text, such as `Authors` and `Keywords`. 

```python
content['Abstract']               = "Advanced clusters for High Performance ..."
content['Authors']                = ["Chris Myers", "Steve Lantz"]
content['Expertise_Level']        = None
content['Keywords']               = ['processors', 'compiler', 'memory', 'scalability', 'optimization', 'OpenMP', 'Intel Xeon', 'MPI']
content['Learning_Outcome']       = None
content['Learning_Resource_Type'] = "asynchronous online training"
content['License']                = None
content['Target_Group']           = "Researchers"
content['Version_Date']           = "2022-01"
content['Start_Datetime']         = "2022-01"
content['Duration']               = 60
content['Rating']                 = None
```

The section below demonstrates how to make an entry. An entry is also a dictionary, which includes the fields and contents required by Globus and the entry content.  Refer to [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-required-by-globus) for details.

Check the existing catalog subjects to verify that the new entry is not a duplicate; if uploaded, it will overwrite the existing entry.  Refer to [Searching Metadata wiki](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata) for searching for specific metadata.

```python
entry = {}
entry['subject']    = PROVIDER_ID + ':' + "CVW:clusterarch"
entry['id']         = 'std'
entry['visible_to'] = ['public']
entry['content']    = content
```

The final step in data preparation is to indicate if you are publishing one or multiple entries.

 * Publish one entry with `GMetaEntry`:

   ```python
   metadata = {
     'ingest_type': 'GMetaEntry',
     'ingest_data': entry
   }
   ```

 * Publish multiple entries with `GMetaList`:  
   If there is more than one entry, make a list of all the entries. 
   ```python
   entries = [entry1, entry2, entry3, ...]
   metadata = {
     'ingest_type': 'GMetaList',
     'ingest_data': {
       'gmeta': entries
     }
   }
   ```

### Commands to Publish
#### Publish an Entry
To publish, use the `ingest` function:
```python
res_ingest = search_client.ingest(INDEX_ID, metadata)
```
`res_ingest` contains information about the publishing status, such as the acknowledgment from Globus and the task ID. A successful `ingest` returns a `res_ingest` that looks similar to below:
```python
>>> res_ingest
GlobusHTTPResponse({"acknowledged": true, "task_id": "a9cdd88e-0c77-4f42-b0dd-1027378f7a03", "success": true, "num_documents_ingested": 0})
```

#### Check Your Task
The function `ingest` is generally performed as background tasks.  The progress of the tasks can be tracked with these functions.  There is a `<TASK_ID>` in `res_ingest['task_id']`, or you may find your `<TASK_ID>` by viewing all tasks. You can then view the progress of that specific task. 

```python
search_client.get_task(res_ingest['task_id'])
```
Or look up all the tasks with `get_task_list`:
```python
task_list = search_client.get_task_list(INDEX_ID)
for task in task_list["tasks"]:
    search_client.get_task(task["task_id"])
```

#### Search an Entry by Subject
To search if an entry exists, use `get_subject` function to search for the subject in the catalog. Below, the example code searches for the entry that was just published. If an entry with the subject exists, then the return contains the metadata of the entry. Otherwise, a SearchAPIError is returned.

```python
search_client.get_subject(INDEX_ID, entry['subject'])
```

#### Update an Entry
If you publish an entry with a Subject that already exists in the index, the existing entry will be replaced with the new entry.  Update the content of the `entry` dictionary and `ingest` to update.


#### Remove an Entry
To delete one entry, obtain the subject of the entry and run `delete_subject`. There is a `<TASK_ID>` in `res_delete['task_id']` to view the progress of deletion.
```python
res_delete = search_client.delete_subject(INDEX_ID, subject)
```
A successful `delete_subject` returns a `res_delete` that looks similar to below:
```python
>>> res_delete
GlobusHTTPResponse({"acknowledged": true, "task_id": "91260ef3-2c72-442d-a664-6f814db9ddd9", "removed": true})
```


### Python Example
Here is an [example](https://github.com/HPC-ED/hpc-ed-publishing-example-1) for publishing and replacing all the metadata for a single publisher (provider). This example assumes the input includes all your metadata for your organization. It first retrieves all your existing published metadata, then publishes all input metadata, and finally deletes entries you had previously published but were not in your input.

# Reference
## Install Python
 
To publish or search metadata with Globus CLI or Globus SDK for Python, Python 3 is required. You may download the newest version of Python (Python 3.12.4 as of June 2024) [here](https://www.python.org/downloads/).

Once the installation is completed, check if Python is installed properly. Open a Terminal (macOS and Linux) or Command Prompt (Windows), and type the following:

* In macOS and Linux:
  
       $ python --version
       $ python3 --version
  
If Python 3 is installed, at least one of the commands prints out `Python 3.x.x`, and you should remember to use that Python command from now on. For simplicity, these documents will use `python3` as the Python command, so substitute `python` in if needed.

*  In Windows:  

       > py -3 --version  
    
If Python 3 is installed, it should print out `Python 3.x.x`.

## Install Packages
Once Python 3 is successfully installed, install the necessary packages. To publish or search with Globus Command Line, install `globus-cli`. Or, to publish or search with Globus SDK with Python, install `globus-sdk`. You may also want `globus-cli` in case the index ID of your catalog is unknown. Replace `<PACKAGE_NAME>` with a package to install. Then confirm `<PACKAGE_NAME>` is installed with the second command. If a package is not installed, a warning is shown.

Note: there are additional steps for Windows users using Globus Command Line at the end. 

  * In macOS and Linux:

        $ python3 -m pip install <PACKAGE_NAME>
        $ python3 -m pip show <PACKAGE_NAME>
 
  * In Windows:

        > py -3 -m pip install <PACKAGE_NAME>
        > py -3 -m pip show <PACKAGE_NAME>

  * **Extra Steps for Windows with Globus CLI**:  
  A PATH variable should be set after installing `globus-cli` package so that typing `globus` in the Command Prompt directly launches Globus CLI. Without a PATH variable, using Globus CLI requires you to type out the entire path to `globus.exe`. Type the following to see where `globus-cli` is:

        > py -3 -m pip show globus-cli

    This should bring up a message like below.

        Name: globus-cli
        Version: 3.28.3
        Summary: Globus CLI
        Home-page:
        Author:
        Author-email: Stephen Rosen <sirosen@globus.org>
        License:
        Location: C:\Users\me\AppData\Roaming\Python\Python311\site-packages
        Requires: click, cryptography, globus-sdk, jmespath, packaging, requests
        Required-by:

    To set a PATH variable, take the `Location` string, replace `site-packages` with `Scripts`, and then use `setx PATH`. Reference the example below. Restart Command Prompt and type `globus` to confirm PATH set up. A list of commands will be displayed if set up is successful. 

        setx PATH "%PATH%;C:\Users\me\AppData\Roaming\Python\Python311\Scripts"

