# Release 1.2.1 (11-October-2019)
## Bug fixes
### Opening a Resource when original Resource Template no longer exists
- From Search tab when you try to open a Resource created with a Resource Template that no longer exists, you will get a message explaining why the Resource cannot be opened.
- Previously, Sinopia would either take you to the most recent Resource you had opened, or do nothing.
- Note that even if the Resource Template no longer exists, you can still view the Resource description in triple form by pasting the URI of the Resource into your browser. In a future release, we hope to offer a way to select a different Resource Template to use to open the Resource.
### More checking of Resource Templates upon attempting to open them
- From Resource Template tab, Sinopia now checks for problems with a Resource Template before opening, and reports those problems. If your Resource Template has a problem, Sinopia will report a useful error message and will not open the Resource Template.
- Previously, Sinopia allowed you to open the Resource Template in these cases, but then there were unexpected results when the issue was encountered.
- Problems Sinopia checks for include:
  1. Resource Template refers to (nests) another Resource Template that doesn't exist in Sinopia.
  2. Resource Template contains lookup fields that refer to lookup sources that don't exist in Sinopia.
  3. Resource Template contains property template with an unsupported property type (supported types are literal, lookup, and resource).

- The error messages for cases ii. and iii. will refer to the property URI of the Property Template that has the unsupported lookup or property type.
- Note that items ii. and iii. will only occur in a template that is created or edited outside the Profile Editor.

### Fixes issue where Resources were not getting saved

## New feature
### Lookup fields now support having multiple sources that are direct lookups to id.loc.gov.

# Release 1.1.0 (07-October-2019)
## Deriving new descriptions
_This release adds the ability to copy existing an description to start a new one, both for Sinopia-created resources and external data_
* When viewing a saved resource on the Editor tab, a new Copy icon lets you copy the current description, creating a new, unsaved description in the same Resource Template, which you can then edit and save as a new description.
* To support the ability to copy an external description, the Search tab now includes a choice of external sources to search. These are searched via the Questioning Authority service. New sources added in this release:
   * MARC datasets of LD4P cohort institutions, converted to RDF by Share-VDE service
   * Discogs music database.
* When searching an external data source, a new Copy icon next to a search result lets you copy that "record" into a Resource Template of your choice. Any data from the selected record that does not match the chosen Resource Template is displayed in a "remainder" box.
### Known issues with Search tab when searching external sources
* only the top 8 results are shown
* Discogs search does not work
* response time is slow

## Loading RDF
_The Load RDF tab is another route for using external data to create a new description. This release adds several improvements to loading RDF_
* help text explaining which formats are accepted and clarifying that Base URI is not required
* if you don't specify a destination Resource Template in your data (with the <http://sinopia.io/vocabulary/hasResourceTemplate> property), Sinopia prompts you to select a destination Resource Template from a list of available templates
* any loaded data that does not match the chosen Resource Template is displayed in a "remainder" box

## Additional Features
* **Extended context**: If a Questioning Authority lookup offers extended context, this contextual information is always shown. (This is an improvement from previous releases in which extended context had to be explicitly specified in a Resource Template in order for it to be displayed, which in turn had required an update to the Sinopia Resource Template schema.) [Authority Status for Lookups through QA](https://wiki.duraspace.org/display/LD4P2/Authority+Status+for+Lookups+through+QA) shows which sources have extended context.
* **Lookups to multiple sources**: To improve the response time of lookup fields that search multiple Questioning Authority sources, Sinopia displays results from each source as soon as available. In previous releases, Sinopia waited for results from all sources before displaying any.
* **Literals and URIs in lookup fields**: Fields that are lookups to Sinopia resources or to LC vocabularies now accept literals or URIs as entries (previously only Questioning Authority lookups supported this feature)

## Bug Fixes
* Defaults in nested templates are now editable
* Indexing pipeline does not stop working after period of inactivity (this was preventing new and changed resources from showing up in Search results)

## Additional Known Issues
* Previously created Sinopia resources will not open from the Search tab if the Resource Template used to create the resource no longer exists. Either nothing will happen when you click the search result, or you will be taken to the Editor tab, but will see a previously opened resource. [Issue 1447](https://github.com/LD4P/sinopia_editor/issues/1447)

# Release 1.0.2 (September-2019)
- Fixes bug where QA lookups did not work if they were in templates nested in other templates.

# Release 1.0.1 (September-2019)
- Adds support for lookups to Share-VDE data and fixes bug where validation messages weren't properly cleared

# Release 1.0 (09-August-2019)
_This release completes the Sinopia MVP (minimum viable product) -- offering enough functionality to start cataloging! This release completes Milestone 4 (https://github.com/LD4P/sinopia/issues/167): finding data created in Sinopia, referring to resources created in Sinopia, and editing existing data in Sinopia._

Demo of Release 1.0 (and previous releases since last demo): https://youtu.be/vOfcpd9w0fQ

## Finding data (Search tab)
- Simple search of descriptions created in Sinopia (currently searching only titles)
- Click on search result to open the description in the Editor tab
- Search supports wildcard

## Cataloging (Editor tab)
- Your description is indexed upon Save & Publish so that it can be searched
- Sinopia-created resources are now a source for lookups
- After selecting a value from a lookup, the selected literal is displayed as a link to the corresponding URI, so you can visit the URI for context
- Improvements to validation of entered data
  - Validation of entries in mandatory fields is recursive (nested Resource Templates are checked)
  - The mandatory fields message updates dynamically as you fill in missing entries
  - Fields that expect a URI warn you if you enter a literal (*These are fields configured with property type = resource, but not pointing to another Resource Template)
- More UI improvements
  - Sinopia warns you if you try to go to another tab and you have unsaved entries.
  - If you enter data in a literal field, save is disabled until you hit Enter or move to another field, preventing you from typing a literal and saving without "entering" the value.

## Off-menu items
- Export data. No UI. Requires command line and admin access. Exports can be requested via issue in github. Documentation to follow.
- Extended context on some lookups. Requires manual editing of Profile to configure. Documentation to follow.

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_

# What's Next?
- High priority for next Sinopia development cycle (September 23 - December 6, 2019) are the things in [Milestone 5](https://github.com/LD4P/sinopia/issues/168), as well as feature requests and bug fixes that arise as users begin cataloging with Release 1.0
- See the [user priority board](https://github.com/orgs/LD4P/projects/1) for details.