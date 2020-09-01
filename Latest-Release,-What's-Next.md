# Release 3.1.0 
_coming soon to Production_

**New features**
* Switching to MongoDB as data storage and management layer; no longer using Trellis. MongoDB is more widely used than Trellis and will provide a stronger foundation for future improvements.
* Templates (a.k.a. Resource Templates) are now treated as Resources, so they can be created and edited directly within the Sinopia Editor. 
  * Added button to create "New Template"
  * Added "pencil" and copy buttons to Resource Templates tab to allow changing and copying existing Templates
  * Added a new property attribute "ordered" to support preserving the order of fields in a Template; this has the added bonus of being able to support ordering when cataloging
  * Created a Sinopia vocabulary that expresses how to create Templates

* Known issues and feature requests (number links to issue)
  * Remove link to *Profile Editor* [2393](https://github.com/LD4P/sinopia_editor/issues/2393)
  * Change to Templates aren't visible without hard refresh [2374](https://github.com/LD4P/sinopia_editor/issues/2374)
  * When you delete a non-required field with a default, and then add the field again, the default is no longer there [2373](https://github.com/LD4P/sinopia_editor/issues/2373)
  * Default values don't appear in literal and lookup fields that are marked required [2371](https://github.com/LD4P/sinopia_editor/issues/2371)
  * When creating properties of type lookup, offer a dropdown/typeahead of all the lookups we support [2364](https://github.com/LD4P/sinopia_editor/issues/2364)
  * When creating property templates of type "Nested resource", offer lookup of existing templates [2360](https://github.com/LD4P/sinopia_editor/issues/2360)
  * UX for re-ordering values in ordered field [2358](https://github.com/LD4P/sinopia_editor/issues/2358)
  * Error when trying to edit template from Recently Used list [2362](https://github.com/LD4P/sinopia_editor/issues/2362]
  * When you type a literal value and don't hit Enter, Sinopia doesn't save the value [2361](https://github.com/LD4P/sinopia_editor/issues/2361)

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_