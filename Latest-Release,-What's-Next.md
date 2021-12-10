# Release 3.15.0 (09-December-2021 on Stage and Production)
## Sinopia-Symphony integration
* For Stanford users, the Export to Catalog button launches a process that converts a resource to MARC, exports it to Stanford's Symphony system, and writes the Symphony record ID back to a new administrative metadata resource in Sinopia. More information about this feature will be shared in a separate video demo.

## Editor improvements
* Sinopia detects language of literal and suggests a language tag; a language is only suggested if the detection service's likelihood of correctness is over a certain threshhold.
* For resources of class BIBFRAME Work, Instance, or Item, the Editor header and tab name include a badge labelling the BIBFRAME class.
* A clipboard icon copies all text from Turtle, N-Triples, and JSON-LD previews and from the View MARC preview.

## Search improvements
* A search of Sinopia now looks for matching templates, as well as cataloged resources. Template label and ID are searched. If matching templates are found, a "Template results" heading is displayed; expand it to see the template results. (To find templates by Resource URI, Author, Group, or Guiding statement, in addition to Label and ID, continue to use the Resource Templates tab.)
* A preview icon is available for templates in search results, Dashboard, and Resource Templates tab.
* The display of Relationships in search results is clearer, with a background color and a dividing line.

## Template configuration improvements
* A literal field can be configured to use either current date or user ID as a default value.
* Defaults for URI and lookup fields are now modeled as URI fields, with URI / label values pairs. This replaces previous modeling where the default URI and default label pair were modeled as two separate fields in a blank node. The result is a cleaner template creation experience, but this change does require that pre-existing templates with default URIs or lookup values be fixed so that the default URI and label are in the correct place. See https://github.com/LD4P/sinopia_editor/issues/3414 for full details, including a list of affected templates in all 3 Sinopia environments.

