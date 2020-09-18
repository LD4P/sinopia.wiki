# Release 3.2.0
## [Demo link](https://youtu.be/fpjFD-jHzbs)

**New features**
* **Redesigned Editor interface** with left navigation bar for an overview of the whole template, easy access to any field in the template, indication with checkmarks of which fields are completed, and indicated of required fields that have not been completed.
* **RDF-to-MARC conversion**, to support the goal of integrating Sinopia data with other systems. The conversion works only if the following are true:
  * template's class is the BIBFRAME Instance http://id.loc.gov/ontologies/bibframe/Instance
  * template has a field with BIBFRAME property instanceOf http://id.loc.gov/ontologies/bibframe/instanceOf
  * template has a field with BIBFRAME property adminMetadata http://id.loc.gov/ontologies/bibframe/adminMetadata
  * the instanceOf and adminMetadata fields have values that are URIs for Sinopia Instance and AdminMetadata "records" (in other words, not nested templates)

**Known issues and feature requests (number links to issue)**
  * when field names wrap in left nav, second line should be indented [2447](https://github.com/LD4P/sinopia_editor/issues/2447)
  * top-level left nav item should be checked if any of its children are marked completed [2409](https://github.com/LD4P/sinopia_editor/issues/2409)
  * deleting and re-adding a field moves the field to the bottom of the form [2461](https://github.com/LD4P/sinopia_editor/issues/2461)
  * when you remove a selected value from a required lookup field, you are not prevented from saving the record. Sinopia thinks the field is still full. [2462](https://github.com/LD4P/sinopia_editor/issues/2462)
  * Plus any issues from 3.1.0 that are not marked FIXED below.

# Release 3.1.0 
## [Demo link](https://youtu.be/6FcNaipZV2M)

**New features**
* Switching to MongoDB as data storage and management layer; no longer using Trellis. MongoDB is more widely used than Trellis and will provide a stronger foundation for future improvements.
* Templates (a.k.a. Resource Templates) are now treated as Resources, so they can be created and edited directly within the Sinopia Editor. 
  * Added button to create "New Template"
  * Added "pencil" and copy buttons to Resource Templates tab to allow changing and copying existing Templates
  * Added a new property attribute "ordered" to support preserving the order of fields in a Template; this has the added bonus of being able to support ordering when cataloging
  * Created a Sinopia vocabulary that expresses how to create Templates

**Known issues and feature requests (number links to issue)**
  * FIXED Remove link to *Profile Editor* [2393](https://github.com/LD4P/sinopia_editor/issues/2393)
  * Change to Templates aren't visible without hard refresh [2374](https://github.com/LD4P/sinopia_editor/issues/2374)
  * When you delete a non-required field with a default, and then add the field again, the default is no longer there [2373](https://github.com/LD4P/sinopia_editor/issues/2373)
  * Default values don't appear in literal and lookup fields that are marked required [2371](https://github.com/LD4P/sinopia_editor/issues/2371)
  * When creating properties of type lookup, offer a dropdown/typeahead of all the lookups we support [2364](https://github.com/LD4P/sinopia_editor/issues/2364)
  * When creating property templates of type "Nested resource", offer lookup of existing templates [2360](https://github.com/LD4P/sinopia_editor/issues/2360)
  * UX for re-ordering values in ordered field [2358](https://github.com/LD4P/sinopia_editor/issues/2358)
  * FIXED. Error when trying to edit template from Recently Used list [2362](https://github.com/LD4P/sinopia_editor/issues/2362]
  * FIXED. When you type a literal value and don't hit Enter, Sinopia doesn't save the value [2361](https://github.com/LD4P/sinopia_editor/issues/2361)

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_