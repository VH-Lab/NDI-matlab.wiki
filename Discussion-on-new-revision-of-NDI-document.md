# Q: What should be part of NDI document core fields, and what should be JSON-style parameter data?

Core fields:

| Property | description | datatype | comments | 
| --- | --- | --- | --- |
| id | A globally unique identifier for the document | ndi_id | Once made, this never changes; even if version is updated. |
| session_id | A globally unique identifier for the experimental session | ndi_id |  Once made, this never changes; even if version is updated. |
| name | A string name for the user | ASCII string | Does not need to be unique. The id, session_id, and version confer uniqueness. (Some subtypes may have conditions for name uniqueness; for example, daq_systems must have a unique name. But this is not a database-level requirement.)|
| type | A string name for the user | ASCII string | Does not need to be unique. |
| datestamp | Time of document creation or modification (that is, it is updated when version is updated) | ISO-8601 date string, time zone must be UTC leap seconds | Human readable. | 
| version | Version of database document | ndi_id | This probably needs to be an ndi_id to help with merging branches where 2 users have modified the same database entry (otherwise, might have two copies of "n+1" that need to be dealt with); ndi_ids sort by time alphabetically, so the time would be a means of differentiating them | 
| depends_on | Lists all documents that this document "depends_on" | An array of structures with entries "name" and "ID" and "version" | 
| class.definition | NDI_definition_location of the definition for this document | | |
| class.validation | NDI_schema_location of the schema validation for this document | | |
| class.name | Name of this document class | | 
| class.property_list_name | String that describes the Property list that is provided by this class | JSON property name string |
| class.version | Version of this class definition | Version number | 
| class.superclasses.definition | Array of NDI_definition_locations of definitions of the superclasses that comprise this document | Array of NDI_definition strings | |
| class.superclasses.version | Array of versions of the superclasses that comprise this document | Array of version strings | |


Other field:

| Property | description | comments |
| --- | --- | --- |
| Properties | JSON data with the other properties of the document | Must have field class.property_list_name for this class and all super classes |


## Meta-behavior:

- A database has a "commit" state; this can be "none" or a unique identifier of a specific commit (ndi_id).
- If a document is deleted, its dependencies must be deleted, too.
- Once a database is "crystallized / committed", then deleting the document just removes it and all its dependent-documents from the commit. (They won't show up in searches or document requests.)

## Discussion:

- **Cross-database reference**: How to do it best? Referencing isn't the problem, but resolving links is.
- **When do we validate?**: On adding to the database? At another step, such as adding to an archive-level database?
- **Dependencies**: How to handle situation where a document that another document depends on is updated to a new version?
- **User-created documents**: If a user creates a document class and make a permissive validator, is there any concern that he/she could fill a database with something dangerous? Clearly, they could fill their own database with garbage, but could they fill other people's databases with garbage? I can't think of a way that they could. An archive could require that the document type and schema be part of a particular distribution.







