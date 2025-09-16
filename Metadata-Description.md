This document lists HPC-ED metadata fields and their vocabularies. Metadata descriptions are versioned and labeled as 

* **Alpha** during early development by project partners, 
* **Beta** when released for community development, and eventually as 
* **Production** when we are fully deployed in production.

HPC-ED implements the [RDA recommended minimal metadata set](https://zenodo.org/records/6769695) to aid harmonized discovery of learning resources.

## Notes

* Metadata field names are Case Sensitive
* Field Type “List of Text” indicates that multiple separate Text values can be published
* **Alpha v1 Metadata** is our first metadata definition for project partners to use for initial development and testing, introduced December 2023.

# Metadata Fields

## Fields required by HPC-ED

| Field name | Format type | Content | Example | 
|------------|-------------|---------|---------|
| Title | Text | | Introduction to Slurm |
| URL | Text | Link to the learning resource | https://en.wikipedia.org/wiki/Slurm_Workload_Manager  (recommended: make the url a link)|
| Resource_URL_Type | Text | [DataCide identifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/), .e.g. ‘URL’ or ‘DOI’ | URL |
| Language | Text | [ISO639-1 codes](https://www.w3schools.com/tags/ref_language_codes.asp), e.g. ‘en’ for English | en |
| Cost | Text | ‘yes’, ‘no’, ‘maybe’, or a [NVS access restriction label](http://vocab.nerc.ac.uk/collection/L08/current/) | no |
| Provider_ID | Text | Metadata publisher and maintainer. See [Provider_ID Vocabulary](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description/#provider_id-vocabulary)  | urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:111 |


## Fields required by Globus

| Field name | Format type | Content | Example | 
|------------|-------------|---------|---------|
| subject | Text | This is NOT the learning resource subject; see [Subject vocabulary](#subject-vocabulary) | urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:111:local_id_1 |
| id | Text | Always set to “std” | std |
| visible_to | Text | Always set to list [“public”] | public |


## Fields suggested by HPC-ED (optional)


| Field name | Format type | Content | Example | 
|------------|-------------|---------|---------|
| Abstract | Text | | |
| Authors | List of Text | List of author names in "<First name Last name>" format | ["Susan Mehringer", "Richard Knepper", "Kate Cahill"] |
| Expertise_Level | List of Text | Select one of the following recommended terms:<ul><li>Beginner</li><li>Intermediate</li><li>Advanced</li><li>All</li></ul> | "Intermediate" |
| Keywords | List of Text | List of keywords. See [Keywords](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#keywords-vocabulary) | ["parallel", "vector", "thread"] |
| Learning_Outcome | Text | list skills or knowledge students will gain, e.g. understand parallel programming concepts for both shared and distributed memory, or know the steps required to run a batch job on a cluster using Slurm. | "Understand Parallel Programming Concepts for Shared Memory" |
| Learning_Resource_Type | Text | Free text, or a selection from the [DublinCore Learning Resource Type](https://www.dublincore.org/specifications/lrmi/concept_schemes/learningResourceType/) | "Lecture recording" |
| License | Text | License for the educational item itself.<br>Use null or one of these based on <https://choosealicense.com/>: <ul><li>Creative Commons</li><li>MIT</li><li>BSD</li><li>GPL</li><li>GNU</li></ul> | null |
| Target_Group | List of Text | [Target_Group vocabulary](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#target_group-vocabulary) | "Research community" |
| Version_Date | Datetime | when is/was the learning resource released in [ISO8601](https://www.w3.org/TR/NOTE-datetime) datetime with timezone | |
| Start_Datetime | Datetime | When is/was the live/recorded learning resource event in [ISO8601](https://www.w3.org/TR/NOTE-datetime) datetime with timezone | 2023-11-05T08:15:30-05:00 for November 5, 2023, 8:15:30 am, US Eastern Standard Time |
| Duration | Integer | Recorded, scheduled, or estimated completion minutes | 60 |
| Rating | Float | Average rating in the 0.0 to 5.0 range, will eventually be an average of the rating by members of the community | 2.1 |

### Keywords Vocabulary

The list of [ACCESS Tags](https://support.access-ci.org/tags) is a good place to start.

### Subject Vocabulary

IMPORTANT: This field is NOT HPC-ED metadata or the subject of the learning resource. This field is required by Globus Search and contains the globally unique ID of each entry. It is generally not for human consumption and not displayed in search results. It is used by software as the unique key for an entry.

HPC-ED catalogs will use Subject values of the form:

    <Provider_ID>:<unique_id_at_provider>

A provider or publisher may pick any <unique_id_at_provider> value they wish. A unique local ID from a local training catalog would be ideal, but a randomly generated UUID, or some other value may be used. When publishing data, this value determines whether an entry is new or being updated, i.e. a published Subject updates the entry with that Subject in the catalog.

### Target_Group Vocabulary

Enter null, free text, or preferably one of the following terms to improve discoverability:

* Researchers
* Research groups
* Research communities
* Research projects
* Research networks
* Research managers
* Research organizations
* Student
* Innovators
* Providers
* Funders
* Research Infrastructure Managers
* Resource Managers
* Publishers
* Other

### Provider_ID Vocabulary

The Provider_ID is assigned by request; send email to hpc.edu.train@gmail.com. Publishers must use their Provider_ID in entries they publish and own.

| Provider_ID | Description | 
|------------|-------------|
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:833 | ACCESS Support |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:929 | Association of Computing Machines |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:898 | Cornell University Center for Advanced Computing | 
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:1028 | Florida State University |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:896 | Kean University |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:1688 | Ohio Supercomputer Center |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:856 | San Diego Supercomputer Center |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:352 | Texas Advanced Computing Center |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:897 | University of Chicago |
