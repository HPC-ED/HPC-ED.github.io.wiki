# Prerequisites to Publish

Publishers need (1) a Provider_ID and (2) credentials (a Client_ID and a Client_Secret) that are authorized to publish metadata to the HPC-ED catalog. To obtain these, send an email to hpc-ed-train@gmail.com identifying which institution you will be publishing training metadata for. During the Alpha testing phase, the credentials you are given may be shared between developers publishing at your institution.  

Python 3 and Python packages (globus-cli, globus-sdk) must be installed to publish.  [Detailed instructions](#reference-install-python-3-on-macos-or-linux) are included below for reference.

We will often use these local terms to refer to Globus terms.
| Local Term         | Globus Term      |
|--------------------|------------------|
| catalog            | index            |
| discover           | search           |
| share, publish     | ingest           |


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

Globus Search ingest (`Gingest`) documents have two formats per [GIngest documentation](https://docs.globus.org/api/search/ingest/#gingest):

* GMetaEntry format to publish a *single entry* ([Example](https://github.com/HPC-ED/HPC-ED_Catalog-Definition/blob/main/data/example1_gmetaentry.json))
* GMetaList format to publish *multiple entries* ([Example](https://github.com/HPC-ED/HPC-ED_Catalog-Definition/blob/main/data/example1_gmetalist.json))


# Publishing Tools and Methods

There are two primary methods and tools available for publishing as shown in this graphic:
1. [Using Globus Search metadata and HPC-ED metadata and the Globus CLI](#Publish-from-the-Command-Line)
1. [Using any metadata and Python with the Python SDK](#publish-with-globus-sdk)

[[https://github.com/HPC-ED/HPC-ED.github.io/blob/main/assets/imgs/Publishing_Methods-n-Tools.png|alt=Publishing Methods & Tools]]


# Publish from the Command Line

To publish from the command line, use Globus CLI. You will need  


### Environment Setup

1. Download Python and Globus CLI.

1. Define environment variables with the Client_ID and Client_Secret as described in the prerequisites section.
     * In macOS and Linux:  
    
            $ export GLOBUS_CLI_CLIENT_ID=<Client_Id>  
            $ export GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>  

     * In Windows:

            > set GLOBUS_CLI_CLIENT_ID=<Client_Id>  
            > set GLOBUS_CLI_CLIENT_SECRET=<Client_Secret>

1. With credentials set, you now can see indexes, or catalogs, you have access to. You may only publish to indexes you are either a writer or an owner of. List available indexes (for macOS, Linux, and Windows):

            globus search index list

1. This should bring up a message like below.

        Index ID                             | Display Name     | Status | Permissions
        ------------------------------------ | ---------------- | ------ | -----------
        c1b60556-b9d3-4c2a-a2e1-e297c079abbf | Globus Tutorials | open   | writer     
        0e8be9d5-99d7-4641-ae43-f72b40bb8a5c | HPC-ED Alpha v1  | open   | owner
        …

1. Define an environment variable INDEX_ID with the Index ID of the catalog you want to publish to.

   * In macOS and Linux:

            $ export INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c

   * In Windows:

            > set INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c


### Commands used to Publish

First prepare a JSON file as described earlier in [Publishing Formats](#publishing-formats). <FILE_NAME> will be used for this file in the example below.  Before running the example commands below, it can be helpful to test your JSON file for syntax errors with a simple tool e.g. <https://jsonlint.com/>.

#### Publish using the `ingest` command

* In macOS and Linux:

        $ globus search ingest $INDEX_ID <FILE_NAME>

* In Windows:

        > globus search ingest %INDEX_ID% <FILE_NAME>


#### Check your task

The commands shown in these examples are generally performed as background tasks. You can track the progress of tasks with these commands. You will find a <TASK_ID> in the output after issuing one of the commands, or you may find your <TASK_ID> by viewing all tasks. You then can view the progress of that task. 

* To view all tasks:

        globus search task list  

* To view the status of a single task:

        globus search task show <TASK_ID>


#### Check your entries

After using `ingest` to add a resource to the catalog, then checking that the task has completed, you can also check the entry by using [ACCESS Operation Search Pilot Portal](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#search-on-the-access-operation-search-pilot-portal) or [search using the Globus CLI](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#search-using-the-globus-cli). An example below shows how to search for a &lt;SUBJECT&gt; in the catalog. &lt;SUBJECT&gt; should be replaced with an appropriate string, such as "urn:ogf:glue2:uiuc.edu:resource:84600".

* In macOS and Linux:

        $ globus search subject show $INDEX_ID <SUBJECT>

* In Windows:

        > globus search subject show %INDEX_ID% <SUBJECT>


#### Update an entry

The "Subject" field in your JSON file contains the unique ID for each published entry. If you publish an entry with a Subject that already exists in the index, that entry will be replaced with the new entry.

#### Remove one or more entries

* Delete one entry using the `subject delete` command:  
&lt;SUBJECT&gt; should be replaced with an appropriate string, such as "urn:ogf:glue2:uiuc.edu:resource:84600".

    * For macOS and Linux:

            $ globus search subject delete $INDEX_ID <SUBJECT>

    * For Windows:

            > globus search subject delete %INDEX_ID% <SUBJECT>


* Delete one or more entries using the `delete-by-query` command 
With this command, all entries that match the query will be queued for deletion. &lt;query_string&gt; should be replaced with an appropriate string, such as 'Provider_ID:"urn:ogf:glue2:uiuc.edu:provider:64"'. Refer to [HPC-ED Query](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata#Input-Query) for details.

    * For macOS and Linux:

            $ globus search delete-by-query -q <query_string> $INDEX_ID

    * For Windows:

            > globus search delete-by-query -q <query_string> %INDEX_ID%




# Publish with Globus SDK

HPC-ED Metadata can also be published using Python. While Metadata can be stored in a JSON files and be published with Globus CLI, Globus Python SDK allows publishing one or more entries that are stored as Python dictionaries. With this method, you may load data from any file, convert it into appropiate Python dictionaries, and publish to HPC-ED catalogs. Refer to the [Python documentation](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) to learn more about dictionaries.

### Environment Setup

To publish, import package 'globus-sdk' and assign some variables with credentials, Provider ID, and Index ID. If you do not have an Index ID, follow the first four steps in [Environment setup](#environment-setup) and obtain an Index ID that you have permissions for. You do not need to continue after getting the Index ID. To protect your credentials, never put this file on GitHub or other public locations. 

```python
import globus_sdk
 
CLIENT_ID     = "..."
CLIENT_SECRET = "..."
INDEX_ID      = "..."
PROVIDER_ID   = "..."
```

Enter the following exactly as shown to set up a client for Globus Search API. `search_client` will be used for all HPC-ED catalog commands. If you encounter any exceptions or errors, check the varibles above are set correctly. 

```python
SCOPES = "urn:globus:auth:scope:search.api.globus.org:ingest urn:globus:auth:scope:search.api.globus.org:search"
confidential_client = globus_sdk.ConfidentialAppAuthClient(CLIENT_ID, CLIENT_SECRET)
cc_authorizer = globus_sdk.ClientCredentialsAuthorizer(confidential_client, SCOPES)
search_client = globus_sdk.SearchClient(authorizer = cc_authorizer)
```

### Make an entry

Each entry to be published in the catalog must be in a very specific format. The content of the entry is the [HPC-ED Metadata fields](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-required-by-hpc-ed). They should match the fields exactly, including capitalization. The value of your entry should follow HPD-ED metadata descriptions. This section below lists the fields and content required by HPC-ED. 

```python
entry_content = {}
entry_content['Title'] = "Xeon Scalable Processors"
entry_content['URL'] = "https://cvw.cac.cornell.edu/clusterarch/xeon/index"
entry_content['Resource_URL_Type'] = "URL"
entry_content['Language'] = "en"
entry_content['Cost'] = None
entry_content['Provider_ID'] = PROVIDER_ID
```

This section below lists the fields and content that are optional to HPC-ED but provide context to the metadata. Note that some fields can have lists as described, such as `Authors` and `Target_Group`. Refer to [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-required-by-hpc-ed) for suggested fields.
```python
entry_content['Abstract'] = "Intel Xeon Scalable Processors, ..."
entry_content['Authors'] = ["Chris Myers", "Steve Lantz"]
entry_content['Expertise_Level'] = "Intermediate"
entry_content['Keywords'] = ["cluster", "hpc-cluster-architecture"]
entry_content['Learning_Outcome'] = "Understand"
entry_content['Learning_Resource_Type'] = "supporting document"
entry_content['License'] = None
entry_content['Target_Group'] = "Researchers"
entry_content['Version_Date'] = "2024-04-01T00:00:00-05:00"
entry_content['Start_Datetime'] = "2021-02-01T00:00:00-05:00"
entry_content['Duration'] = 40
entry_content['Rating'] = 5.0
```


To complete the entry, create another dictionary as instructed below, with the exact same fields and content. Refer to [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-required-by-globus) for required fields and contents by Globus. It is recommended to search through existing subjects to verify the entry you are about to publish does not exist in the catalog already. Refer to [Searching Metadata wiki](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata) to see how to search for specific metadata.
```python
entry = {
 'subject': PROVIDER_ID + ':' + "clusterarchXeon001"
 'id': None
 'visible_to': ['public']
 'content': content
}
```

The next step is to prepare the dictionary that will be published into the index. If there is one entry to ingest, create `ingest_data` with `ingest_type` of `GMetaEntry`:
```python
ingest_data = {
 'ingest_type': 'GMetaEntry',
 'ingest_data': entry
}
```

If you want to publish multiple entries at once, create a list to hold all the entries and create `ingest_data` with `ingest_type` of `GMetaList`:
```python
ingest_entries = [entry1, entry2, entry3, ...]
ingest_data = {
 'ingest_type': 'GMetaList',
 'ingest_data': {
 'gmeta': ingest_entries
 }
}
```
### Publish an entry

```python
res_ingest = search_client.ingest(INDEX_ID, ingest_data)
```
`res_ingest` contains information about the status of publishing, such as if Globus acknowledged the ingest and the task ID. A successful ingest returns a `res_ingest` that looks similar to below:
```python
GlobusHTTPResponse({"acknowledged": true, "task_id": "a9cdd88e-0c77-4f42-b0dd-1027378f7a03", "success": true, "num_documents_ingested": 0})
```

### Check your task
The command shown in publish is generally performed as background tasks. You can track the progress of tasks with these commands. You will find a `<TASK_ID>` in `res_ingest['task_id']`, or you may find your <TASK_ID> by viewing all tasks. You then can view the progress of that specific task. 

```python
search_client.get_task(res_ingest['task_id'])
```

Or look up all the tasks
```python
task_list = search_client.get_task_list(INDEX_ID)
for task in task_list["tasks"]:
    search_client.get_task(task["task_id"])
```

### Update an entry

If you publish an entry with a Subject that already exists in the index, that entry will be replaced with the new entry. Update the content of the `entry` dictionary, confirm the changes, then re-ingest to update.

### Remove one or more entries
To delete one entry, obtain the subject of the desired metadata and do the following. You will find a `<TASK_ID>` in `res_delete['task_id']` to view the progress of that specific task.
```python
res_delete = search_client.delete_subject(INDEX_ID, subject)
```
A successful delete returns a `res_delete` that looks similar to below:
```python
GlobusHTTPResponse({"acknowledged": true, "task_id": "91260ef3-2c72-442d-a664-6f814db9ddd9", "removed": true})
```


### Python example
Here is an [example](https://github.com/HPC-ED/hpc-ed-publishing-example-1) for publishing and replacing all the metadata for a single publisher (provider). This example assumes the input includes all your metadata for your organization. It first retrieves all your existing published metadata, then publishes all input metadata, and finally deletes entries you had previously published but were not in your input.


### Reference: Install Python
 
To publish with Globus CLI or with Globus SDK for Python, Python 3 is required. You may download the newest version of Python (Python 3.12.4 as of June 2024) [here](https://www.python.org/downloads/).

Once the installation is completed, check if Python is installed properly. Open a Terminal (macOS and Linux) or Command Prompt (Windows), and type the following:

* Python: macOS and Linux
  
       $ python --version
       $ python3 --version  
  
If Python 3 is installed, at least one of the commands prints out 'Python 3.x.x', and you should remember to use that Python command from now on. For simplicity, this wiki page will use 'python3' as the default command, so substitute 'python' in if needed.

*  Python: Windows  

       > py -3 --version  
    
If Python 3 is installed, it should print out 'Python 3.x.x'.

### Reference: Install Packages
Once Python 3 is successfully installed, install the necessary packages. For either publishing methods, 'globus-cli' is needed, and 'globus-sdk' is only needed for publishing with Python SDK. Replace <PACKAGE_NAME> with a package to install. Then confirm <PACKAGE_NAME> is installed with the second command. If a package is not installed, a warning is shown.

  * Packages: macOS and Linux

        $ python3 -m pip install <PACKAGE_NAME>  
        $ python3 -m pip show <PACKAGE_NAME>
 
  * Packages: Windows

        > py -3 -m pip install <PACKAGE_NAME>  
        > py -3 -m pip show <PACKAGE_NAME>
