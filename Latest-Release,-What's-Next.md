_Release 2.0 is our most recent significant release. Point versions (such as 2.0.2) will be released approximately weekly to keep up with various dependencies, to fix significant bugs, and to incorporate new sources or fixes from [Questioning Authority](https://github.com/LD4P/qa_server/wiki/Authority-Lookup-Support-Plan-for-Sinopia)._

# Fixes and additions since Release 2.0 (as of 02-April-2020)
* Fixed bug where URIs that were manually entered in a lookup field (instead of selected from lookup) were not being serialized correctly. (A related issue still exists where an extraneous label is created: https://github.com/LD4P/sinopia_editor/issues/2126)
* Fixed bug where where closing a resource template when multiple resource templates were open was closing the wrong one
* Added copyright and registered symbols to component for selecting diacritics and other symbols
* Added new Questioning Authority lookup sources: CERL, Ligatus, and ISNI
* Added lookups for MeSH subauthorities and fixed an issue with publication type subauthority

# Release 2.0 (09-December-2019)
_plus_ Profile Editor Release 0.5.2, Exporter Release 1.0.0, and Indexing Pipeline Release 1.0.0

_This is the final release for Sinopia Work Cycle 2 (September 23 - December 6, 2019) and completes [Milestone 5](https://github.com/LD4P/sinopia/issues/168), as well as feature requests and bug fixes identified by users after cataloging with Release 1.0_
* "Create New" dropdown menu on fields that are lookups to Sinopia BIBFRAME Instances or Works shows full label and ID of Resource Templates; and shows all (up to 250) matching items.
* New component lets you select diacritics from a character map; many languages available.
* Images are included in extended context for Search results.
* In Search results, the URI of the resource is always displayed for Sinopia and external sources,

# Release 1.7 (03-December-2019)
* In Edit window, layout is fluid so panels are shown in 1, 2, or 3 columns depending on width of window.
* For lookup fields with multiple sources of lookups, you can select which of the possible sources you want to use, so you focus on results from the sources you want to search.
* If you use Save button at bottom of screen, automatic scrolling takes you to top so you see the Save confirmation.
* On Resource Templates tab, paging allows you to browse the whole list.
* Filter Sinopia search results by group or by class.
* Numerous UX improvements.
* Bug fixes
  * "Create New" menu no longer displayed for Sinopia "all resources" lookup.
  * Fixed issue where some characters with diacritics were not being found in searches.

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_

# What's Next?
- Sinopia development is now in maintenance mode. 
  - If you find bugs, please fill out a [bug report](https://github.com/LD4P/sinopia_editor/issues/new?assignees=&labels=BFF%2C+bug&template=bug_report.md&title=). Bugs will be triaged and work-stoppage issues will be fixed.
  - If you have suggestions for new features or enhancements, please continue to open [feature requests](https://github.com/LD4P/sinopia_editor/issues/new?assignees=&labels=BFF%2C+enhancement&template=feature_request.md&title=). These will be reviewed at the beginning of the next Work Cycle.