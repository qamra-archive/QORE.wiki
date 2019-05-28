## About this document

This Software Requirement Specification (**SRS** in the rest of the document) is intentionally designed to steer slightly away from the standards defined by IEEE for such documentation, so that it can be easily accessed by archivists, curators, librarians and others with an interest in archiving but who may lack a background that is usually assumed for reading such documents.

It is also expected that these stakeholders would be able to provide suggestions for the improvement of this document.

## Improve this document

There are several ways to suggest changes to this document that all follow the general workflow below:

1. Suggestion capture:
   
   - Create a [*New issue*](https://github.com/qamra-archive/QORE/issues)

2. Suggestion evaluation:
The captured suggestions would be collated and evaluated internally and may:
   - Be accepted and result in an updated version of this document OR
   - Invite more details OR
   - Be incorporated with or without additional changes OR
   - Be rejected with or without clarification/justification

## Common Terminology

Please refer this link for the ubiquitous language used in this document and the project:
[Archival Guide#Essential Terminology](https://qamra.gitbook.io/archival-guide/basic-concepts/essential-terminology)

## Juxtaposition of QORE in the archival workflow

There are 2 alternative paths that can be taken:

### Approach 1:
A stand-alone, in-house system that builds everything from ground-up.  
QORE (QAMRA Core) enables 2 broad categories of functions:
   - Post Digitization document processing.
   - Access to digital artifacts of the archive.

The digital assets/artifacts would reside in disparate storage systems. These could be a relational database like MySQL, a NoSQL Datastore like MongoDb, Graph Database like Neo4j OR an information Pod like the one suggested by the [Solid framework](https://solid.inrupt.com). QORE would abstract the storage system out and would form an access layer on top of it, enabling access to the storage system via a set of GraphQL endpoints (APIs).

In short, QORE defines and implements various kinds of access to the data stores that house the archive.

### Approach 2:
A storage and cataloging system is used for digital document processing, finding aid design, administrative access to the archive's holdings. Several such software are available in the open source eco-system. [Ashley Blewer](https://ashleyblewer.com/) has documented [several such systems](https://docs.google.com/spreadsheets/d/1cXOug3qM0pNNeD_wssiVEv9c0W1Y5I1VDTnSPTk7fb4/edit#gid=0) and broken them down with respect to features.

This system would provide the back-end for the archive's holdings. All these expose an API that would then be used to build a user-facing application on top of it.

Here is a list of possible choices from the ecosystem of archival software:

* DSpace (https://www.dspace.org)
* Islandora (https://Islandora.ca)
* Samvera (https://samvera.org)
* Hydrax (https://hyr.ax)
* CollectiveAccess (https://collectiveaccess.org)


## Functional Specifications

The functional specifications (features) are classified as MAY, MUST, MUST NOT, SHOULD, and SHOULD NOT that are to be interpreted as described in [RFC2119](https://tools.ietf.org/html/rfc2119). This is done to prioritize the feature list and to help carve out a protocol spec at a later stage.

* FEATURE-1A: Privacy
Both, the archived item(s) and the metadata MUST respect the privacy applicable to the item(s) as defined in the policy document.

* FEATURE-1B: Access Levels
Every item, collection MUST fall under one or more of the [Access Levels](#access-levels) defined.

* FEATURE-1C: Privilege Matrix
Access to every item, collection would be restricted as per the various privileges available in the [Privilege Matrix](#privilege-matrix)

## Access Levels
The following access levels define the authorization required to access a digital item through the platform:

### Open Access:

The item, its metadata and other identifying information is available without any authentication requirement. Anonymous actors can interact with objects that have **Open Access** access level.

### Semi-Open Access:

The item, its metadata and/or other identifying information is unavailable to anonymous actors but is available to users who are identified by the system as per the [authentication system](#authentication) used by the platform.

### Restricted Access:

The item, its metadata and/or other identifying information is available only to authenticated actors with privileges required for the particular item. The various [privileges](#privilege-matrix) are outlines later in this document.

## Privilege Matrix
TODO: Add privilege matrix.
Please visit [this document](https://docs.google.com/document/d/1yJ02yTzbZe87gPlC_gu9vL37NefVfHJM5vKQwrp5sEc/edit?usp=sharing) and share your views. This issue tracks the progress: https://github.com/qamra-archive/QORE/issues/3

## Application Boundaries And Core Interfaces

The major application components are:
1. Digital Items Store (DIS):

Stores the digitized copies of the archive's holdings.

2. Metadata Store (MDS):

A store for the metadata associated with the archive's holdings. These could be items that have been digitized or items that do not have a digital copy.

3. QAMRA Core Application (QORE):

This application does 2 important tasks - a) Stitch together the DIS and MDS, referred to together as **Archive**, b) Expose the access controlled **Archive** via a set of GraphQL based APIs for CRUD on DIS/MDS and admin related tasks.

4. Storytelling Front-end Application (Anansi):

The front-end application that consumes **QORE** APIs and enables storytelling using the holdings of the archive.

![Diagram describing core interfaces in the application.](https://github.com/qamra-archive/QORE/blob/master/QORE-Interfaces.svg)