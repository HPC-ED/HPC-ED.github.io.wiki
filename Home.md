# HPC-ED Searching, Publishing, and Metadata

## Introduction

This document covers HPC-ED metadata publishing software tools and methods, with examples.

HPC-ED uses multiple catalogs to support development and testing efforts, each implemented using a specific version of the metadata. We anticipate a single production catalog shared by all collaborators. Catalogs are implemented using Globus Search Indexes. To browse HPC-ED catalogs (Globus Indexes) and their metadata visit:
https://search-pilot.operations.access-ci.org/

In Globus Search publishing is called ingesting documents into an index.

HPC-ED catalogs are public and can be searched without authorized credentials. Publishing requires authorized credentials. We are currently issuing a single publishing (writer) credential to each partner or beta testing institution. A coordinator at each institution is responsible for sharing that credential with other developers writing publishing software. A credential is granted writer access to specific catalogs/indexes. A credential has two parts, a client id and a client secret. Be very careful NOT to store credentials in code that is on GitHub or other public locations.

## Searching





