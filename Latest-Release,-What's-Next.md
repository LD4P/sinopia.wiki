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
- High priority for next Sinopia development cycle are the things in [Milestone 5](https://github.com/LD4P/sinopia/issues/168), as well as feature requests that arise as users begin cataloging with Release 1.0
- See the issue lists ([Sinopia Editor](https://github.com/LD4P/sinopia_editor/issues), [Profile Editor](https://github.com/LD4P/sinopia_profile_editor/issues), [general](https://github.com/LD4P/sinopia/issues)) for candidate enhancements for next development cycle.