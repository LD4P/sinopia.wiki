*last updated 9/19/19*
- See the issue lists ([Sinopia Editor](https://github.com/LD4P/sinopia_editor/issues), [QA current issues](https://github.com/LD4P/qa_server/projects/1*), [Profile Editor](https://github.com/LD4P/sinopia_profile_editor/issues), [general](https://github.com/LD4P/sinopia/issues)) for complete list of known issues.
- See the [Work Cycle 2 User Requirements board](https://github.com/orgs/LD4P/projects/1) for a picture of what's being worked on Sept 26 - Dec 6, 2019.

## Documentation Needed ##
*The following are not yet documented; awaiting improvements/changes to the features in Work Cycle 2*
- How to display context for QA authorities that support it.
- How to Load RDF into Sinopia.

## Supported Browsers ##
- Not all browsers are fully supported. For details see [Supported Browsers](https://github.com/LD4P/sinopia/wiki/Supported-browsers-and-known-browser-issues)

## Linked Data Editor: General ##
- A single Resource Template cannot have multiple Property Templates using the same Property URI. For details see [Why Sinopia doesn't allow repeated propertyURIs in a single Resource Template](https://github.com/LD4P/sinopia/wiki/Why-Sinopia-doesn't-allow-repeated-propertyURIs-in-a-single-Resource-Template)
- All Linked Data Editor actions require login. The desired behavior is to be forced to log in only when doing actions that require login (importing resource templates, saving data). [Issue 495](https://github.com/LD4P/sinopia_editor/issues/495)
- Sign out button doesn't always sign you out. [Issue 556](https://github.com/LD4P/sinopia_editor/issues/556)

## Linked Data Editor: Lookups ##
- Search behaves differently depending on what you are looking up. Looking up Sinopia-created items supports use of wildcard. Looking up items via Questioning Authority (QA) uses a whole-word search and does not support wildcards. [Issue 99](https://github.com/LD4P/qa_server/issues/99)

## Linked Data Editor: Resource Templates tab ##
- When you click the ID or Author column to resort the list, it sorts in descending alphabetical order instead of ascending as expected. [Issue 634](https://github.com/LD4P/sinopia_editor/issues/634)
- After importing a Resource Template, the button to import a Resource Template may be inactive. You have to wait for the entire list of Resource Templates to refresh, or click to another tab and click back to Resource Templates, before the button is reactivated.
 - Browser refresh is required to see *new* Resource Templates that have been uploaded by another user (or in another session) after you started your session (NOTE: this is not an issue to be fixed; this is the expected behavior given the architecture of the application)
- When a *revised* Resource Template is uploaded, the revised version does not show up in other existing browser sessions, even after a browser refresh. WORKAROUND: **hard** refresh your browser (hold down shift key and click the refresh icon in your browser) to see the latest list of available templates. (This issue will require significant development effort to fix, so is not expected to be fixed.)

## Profile Editor ##
- Clicking the back button in your browser erases your entries. [Issue 158](https://github.com/LD4P/sinopia_profile_editor/issues/158)
- We are not adding or updating the list of available vocabularies for "Select Resource" and "Select Property". Workaround: profile creator can manually enter any class or property URI and label into the necessary fields. [Issue 182](https://github.com/LD4P/sinopia_profile_editor/issues/182)
- While it's possible to add a default value and/or default URI in a property template with type = resource, Sinopia ignores those, as a single default value for a nested Resource Template does not make sense.