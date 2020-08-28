# Q: What should be part of NDI document core fields, and what should be JSON-style parameter data?

Core fields:

| Property | description | comments | 
| --- | --- | --- |
| id | | | 
| session_id | | |
| name | |
| type | |
| datestamp | | |
| version | |
| dependencies | An array of structures with entries "name" and "ID" | | 
| class.definition | URL of the definition for this document | 
| class.validation | URL of the schema validation for this document |
| class.name | | |
| class.property_list_name | | |
| class.version | | | 
| class.superclasses.definitions | URLs of definitions of the superclasses that comprise this document | | 


Other field:

| Property | description | comments |
| --- | --- | --- |
| Properties | JSON data with the other properties of the document | |