## RDF-to-MARC conversion additions
* Table of contents maps to 505 (https://github.com/LD4P/rdf2marc/issues/154)
* Illustrative content maps to 300 (https://github.com/LD4P/rdf2marc/issues/158)
* Transliterated title maps to 246 (https://github.com/LD4P/rdf2marc/issues/160)
* Provision activity maps to 500 (https://github.com/LD4P/rdf2marc/issues/156)

## RDF-to-MARC conversion fixes
* Fixed the order of mapping to 245 (https://github.com/LD4P/rdf2marc/issues/157)
* If 150 is not present in linked authority, use 180 (https://github.com/LD4P/rdf2marc/pull/164)
* Remove 003 (https://github.com/LD4P/rdf2marc/issues/137)
* Use a literal when a URI can't be resolved (https://github.com/LD4P/rdf2marc/pull/134)
* Use "n" as default for status in leader (https://github.com/LD4P/rdf2marc/pull/145)

## Bug fixes
* Search dropdown choice is retained after launching a search or switching to another part of the application.
* When filtering metrics by date range, the "To" date is now included in the range; previously the range stopped on the day before.
 
## SHAREVDE data
* An initial SHAREVDE PCC dataset (Share-VDE version 2) has been added as a QA authority for lookups, and is now searchable from Sinopia search. In both places, there is a choice of an Opus dataset, a Work dataset, and an Instance dataset. These datasets include data from Stanford only, as this is an early release in the longer process of creating and releasing a PCC Data Pool dataset. In template configuration, the authorities are called SHAREVDE PCC... Please note that when searching one of these datasets, the only action you can take on a result is to copy the resource. You will be prompted to select a template into which to copy the data. Sinopia will display unmatched triples when trying to copy a SHAREVDE record into a Sinopia template. Generally there will be many unmatched triples, since the SHAREVDE's implementation of BIBFRAME may differ from the implementation in Sinopia's current templates. The inclusion of SHAREVDE data in Sinopia is for exploratory purposes; it is hoped that having a place to view and compare this data will assist the Sinopia and SHAREVDE communities in making progress on harmonizing data and templates.

***

## [Demo for releases 3.12-3.14](https://youtu.be/I2BFyQVeYnc)

# Release 3.14.0 (01-December-2021 on Stage and Production)
## Bug fixes
* Help text displayed for literal fields with EDTF datatype validation.
* Fixed typo in ALA transliteration tag.
* Consistent wording on Search dropdown.
* Fixed problem with displaying Versions.

## Improvements
* Additional metrics available.
* Changes are saved as soon as they're entered in a field, instead of requiring you to click elsewhere.

# Release 3.13.0 (29-November-2021 on Stage and Production)

## Template configuration improvements
* Templates are permitted to have more than one field of the same property, provided the fields are of type nested resource and provided the nested resources are of different classes
* A field (property template) can be configured with more than one property URI, thus giving the user a choice of properties at editing time.
* A template can be configured with an optional choice of class, so that at editing time, the user can choose an additional class.
* A literal field can be configured to suppress (not display) the language tag button, for fields where a language tag is not appropriate.
* The names of the authorities for FAST direct and FAST cache are consistent.
* A spinner indicates Sinopia is working when the "New Template" button is clicked.

## Literal validation improvements
* Literals configured with datatype or regex are validated upon save when editing.
* An additional validation option for literals allows a literal field to be configured to expect an EDTF value.
* Help text lets the user know that a literal field is subject to validation, and what datatype or regex is expected by the field.

## Language tagging enhancements
* Sinopia uses IANA registry codes to tag the language of literal values.
* Literal values can be tagged with script and transliteration scheme in addition to language, using IANA registry codes for script and a selection of the most common transliteration scheme codes.
* When selecting language, script and transliteration tags, user has option of making them the default tags for the rest of the resource's literal fields.

## Metrics
* Several Sinopia metrics are available via API and in the app itself under Actions / Metrics

## Search improvement
* For BIBFRAME Works, Instances and Items in search results, the "Relationships" button expands to show related resources, which can then be acted on just like other search results. (Sinopia creates some of these relationships automatically, by creating inverse relationships for relationships that are entered during cataloging. See https://github.com/LD4P/sinopia_api/issues/192 for details.)

## RDF-to-MARC fixes
* Fixed 264 field first indicator (https://github.com/LD4P/rdf2marc/issues/136)
* Fixed n status in header (https://github.com/LD4P/rdf2marc/pull/145)
* Fixed 33x fields (https://github.com/LD4P/rdf2marc/issues/148)

## UX improvement
* In the Edit window, the "stickiness" of the header elements was adjusted to balance the amount of screen real estate avaialble for editing, and the ability to see which resource you're working on, and what actions are available to you.

## Bug fixes
* Fixed wrong tooltip text on Copy icon.
* Removed extra close icon on Help menu.
* Fixed bug involving literals entered in lookup fields (https://github.com/LD4P/sinopia_editor/issues/3259)

## Known issues
- Due to a change in how literal datatypes are expressed in Sinopia, if you added some datatypes to a template between 3-November-2021 and 18-November-2021, you will need to delete and the validation attribute and add it again. You'll know you need to do this if you see that your specified datatypes aren't being validated on the Editor side. (Regex validation does not have this issue.)
- The Versions tab is not loading properly; a fix is in progress.

# Release 3.12.0 (3-November-2021 on Stage and Production)

## New features for working with resources
* Resource URLs point directly to a resource or template. These URLs either open a template for cataloging, or they open a resource (including templates) for editing.
  * The URLs are of the form `/editor/<template id>` or `/editor/resource/<resource id>`. `/editor/<template id>` opens the template as a blank form for cataloging/filling. `/editor/resource/<resource id>` opens the resource or template for editing/changing, provided you have permission.
  * To get the URL for a resource you currently have open, you can copy the URL from your browser's address line.
  * These URLs are distinct from a resource's **URI**, which is still displayed in the Editor window, and which takes you to the Sinopia API's presentation of the resource JSON.
  * See [issue 2990](https://github.com/LD4P/sinopia_editor/issues/2990) for complete details. 
  * Note that if you already have tabs open, and you then put a direct your browser to a Sinopia URL, your browser will reload Sinopia to show you that resource, and your no longer see your open tabs.
- Sinopia tracks changes to a Resource and displays versions and differences between versions
  * This is displayed on a new tab in the left navigation, called Versions
- Sinopia displays BIBFRAME relationships among Works, Instances, and Items
  * These are displayed on a new tab in the left navigation, called Relationships
  * The Relationships tab does not appear unless there are relationships in the resource
  * Related Work relationships are not displayed

## Editor layout improvements
- Tabs are improved with new focus color, better alignment of the close button, and parametric width
- The label of the resource you're editing remains visible at the top of the page when you scroll down to bottom of longer templates
- The "+Add another" button includes the name of the field it applies to
- Language choices on dropdown for tagging literals displayed in alphabetical order

## Preview improvements
- Cleaner display of permissions on Form view from Search results
- Empty fields hidden from Form view

## Search improvements
- In the Search dropdown, option to narrow to Sinopia Works, Instances, or Items
- Old SHAREVDE datasets removed from Search dropdown

## Template configuration improvements
- Remarks (Tooltips)
  * Both Remark **and** Remark URL can be configured for any field. If both are configured, the Editor displays both the "i" icon for the Remark, and the link icon for the URL.
  * The label of the Remark URL is displayed when user hovers over the link.
  * If you put a URL in the Remark, Sinopia displays the text of the URL as a link within the Remark.
- A literal field can be configured to expect a particular datatype and/or a regular expression.
  * Note that only the template setting is available at this time; later in the work cycle we will complete the work to (a) validate hte entered literal against the configured type or expression; and (b) display help text to the user to show what the literal field expects 

## Other enhancements
- Missing properties and classes added to Sinopia vocabulary documentation
- A spinner shows that Sinopia is working after an Action icon is clicked

# Release 3.11.0 (18-Oct-2021 on Stage and Production)
## [Demo link for 3.10 and 3.11](https://youtu.be/vCmZfHMkBas)
## Sinopia integration with ILS
- "Export to catalog" button displayed for resources of type BIBFRAME Instance, when user is in a group that has "export to catalog" permission. The Export process itself is still in development.

## Design changes
- Environment name (Stage / DEV) is displayed on homepage
- Version number moved to the footer (previously at top)
- The logo links to the homepage (previously from version number at top)

## Search and lookup improvements
- Search for Resources has been moved to the top, where it is always available; previously a separate tab. (Search of templates remains on its own tab.)
- "Filter by" dropdowns now have a Select/deselect all option
- Brief context now shown for lookups to Sinopia resources
- Fixed known issue with searching Templates by group (https://github.com/LD4P/sinopia_indexing_pipeline/issues/327)

## Preview improvements
- Preview icon from Search and from Dashboard / "Recent resources" displays Permission information for the resource, so that users without edit permission can see Permissions for a resource
- Preview icon from Search and from Dashboard / "Recent resources" offers RDF previews in addition to "Form" view; and Preview icon from Editor offers "Form" view in addition to previously available RDF previews

## Resource Editing improvement
- Collapsible left navigation

## Template creation and editing improvements
- When creating a new template and attempting to use a duplicate template ID, Editor displays warning and remains on the template creation page so you can fix the ID; previously the template you were working on disappeared
- When editing a previously created template the ID field is now unchangeable, to prevent attempting to change it and getting unexpected results

## Bug fixes
- Fixed bug where unloaded field became uneditable when loading RDF into a template
- Fixed bug where Save was not enabled on a new resource that had default values but into which user had not entered any new or changed values

## Known issues
- Alignment issues with login window on homepage and with top and left navigation when making browser narrower or zooming in
- Permission error when attempting to save a copy of a resource without making any changes

# Release 3.10.0 (11-Oct-2021 on Stage; 12-Oct-2021 on Production)

## Accessibility improvements
Multiple accessibility improvements including
* Accessible color scheme
* Better placement of labels on Load RDF page

## Visual Design improvements
* Consistent use of icons for actions on resources. See [Template and Resource actions](https://github.com/LD4P/sinopia/wiki/Template-and-Resource-Actions) for complete information. Note that to "open a template for cataloging" you no longer click the template name itself but instead use the "fill" button.
* Redesigned navigation in top right corner
* Redesigned left navigation when editing a resource: a dot to the right of the field name indicates whether content has been entered (vs former checkmark on left)
* Load RDF and Export (to download export file of Sinopia resources) are now under Actions menu.

## New authorities enabled
* Several vocabularies from the Library of Congress have been added to the list of available authorities, including Script. (The [help with lookups page](https://github.com/LD4P/qa_server/wiki/Authority-Lookup-Support-Plan-for-Sinopia) describes how to see all available authorities.)

## Resource labels
A new feature allows any template to be set up to include a "label" field (a literal field with property `http://www.w3.org/2000/01/rdf-schema#label`. When a value is entered into this label field at editing time, this becomes the label of the resource, which is then used in the following places:
1) On the Search tab and Dashboard (Recent resources section), as the label in search results
2) On the Edit tab, at the top of a form when editing that resource
3) On the Edit tab, as the name of the tab when editing that resource
4) lookups to Sinopia resources
This label is especially useful for those resources that don't have a 'title' as currently recognized by Sinopia. (See [Searching in Sinopia](https://github.com/LD4P/sinopia/wiki/Searching-in-Sinopia) for properties we index as 'titles'.)
Note that templates themselves already have a "label": the "Template Label" (see [Template Metadata](https://github.com/LD4P/sinopia/wiki/Template-Metadata) for more information.)
Also note that this feature did appear in 3.9.0 but had a known issue of indexing the wrong label; this has been fixed.

## Permission-related improvements
* On **Resource Templates** tab, templates can now be searched by "owned by" group. Known issue: you must search by the group name, which may differ from the group label, which is displayed in the Group column. For example, the group "University of Texas, Austin, Harry Ransom Center" has group name "hrc", so is not found by typing `harry`.

## RDF-to-MARC conversion
* FAST events mapped to 647 (https://github.com/LD4P/rdf2marc/issues/120)

## Bug fixes
* Sinopia now recognizes default literal values as present (https://github.com/LD4P/sinopia_editor/issues/3089)

## Known issues (persisting from 3.9.0)
* Permissions link on View Resource display not working. (https://github.com/LD4P/sinopia_editor/issues/3099)

# Release 3.9.0 (30-Sept-2021 on Stage)
## [Demo link](https://youtu.be/Wo3xKKzFkbg)
## Input improvements
The user experience for interacting with fields (literal, lookup, dropdown list, URI) is now consistent within the application and with other web applications. Things you'll notice:
 * Data is "entered" as soon as you do any other action after typing in a field (tabbing, clicking somewhere else, hitting enter)
 * Lookup and URI fields now include the ability (and the requirement) to add a label when entering your own URI (vs doing a lookup and selecting a result)
 * When entering a URI in a lookup or URI field, the URI is validated upon saving the resource (previously it was validated upon entry)
 * For fields that are repeatable, use "+Add another" to add another "row"
 * In lookup fields, the name of the authorities to be searched is displayed before you search
 * In lookup fields, a "Enter your own URI and label" toggle lets you manually enter a URI and label
 * When configuring a template, note that the Class field and Property fields expect a URI, and now that we require a label along with a URI, these fields will also be asking for a label. That label is **not** used anywhere, but you must enter something in order to Save.

## Other fixes and improvements
 * Cleaner "View Resource" preview: fields with no data are not displayed
 * RDF-to-MARC now creates 758 field (https://github.com/LD4P/rdf2marc/issues/34)
 * Right-to-left language now displayed in proper direction in MARC display

## Known issues
* Sinopia doesn't recognize default literal values as present (https://github.com/LD4P/sinopia_editor/issues/3089)
* Labels indexed inconsistently for display (https://github.com/LD4P/sinopia_indexing_pipeline/issues/321)
* Permissions link on View Resource display not working. (https://github.com/LD4P/sinopia_editor/issues/3099)

# Release 3.8.0 (27-Sept-2021 on Stage)
## Permissions implemented
See [Permissions in Sinopia](https://github.com/LD4P/sinopia/wiki/Permissions-in-Sinopia) for details. Features include:
 * Upon save, user chooses which group the resource is "owned by" and has option to select additional groups the resource is "editable by"
 * A user who is a member of a resource's "owned by" group can update the resource's permissions
 * A resource's "owned by" group is now displayed on the Dashboard and Resource Templates tab
 * "Filter by institution" is now "Filter by group" on the Search tab
 * User is warned after logging in if they are not in a group and thus cannot edit or save.
 * MARC button added to View Resource window so that even those users with view-only permission can still convert to MARC
 * Known issue: Permissions button does not yet work as a view-only display of permissions on View Resource tab
## RDF-to-MARC fixes
 * [Contributor role added to 1xx and 7xx fields](https://github.com/LD4P/rdf2marc/issues/55)
 * Fixed bug where diacritics caused conversion error
 * [Get Agent label from id.loc.gov](https://github.com/LD4P/rdf2marc/issues/101)
## Additional fix
 * When changing default language for a field in template configuration, user can now save changes even if this is the only change

# Release 3.7.1 (20-Sept-2021 on Stage)
## [Sinopia demo](https://youtu.be/_jJOcePJRUk) | [Sinolio demo](https://youtu.be/jExMclNGm_A)
## Bug fixes in template configuration
 * Templates with date in incorrect format are now displayed in list
 * Ability to save changes after re-ordering fields but not making any other changes
## RDF-to-MARC fixes
 * [country code](https://github.com/LD4P/rdf2marc/issues/58)
 * [100 field](https://github.com/LD4P/rdf2marc/issues/54)
 * [245 first indicator](https://github.com/LD4P/rdf2marc/issues/35)
 * [264 indicator](https://github.com/LD4P/rdf2marc/issues/51)
 * [650 indicator](https://github.com/LD4P/rdf2marc/issues/53)
## Additional fix
 * Validate JSON-LD when using Load RDF or API Put/Post.

# interim updates
### RDF-to-MARC conversion (18-Oct-2020 on all environments) ### 
 * Where possible, literals are now mapped to MARC instead of ignored
 * Creates fields 650 and 856
 * URIs for complex subject headings are now mapped instead of ignored

### Bug fixes
 * Export of all data now updated weekly; no longer providing group-based export files

# Release 3.5.0 (13-October-2020 on all environments)
## [Demo link](https://youtu.be/ZlBGZLjDBVo)
### Dashboard ###
 * Shows recent searches and recently modified resources

### Lookups ###
 * Search begins when you hit Lookup button, not automatically, producing faster results
 * All results shown with paging, not just top 8 results
 * Result counts shown
 * Diacritic chooser available
 * Lookup panel no longer a modal window
 * Spinner shows that a search in progress
 * For fields with dropdown list of values, values are sorted alphabetically

### Template creation and editing ###
 * For lookup fields, choose external authority sources from a menu of all available sources
 * For fields with nested templates, select a template by searching for existing templates by title, author or ID

### RDF-to-MARC conversion ###
 * Conversion ignores strings where it expects URIs, rather than producing an error
 * MARC button and menu items apply only to current visible template, rather than persisting when you switch among templates

### Additional fixes ###
 * Backspacing while in diacritic chooser no longer causes template to close

### Known issues / in progress ###
 * PARTIALLY FIXED Export not working after change to MongoDB [146](https://github.com/LD4P/sinopia_exporter/issues/146)


# Release 3.4.1 (06-October-2020 on stage; release to Production week of 06-October-2020)
**New features**
 * User's recent searches appear on Dashboard page
 * RDF-to-MARC conversion creates 884 field with conversion information
 * RDF-to-MARC conversion provides more informative errors when conversion fails
 * On Search tab, a spinner indicates that the search is in progress

# Releases 3.3 and 3.4 (02-October-2020 on stage.sinopia.io)
## [Demo of features](https://youtu.be/NZnalLc5wL4) | [Demo of API](https://youtu.be/VD3CWWNZ5iU)

**New features**
 * Sinopia API allows other systems to request data (https://ld4p.github.io/sinopia_api/)
 * Lookup results now presented in a larger window for easier reading of context and easier viewing of results from multiple authorities
 * Can preview a description from Search without having to open it or copy it
 * User Dashboard shows most recently used Resource Templates, and persists beyond single session
 * In Editor, all fields shown expanded, to reduce amount of clicking to enter data
 * In Editor, diacritic chooser now appears directly below the current field
 * In Search, "Filter by institution" choices increased to 20
 * In Search and Resource Templates tabs, your search string is saved in the search box
 * Sinopia vocabulary (the classes and properties Sinopia uses to construct templates) published (https://stage.sinopia.io/vocabulary)

**Selected bug fixes**
 * Characters from diacritic chooser are now correctly inserted at your cursor's position
 * Paging now works correctly on Resource Templates tab
 * Field names wrap and align properly in left nav on Editor
 * Top-level left nav item now gets checkmark if any of its children have checkmarks
 * Tooltips now close when you click outside them

**Known issues and feature requests (number links to issue)**
 * UPDATE: Change to Templates aren't visible without hard refresh: when making changes to an existing Template, you'll likely want to open the template and see how your changes look. When you go to the Resource Templates tab and open your changed template, you won't see the changes **until you do a hard refresh**
 * FIXED After you do a Preview from Search, when you next open a Resource Template, the left nav has disappeared; workaround: do a hard refresh. [2580](https://github.com/LD4P/sinopia_editor/issues/2580)
 * FIXED Backspacing while in diacritic chooser causes the Template to close. [2103](https://github.com/LD4P/sinopia_editor/issues/2103)
 * PARTIALLY FIXED Export not working after change to MongoDB [146](https://github.com/LD4P/sinopia_exporter/issues/146)
 * DONE Add a spinner to show that Lookups are working while waiting [2567](https://github.com/LD4P/sinopia_editor/issues/2567)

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
  * FIXED. when field names wrap in left nav, second line should be indented [2447](https://github.com/LD4P/sinopia_editor/issues/2447)
  * FIXED. top-level left nav item should be checked if any of its children are marked completed [2409](https://github.com/LD4P/sinopia_editor/issues/2409)
  * FIXED. deleting and re-adding a field moves the field to the bottom of the form [2461](https://github.com/LD4P/sinopia_editor/issues/2461)
  * FIXED. when you remove a selected value from a required lookup field, you are not prevented from saving the record. Sinopia thinks the field is still full. [2462](https://github.com/LD4P/sinopia_editor/issues/2462)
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
  * FIXED. Remove link to *Profile Editor* [2393](https://github.com/LD4P/sinopia_editor/issues/2393)
  * WON'T FIX. Change to Templates aren't visible without hard refresh [2374](https://github.com/LD4P/sinopia_editor/issues/2374)
  * FIXED. When you delete a non-required field with a default, and then add the field again, the default is no longer there [2373](https://github.com/LD4P/sinopia_editor/issues/2373)
  * FIXED. Default values don't appear in literal and lookup fields that are marked required [2371](https://github.com/LD4P/sinopia_editor/issues/2371)
  * DONE When creating properties of type lookup, offer a dropdown/typeahead of all the lookups we support [2364](https://github.com/LD4P/sinopia_editor/issues/2364)
  * DONE When creating property templates of type "Nested resource", offer lookup of existing templates [2360](https://github.com/LD4P/sinopia_editor/issues/2360)
  * DONE. UX for re-ordering values in ordered field [2358](https://github.com/LD4P/sinopia_editor/issues/2358)
  * FIXED. Error when trying to edit template from Recently Used list [2362](https://github.com/LD4P/sinopia_editor/issues/2362]
  * FIXED. When you type a literal value and don't hit Enter, Sinopia doesn't save the value [2361](https://github.com/LD4P/sinopia_editor/issues/2361)

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_