# Editor Release 1.6.0 
_plus_ Profile Editor Release 0.5.0, Exporter Release 0.4.0, and Indexing Pipeline Release 0.8.1
(21-22-November-2019)
## New Features
### Editing
- On fields that are lookups to Sinopia BIBFRAME Works or Instances, a `Create New` menu offers an easy way to open a relevant Resource Template for creating a new Work or Instance. This is useful if your Sinopia search doesn't yield what you're looking for and you want to create a new Work or Instance. Select a Resource Template from the list and Sinopia opens it in a new tab and moves your focus to that tab. Create your new resource, save, use the Copy URI button to grab the newly minted URI, and return to your original resource to paste the new URI in the field you started in. (Bug to be fixed: Create New should not be displayed with lookup to "all" Sinopia resources.)
- Language choices for literal fields draw from ISO 639-2 instead of 639-1. (Note: There is ongoing discussion about whether to use ISO 639-3 in Sinopia.)
- Literal fields include a new language option "No language specified".
- Wikidata available as a lookup source

### Searching
- When you select a value from a lookup while Editing, Sinopia now indexes the labels, so Resources are searchable by the text of those labels. (**Note**: this applies only to labels selected going forward. Labels that were saved as of Release 1.4.0 were not yet indexed.)
- Extended context is shown in search results for external sources, including DISCOGS.
- Modified date for Sinopia search results now shown as absolute date instead of relative date.

## UX Improvements
- Header redesigned to give more vertical space to the rest of the page.
- Download link is now an icon on Resource Templates tab.
- When attempting to open a resource on Search tab results in an error, focus shifts to top of page so you can see the error message.
- Several improvements to look and consistency of buttons, links, and headers.

## Bug Fixes
- Language of literal restored to table preview.
- Sort order retained when paging through results.
- Editing previously seleted language tag on literal applies to correct literal.

# Editor Release 1.5.0
_plus_ Profile Editor Release 0.4.0, Exporter Release 0.3.0, and Indexing Pipeline Release 0.7.0
(15-November-2019)

## New Features and Improvements
### Editing
- You can now have multiple Resource Templates open in one window. Each time you open a Resource Template, a new tab within the Edit tab is opened. The title of the tab is the name of the Resource Template. Each tab can be closed individually. You can click back and forth between the tabs.
- When you open an existing Resource, Sinopia now expands all nested templates that contain data. Previously, only the first instance was expanded, making it appear as if you lost data you had entered. 
- Save and Close buttons are avaialble at the bottom of page in addition to the top. (**Note** you still need to scroll to top to see the newly minted URI)
- When you select a value from a lookup, Sinopia now retains the label, not just the URI. (**Note** indexing and searching of those labels in progress)

### Selecting Resource Templates
Two new features were added to make it easier to work with a large set of Resource Templates.
- Search box where you can search for Resource Templates by id, label, author, resource URI, or remark (a.k.a. Guiding Statement); the list of Resource Templates is filtered as you type you search. (**Note** that the ability to sort the list has been removed, since you can now winnow the list by any of the criteria you could previously sort by. And if you don't enter a search, Sinopia only shows you the first x templates in alphabetical order by ID, to avoid having to load the entire long list.)
- "Most recently used resource templates" menu shows you Resource Templates you have used in your **current session**
- Improved error catching and reporting for Resource Templates that include unsupported lookup sources. (Known issue: duplicate error messages)

### Searching
- In Sinopia search results, the Modified Date now shown as a relative date.
- Instructions added on Sinopia search conventions, including link to longer explanation on this help site:  [Searching in Sinopia](https://github.com/LD4P/sinopia/wiki/Searching-in-Sinopia)

### Exporting
- Exports now include the subject URI.
- Exports now include the date and time the resource was created and last modified.

### Profile Editor
- Added trash can for cleaner deletion of Value Data Type (previously the only way to delete was by removing the value from the text box, which left an empty value that Sinopia didn't like; please note that the Value Data Type is not being used in Sinopia)
- Added new lookup choices for DISCOGS Release and Masters.
- Added new lookup choices for Sinopia BIBFFRAME Works and Sinopia BIBFRAME Instances, in addition to the existing Sinopia lookup, which was renamed "Sinopia resources". (**Note** that previously, fields with a Sinopia lookup supported the use of a wildcard (*) with no other characters; fields with Sinopia lookups now require you to enter at least 3 characters preceding the wildcard.)

## Bug Fixes
### Selecting and Importing Resource Templates
- Fixed issue where if you opened a Resource Template that generated an error, you could not open any further Resource Templates
- Previously when you uploaded a revised version of an existing Resource Template, the revised label didn't show up in the list of Resource Templates, and clicking on the Resource Template still opened the earlier version. Now the revised label shows up as expected (**Note** you do have to re-search to see the revised label in the results list; but if you clicked on the existing label it will properly open the revised version. Also, in the "recently used" menu, the label is not updated, but does correctly open the newly imported version.)

### Searching
- Fixed issue with re-indexing service where previously indexed items were getting dropped from the index; **Note: this fix needs to be verified once new release is on stage and re-indexing process is complete**

### Editing
- Popovers no longer persist when you leave the Edit tab
- Correct URI is recorded for Sinopia resources selected from a lookup (previously URI had "undefinedrepository" in URI instead of trellis domain)

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_

# What's Next?
- High priority for next Sinopia development cycle (September 23 - December 6, 2019) are the things in [Milestone 5](https://github.com/LD4P/sinopia/issues/168), as well as feature requests and bug fixes that arise as users begin cataloging with Release 1.0
- See the [user priority board](https://github.com/orgs/LD4P/projects/1) for details.