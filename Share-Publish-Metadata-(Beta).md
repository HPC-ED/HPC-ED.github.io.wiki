# Prerequisites to Publish

Publishers need (1) a Provider_ID and (2) credentials (a Client_ID and a Client_Secret) that are authorized to publish metadata to the HPC-ED catalog. To obtain these, send an email to hpc-ed-train@gmail.com identifying which institution you will be publishing training metadata for. During the Alpha testing phase, the credentials you are given may be shared between developers publishing at your institution.  

Python 3 must be installed to publish.  [Detailed instructions](#reference-install-python-3-on-macos-or-linux) are included below for reference.

# Publishing Formats

A JSON document is used to publish information on resources and events to the HPC-ED catalog.  The JSON document is defined by Globus Search, and specifies metadata describing the materials.  Details on the fields in the JSON document can be found in the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description) and the [Globus Search Overview](https://docs.globus.org/api/search/overview/).

* **Fields required by Globus:** The JSON document includes fields required by Globus that contain identifying information, similar to an address on an envelope.  See *Required by Globus* fields in the [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description).
    * The `Subject` field (one of the Globus required fields) represents the unique ID for each published entry.  If an entry is published with a new Subject, it will be added to the index, but when an entry is published with a Subject that already exists in the index, that entry will be updated/replaced. 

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



# Publishing tools and methods

There are two primary methods and tools available for publishing as shown in this graphic:
1. Using Globus Search metadata and HPC-ED metadata and the Globus CLI
1. Using any metadata and Python with the Python SDK.

[[https://github.com/HPC-ED/HPC-ED.github.io/blob/main/assets/imgs/Publishing_Methods-n-Tools.png|alt=Publishing Methods & Tools]]




# Publish from the Command Line

To publish from the command line, use Globus CLI. You will need  

### Environment Setup

1. Define environment variables with the Client_ID and Client_Secret as described in the prerequisites section.
     * In macOS and Linux:  
    
            $ export GLOBUS_CLI_CLIENT_ID="<Client_Id>"  
            $ export GLOBUS_CLI_CLIENT_SECRET="<Client_Secret>"  

     * In Windows:

            > set GLOBUS_CLI_CLIENT_ID="<Client_Id>"  
            > set GLOBUS_CLI_CLIENT_SECRET="<Client_Secret>"

1. With credentials set, you now can see indexes you have access to. You may only publish to indexes you are either a writer or an owner of. List available indexes (for macOS, Linux, and Windows):

            globus search index list

1. This should bring up a message like below.

        Index ID                             | Display Name     | Status | Permissions
        ------------------------------------ | ---------------- | ------ | -----------
        c1b60556-b9d3-4c2a-a2e1-e297c079abbf | Globus Tutorials | open   | writer     
        0e8be9d5-99d7-4641-ae43-f72b40bb8a5c | HPC-ED Alpha v1  | open   | owner
        …

1. Define an environment variable with the INDEX_ID of the catalog you want to publish to.

    * For macOS and Linux:

            $ export INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c

    * For Windows:

            > set INDEX_ID=0e8be9d5-99d7-4641-ae43-f72b40bb8a5c



### Commands used to Publish

First prepare a JSON file as described earlier in [Publishing Formats](#publishing-formats).  <FILE_NAME> will be used for this file in the example below.  Before running the example commands below, it can be helpful to test your JSON file for syntax errors with a simple tool e.g. <https://jsonlint.com/>.

#### Publish using the `ingest` command

* For macOS and Linux:

        $ globus search ingest $INDEX_ID <FILE_NAME>

* For Windows:

        > globus search ingest $%INDEX_ID% <FILE_NAME>



#### Check your task

The commands shown in these examples are generally performed as background tasks. You can track the progress of tasks with these commands. After issuing one of the commands, first view all tasks to find your <TASK_ID>, then you can view just that task.

* To view all tasks:

        globus search task list  

* To view the status of a single task:

        globus search task show <TASK_ID>

#### Check your entries

After using `ingest` to add a resource to the catalog, then checking that the task has completed, you can also check the entry by ENTER TWO WAYS TO CHECK ENTRIES HERE

#### Updating an entry

The "Subject" field in your JSON file contains the unique ID for each published entry.  If you publish an entry with a Subject that already exists in the index, that entry will be replaced with the new entry.

#### Removing one or more entries

* Delete one entry using the `subject delete` command

&lt;subject&gt; should be replaced with an appropriate string, such as "urn:ogf:glue2:uiuc.edu:resource:84600".

    * For macOS and Linux:

            $ globus search subject delete $INDEX_ID "<subject>"

    * For Windows:

            > globus search subject delete %INDEX_ID% "<subject>"

* Delete one or more entries using the `delete-by-query` command 
With this command, all entries that match the query will be queued for deletion. &lt;query_string&gt; should be replaced with an appropriate string, such as "Provider_ID:urn:ogf:glue2:uiuc.edu:provider:64".    

    * For macOS and Linux:

            $ globus search delete-by-query -q <query_string> $INDEX_ID

    * For Windows:

            > globus search delete-by-query -q <query_string> %INDEX_ID%






## Publish using the Python SDK

While HPC-ED Metadata can be ingested with Globus Command Line and JSON files, there is an alternative ingesting option with the Python package globus-sdk. In the previous steps, you should already have installed Python 3 and globus-sdk. 

To start, prepare your credentials (Client_ID, Client_Secret, and Provider_ID) and obtain the INDEX_ID, which indicates the index you will publish to. You can get INDEX_ID either from your collaborators or by following the instructions in (Environment-Setup). You just need to follow instructions until you obtain the INDEX_ID, so continuing past step 5 is not necessary. 

Python can either be run interactively as an interpreter or by running a Python file. Type ‘python3’ (macOS and Linux) or 'py -3' (Windows) in your terminal to start an interactive session. Note that for an interactive session, commands are executed immediately after hitting return and are executed one at a time. To run a Python as a script, complete a script by following the steps below, save it with a .py extension, and type ‘python3 filename.py’ (macOS and Linux) or 'py -3 filename.py' (Windows). This will execute all commands in the file, and stop if there are errors. We recommend trying the interactive mode first to understand the procedure, then publishing with a script.

First, you must import the package you downloaded as well as set up your credentials as your variables. To protect your credentials, you should not save this file on GitHub or other public locations. The variables you should create and set with your credentials are CLIENT_ID, CLIENT_SECRET, INDEX_ID, and PROVIDER_ID. You should also set the SCOPES variable but do not change its content.

```
import globus_sdk
 
CLIENT_ID = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
CLIENT_SECRET = "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy"
INDEX_ID = "zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz"
PROVIDER_ID = "urn:ogf:glue2.access-ci.org:organization:unknown.org"
 
SCOPES = "urn:globus:auth:scope:search.api.globus.org:ingest urn:globus:auth:scope:search.api.globus.org:search"
```

Type the following to set up a search client for ingesting and deletion. If you encounter any exceptions or errors, please re-confirm that the information you have entered above is correct or contact the administrator. 

```
confidential_client = globus_sdk.ConfidentialAppAuthClient(CLIENT_ID, CLIENT_SECRET)
cc_authorizer = globus_sdk.ClientCredentialsAuthorizer(confidential_client, SCOPES)
search_client = globus_sdk.SearchClient(authorizer = cc_authorizer)
```

Each entry to be ingested into the index must be in the form of a Python dictionary. Refer to this [Python documentation](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) to learn more about dictionaries. The keys of your entry dictionaries (or metadata fields) should be the same as below, including capitalization. The value of your entry dictionaries (or metadata contents) should follow HPD-ED metadata descriptions. Please refer to [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-required-by-hpc-ed) for required fields and contents by HPC-ED. This section below lists the mandatory fields and content and demonstrates an example entry. 

```
entry_content = {}
entry_content['Title'] = "Xeon Scalable Processors"
entry_content['URL'] = "https://cvw.cac.cornell.edu/clusterarch/xeon/index"
entry_content['Resource_URL_Type'] = "URL"
entry_content['Language'] = "en"
entry_content['Cost'] = None
entry_content['Provider_ID'] = PROVIDER_ID
```

This section below lists the mandatory fields and content and demonstrates an example entry. Some fields can be a list, such as 'Authors' and 'Target_Group'. Refer to [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-required-by-hpc-ed) for suggested fields.
```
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

To complete the entry, you should create another dictionary as instructed below, with the following fields and content. The fields 'id' and 'visible_to' must be None and ‘public’, respectively. Subject should be the PROVIDER_ID, followed by a colon, and a local id that references this entry subject. Refer to [HPC-ED Metadata Description](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#fields-required-by-globus) for required fields and contents by Globus. You should search through existing subjects to verify the entry you are about to ingest does not exist in the index already. Refer to [Searching Metadata wiki](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata) to see how to search for specific metadata.
```
entry = {
 'subject': PROVIDER_ID + ':' + "clusterarchXeon001"
 'id': None
 'visible_to': ['public']
 'content': content
}
```

The next step is to prepare the dictionary that Globus will ingest into the index. If you only have one entry to ingest, create ingest_data:
```
ingest_data = {
 'ingest_type': 'GMetaEntry',
 'ingest_data': entry
}
```

If you want to ingest multiple entries at once, create a list to hold all the entries and set up a dictionary by following the steps below:
```
ingest_entries = [entry1, entry2, entry3, ...]
ingest_data = {
 'ingest_type': 'GMetaList',
 'ingest_data': {
 'gmeta': ingest_entries
 }
}
```

Finally, with everything set up, you are ready to ingest the entry or entries into the index. 
```
res_ingest = search_client.ingest(INDEX_ID, ingest_data)
```

To delete a subject from the index, obtain the subject of the metadata by referring to [Searching Metadata](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Searching-Metadata) to see how to search for specific metadata. With the subject obtained, do:
```
res_delete = search_client.delete_subject(INDEX_ID, subject)
```

When you ingest/delete, the commands are generally performed as background tasks. You can track the progress of specific tasks with these commands.

```
search_client.get_task(res_ingest['id'])
```

Or look up all the tasks
```
task_list = search_client.get_task_list(INDEX_ID)
for task in task_list["tasks"]:
    search_client.get_task(task["task_id"])
```


Here is an [example](https://github.com/HPC-ED/hpc-ed-publishing-example-1) for publishing and replacing all the metadata for a single publisher (provider). This example assumes the input includes all your metadata for your organization. It first retrieves all your existing published metadata, then publishes all input metadata, and finally deletes entries you had previously published but were not in your input.

Using both the Globus CLI and Globus SDK you can publish individual items, batches, or your entire set of metadata as in the above example.

## Reference: Install Python 3 on macOS or Linux
 
To publish with Globus CLI or with Globus SDK for Python, Python 3 must be first installed. You may download the newest version of Python (Python 3.12.4 as of June 2024) [here](https://www.python.org/downloads/).

Once the installation is completed, check if Python is installed properly. Open a terminal (macOS and Linux) or Command Prompt (Windows), and type the following:


#### Python: macOS and Linux
```
$ python --version
$ python3 --version
```
If Python 3 is installed, then at least one of the commands prints out 'Python 3.x.x', and you should remember to use that Python command. For simplicity, this tutorial will use 'python3' as the default command going forward, so substitute 'python' in as needed.

#### Python: Windows
```
> py -3 --version
```
If Python 3 is installed, then it should print out 'Python 3.x.x'.

## Packages
Once Python 3 is successfully installed, you can now install the necessary packages.

#### Packages: macOS and Linux
```
$ python3 -m pip install globus-cli globus-sdk
```

Confirm 'globus-cli' and 'globus-sdk' are installed with the commands below. If a package is not installed, a warning will be shown.
```
$ python3 -m pip show <package_name>
```
#### Packages: Windows
```
> py -3 -m pip install globus-cli globus-sdk
```

Confirm 'globus-cli' and 'globus-sdk' are installed with the command below. If a package is not installed, a warning will be shown.
```
> py -3 -m pip show <package_name>
```


