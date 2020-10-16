Sinopia has an RDF-to-MARC conversion module called rdf2marc, accessible from the MARC menu in the Editor.

It is considered an "operational" converter, in other words, it does not produce a full MARC record.

Technical details are here: https://github.com/LD4P/rdf2marc

### Requirements
The conversion works only if the following are true:
* Your RDF description is from a template whose class is BIBFRAME Instance http://id.loc.gov/ontologies/bibframe/Instance
* The template has a field with BIBFRAME property instanceOf http://id.loc.gov/ontologies/bibframe/instanceOf
* The template has a field with BIBFRAME property adminMetadata http://id.loc.gov/ontologies/bibframe/adminMetadata
* The instanceOf and adminMetadata fields have values that are URIs for Sinopia Instance and AdminMetadata "records" (in other words, not nested templates
* The referenced adminMetadata template uses the yyyy-mm-dd date format

### What is Converted
To see a list of MARC fields that are converted (where data is available and in expected format):
https://github.com/LD4P/rdf2marc/tree/master/lib/rdf2marc/model2marc

### Other info
 * Where the converter expects a URI but finds a literal, the literal is ignored