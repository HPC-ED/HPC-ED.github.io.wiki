This document lists HPC-ED metadata fields and their vocabularies. Metadata descriptions are versioned and labeled as 

* Alpha in during early development by project partners, 
* Beta when released for community development, and eventually as 
* Production when we are fully deployed in production.

HPC-ED implements the [RDA recommended minimal metadata set](https://www.rd-alliance.org/group/education-and-training-handling-research-data-ig/outcomes/recommendations-minimal-metadata-set) to aid harmonized discovery of learning resources.

## Notes

* Metadata field names are Case Sensitive
* Fields are RDA recommended except when highlighted in GREEN to indicate HPC-ED or Globus extensions
* Field Type “List of Text” indicates that multiple separate Text values can be published
* **Alpha v1 Metadata** is our first metadata definition for project partners to use for initial development and testing, introduced December 2023.

# Metadata Elements

## Elements required by HPC-ED

| Field name | Format type | Content | Example | 
|------------|-------------|---------|---------|
| Title | Text | | Introduction to Slurm |
| URL   | Text | Link to the learning resource | https://en.wikipedia.org/wiki/Slurm_Workload_Manager |
| Resource_URL_Type | Text | [DataCide identifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/), .e.g. ‘URL’ or ‘DOI’ | URL |
| Cost | Text | ‘yes’, ‘no’, ‘maybe’, or a [NVS access restriction label](http://vocab.nerc.ac.uk/collection/L08/current/) | no |
| Language | Text | [ISO639-1 codes](https://www.w3schools.com/tags/ref_language_codes.asp), e.g. ‘en’ for English | en |
| Provider_ID | Text | Metadata publisher and maintainer. The Provider_ID is assigned  (initially by the Univ. of Chicago). Publishers must use their Provider_ID in entries they publish and own. [See Provider_ID](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description/_edit#provider_id)  | urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:111 |


## Elements required by Globus

| Field name | Format type | Content | Example | 
|------------|-------------|---------|---------|
| subject | Text | This is NOT the learning resource subject; see [Subject vocabulary](#subject-vocabulary) | |
| id | Text | Always set to “std” | std |
| visible_to | Text | Always set to list [“public”] | public |


## Elements suggested by HPC-ED (optional)


| Field name | Format type | Content | Example | 
|------------|-------------|---------|---------|
| Abstract | Text | | |
| Version_Date | Datetime | When the learning resource was released in [ISO8601](https://www.w3.org/TR/NOTE-datetime) datetime with timezone, e.g. 2023-11-05T08:15:30-05:00 is November 5, 2023, 8:15:30 am, US Eastern Standard Time. | 2023-11-05T08:15:30-05:00 |
| Authors | List of Text | e.g. [“Author1_First Author1_Last”, “Author2_First Author2_Last”] | ["Susan Mehringer", "Richard Knepper", "Kate Cahill"] |
| Keywords | List of Text | e.g. [“keyword1”, “keyword2”]<br /> See [Keywords](#keywords) | ["parallel", "vector", "thread"] |
| License | Text | Use null or one of these based on <https://choosealicense.com/>: <ul><li>Creative Commons</li><li>MIT</li><li>BSD</li><li>GPL</li><li>GNU</li></ul> | null |
| Learning_Resource_Type | Text | Free text, or a selection from the [DublinCore Learning Resource Type](https://www.dublincore.org/specifications/lrmi/concept_schemes/learningResourceType/) | "Lecture recording" |
| Learning_Outcome | List of Text | Use null or one of these based on Bloom's taxonomy, revised:<ul><li>Remember</li><li>Understand</li><li>Apply</li><li>Analyze</li><li>Evaluate</li><li>Create</li></ul> | "Analyze" |
| Target_Group | List of Text | [Target_Group vocabulary](https://github.com/HPC-ED/HPC-ED.github.io/wiki/Metadata-Description#target_group-vocabulary) | "Research community" |
| Expertise_Level | List of Text | Select one of the following recommended terms:<ul><li>Beginner</li><li>Intermediate</li><li>Advanced</li><li>All</li></ul> | "Intermediate" |
| Rating | Float | Average rating in the 0.0 to 5.0 range, will eventually be an average of the rating by members of the community | |
| Start_Datetime | Datetime | When is/was the live/recorded learning resource event in [ISO8601](https://www.w3.org/TR/NOTE-datetime) datetime with timezone, e.g. 2023-11-05T08:15:30-05:00 is November 5, 2023, 8:15:30 am, US Eastern Standard Time. | |
| Duration | Integer | Recorded, scheduled, or estimated completion minutes | "60" |

### Keywords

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

### Provider_ID

| Provider_ID | Description | 
|------------|-------------|
| [Abstract](urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:898) | Cornell University Center for Advanced Computing | 
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:896 | Kean University |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:856 | San Diego Supercomputer Center |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:352 | Texas Advanced Computing Center |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:897 | University of Chicago |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:833 | ACCESS Support |
| urn:ogf.org:glue2:access-ci.org:resource:cider:infrastructure.organizations:929 | Association of Computing Machines |
