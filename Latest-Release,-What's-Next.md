# Release 1.4.1
Demo:  https://youtu.be/dahdRoMOT7Q
Patch release 1.4.2: fixes problem with exported files; no user impact

## New Features: Search tab
- additional metadata about each item shown, including type
- sort by different parameters (label, modified date, relevance)
- edit and copy buttons
- search *any* literal field in the resource (previously only title fields were searchable)
- search *any* Sinopia resource, including searching by the resource URI (previously, only resources with titles were searchable)
- RDA title properties now treated as titles (previously only BIBFRAME title properties were handled as titles; titles get higher relevance in search results, and the title is displayed as the label in search result)
- DISCOGS now searchable
## New Features: Resource Templates tab
- Resource Templates accessible via URLs for bookmarking and sharing
- Import button accepts Resource Template JSON file (in addition to Profile JSON file)
- when there's an error upon opening a Resource Template, you are scrolled to top so you can see the error
- if there's more than one error message upon opening a Resource Template, they are shown separately for easier reading
- removed confusing "prompting" message when overwriting existing Resource Template
## New Feature: Exports tab
- new tab for downloading zipped export files (in JSON-LD) of Sinopia resources by group; also includes single .zip file of resources from all groups
## New Features and Bug Fixes: Edit tab
- copy URI now looks like a button and gives feedback that your URI was copied
- vertical scrolling added to Preview
- when using up and down arrow keys to step through lookup results in fields with extended context, selection no longer disappears or becomes hard to read when selected
- info icon on fields is clickable to see help text
- when a lookup field has multiple sources, those sources are now listed in the order specified in the Resource Template, rather than alphabetically

_Earlier release notes are [here](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes)_

# What's Next?
- High priority for next Sinopia development cycle (September 23 - December 6, 2019) are the things in [Milestone 5](https://github.com/LD4P/sinopia/issues/168), as well as feature requests and bug fixes that arise as users begin cataloging with Release 1.0
- See the [user priority board](https://github.com/orgs/LD4P/projects/1) for details.