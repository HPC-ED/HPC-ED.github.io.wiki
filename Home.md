# HPC‐ED Searching, Publishing, and Metadata

## Introduction

This set of documents covers HPC-ED metadata publishing software tools and methods, with examples.

HPC-ED uses multiple catalogs to support development and testing efforts, each implemented using a specific version of the metadata. We anticipate a single production catalog shared by all collaborators. Catalogs are implemented using Globus Search Indexes. To browse HPC-ED catalogs (Globus Indexes) and their metadata visit:
https://search-pilot.operations.access-ci.org/

In Globus Search publishing is called ingesting documents into an index.

HPC-ED catalogs are public and can be searched without authorized credentials. Publishing requires authorized credentials. We are currently issuing a single publishing (writer) credential to each partner or beta testing institution. A coordinator at each institution is responsible for sharing that credential with other developers writing publishing software. A credential is granted writer access to specific catalogs/indexes. A credential has two parts, a client id and a client secret. Be very careful NOT to store credentials in code that is on GitHub or other public locations.

## About the project 

This project was started when a group of HPC community members got together to discuss how difficult it was to find and share training materials. We created a survey to learn more about how others felt about this issue. The results were very clear that a lot of people had noticed the same issue. You can see the results of the survey here: https://doi.org/10.22369/issn.2153-4136/14/2/4


 
![Survey_interest](https://github.com/HPC-ED/HPC-ED.github.io/assets/9052466/c15dc06d-aace-4b81-a4ad-39768260f2c4)


The HPC-ED project is currently in its pilot phase (as of September 2023) and we’re working to develop the tools to make this federated catalog available to the HPC education & training community.

We are planning to seek continuing funding after our 1-year pilot is over and intend to expand this project accordingly. We hope the community continues to support this project and provide ideas and feedback so we can continue improving the sharing and discovery tools.







## Overview of the proposed process
![Share_Discover](https://github.com/HPC-ED/HPC-ED.github.io/assets/9052466/60279f0d-3414-466b-b341-910ef751b6fd)


## Glossary of terms

Discover

Federated catalog
![Federated_catalog](https://github.com/HPC-ED/HPC-ED.github.io/assets/9052466/848f1cab-e280-4184-989d-39f5fc821fdf)





FAIR

Metadata
 
![Metadata_RDA](https://github.com/HPC-ED/HPC-ED.github.io/assets/9052466/7cdaa718-c0cb-4b14-bad6-82d8c2e37e88)

 



Publish

RESTful API





