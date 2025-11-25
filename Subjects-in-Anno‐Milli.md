## Subjects seeding from LCSH
We are currently seeding the subjects' library from the Library of Congress. The seeded subjects are stored with the source = "lcsh".
Subjects Download link (we are using the JSONLD format inside the Bulk-Download section): https://id.loc.gov/authorities/subjects.html 

## Subjects storing flow while importing an EAD XML
While importing an EAD to Anno-Milli, it first checks for the subjects inside the EAD itself. For each subject, it checks whether the subject is already present in the DB or not. If it is, it just links the existing DB subject with the entity (collection or file). If it is not present, then we create a new subject entry in the DB with the "source = whatever the source is in the tag itself" OR if the source is not present, then we store it as source = "mlk". In some of the EAD files from NCBS, the source is already "local". In such cases, we store the source as it is, i.e., "local".

**Note:** `source="local"` in the EAD should ideally be source="Archives at NCBS" or source="ancbs" (ancbs short for Archives at NCBS we use internally). Currently, this is our own internal understanding of `source = "local"`.

**Note:** Earlier, instead of "mlk", we were using "local" for the cases when the subject source was not present in the EAD. This is now changed to "mlk", which stands for "Milli-Local-Knowledge".

## Adding new Subjects on Annotation Approval
If an annotation contains a new entry of a subject (that is not already present in our DB), on its approval, the subject will be added to the Subjects library (stored in the DB) with the source "mlk" that stands for "Milli-Local-Knowledge".

**Note:** Earlier, the source for the new approved subjects used to be "local", which has now been changed to "mlk".

## Search and Browse all the Subjects in Anno-Milli
We have created a route `/search-subjects` that allows any user to search for a keyword and browse through the search results for all subjects. 
