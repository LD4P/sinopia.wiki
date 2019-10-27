# Release 1.3.0 (18-October 2019)
Demo of Release 1.3.0 and 1.2.1: https://youtu.be/IAekfhmqB2g
## New features
- **Friendlier RDF preview**: choice of table, N-triples or Turtle. Defaults to table view. This improvement appears on Preview from the Edit tab, as well as in the "remainder" RDF that is displayed when loading from the Load RDF tab or copying from the Search tab.
- The Edit tab has a new **Copy URI button** that lets you copy a resource's newly minted URI to your buffer (clipboard) as soon as a resource is saved. This is useful for pasting the new URI in a Sinopia lookup field, especially if the Resource is not a resource that will be found by a Sinopia lookup (i.e., it's not a resource with a title field). Known issue: on Firefox/Mac the Copy URI link doesn't look like a button, and it doesn't give visual feedback that it has been clicked.
- In Search tab, you can **find Sinopia resources by their URI**. Note that this only works for _indexed_ Sinopia resources, and currently we only index resources that have titles. Also note that the "Load by URI" option has been removed from the Load RDF tab since you can now search by URI on the Search tab.
- Sinopia search finds **matching strings with and without diacritics**.
- Sinopia search is now **case insensitive**.
- Sinopia search defaults to AND when search string has multiple terms
- **Visual indications of which environment** you are in (development, stage, production): the page title and the header on the page both include the name of the environment.
- Upgraded to latest version of the Bootstrap framework that controls many aspects of the UI. This fixes some issues noted previously including fields jumping to new positions on the page and search result labels not wrapping.
### Bug fixes
- Fixed bug where nested Resource Templates with property type resource (not pointing to Resource Templates, but instead expecting a URI) did not work.
- Fixed bug related to loading triples. [Details](https://github.com/LD4P/sinopia_editor/issues/1516)
### Known issue ticketed for fix:
- For lookup fields with QA sources with extended context, when you use arrow keys to move up and down the list of matching values, the highlight text changes to white, making the text disappear against the white background.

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

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_

# What's Next?
- High priority for next Sinopia development cycle (September 23 - December 6, 2019) are the things in [Milestone 5](https://github.com/LD4P/sinopia/issues/168), as well as feature requests and bug fixes that arise as users begin cataloging with Release 1.0
- See the [user priority board](https://github.com/orgs/LD4P/projects/1) for details.