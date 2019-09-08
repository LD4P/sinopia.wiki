_**08/09/2019: update of this page is in progress to reflect Known Issues as of Release 1.0**_

See the issue lists ([Sinopia Editor](https://github.com/LD4P/sinopia_editor/issues), [QA current issues](https://github.com/LD4P/qa_server/projects/1*), [Profile Editor](https://github.com/LD4P/sinopia_profile_editor/issues), [general](https://github.com/LD4P/sinopia/issues)) for complete list of known issues.

## Linked Data Editor: Resource Templates tab ##
- When you click the ID or Author column to resort the list, it sorts in descending alphabetical order instead of ascending as expected. [Issue 634](https://github.com/LD4P/sinopia_editor/issues/634)
- After importing a Resource Template, the button to import a Resource Template may be inactive. You have to wait for the entire list of Resource Templates to refresh, or click to another tab and click back to Resource Templates, before the button is reactivated.
 - Browser refresh is required to see *new* Resource Templates that have been uploaded by another user (or in another session) after you started your session (NOTE: this is not an issue to be fixed; this is the expected behavior given the architecture of the application)
- When a *revised* Resource Template is uploaded, the revised version does not show up in other existing browser sessions, even after a browser refresh. WORKAROUND: **hard** refresh your browser (hold down shift key and click the refresh icon in your browser) to see the latest list of available templates. (This issue will require significant development effort to fix, so is not expected to be fixed.)

## Linked Data Editor: Editor tab ##
- In Safari, when a dropdown list extends over the page footer, you can't select values from the dropdown. [Issue 1173](https://github.com/LD4P/sinopia_editor/issues/1173)

## Linked Data Editor: General ##
- All Linked Data Editor actions require login. The desired behavior is to be forced to log in only when doing actions that require login (importing resource templates, saving data). [Issue 495](https://github.com/LD4P/sinopia_editor/issues/495)
- Sign out button doesn't always sign you out. [Issue 556](https://github.com/LD4P/sinopia_editor/issues/556)

## Profile Editor ##
*last updated 7/26/19*
- Using Firefox Extended Support Release browser, the menu to choose a vocabulary from "Select/Change Resource" and "Select/Change Property" buttons is blank [Issue 229](https://github.com/LD4P/sinopia_profile_editor/issues/229)
- Clicking the back button in your browser erases your entries. [Issue 158](https://github.com/LD4P/sinopia_profile_editor/issues/158)
- We are not adding or updating the list of available vocabularies for "Select Resource" and "Select Property". Workaround: profile creator can manually enter any class or property URI and label into the necessary fields. [Issue 182](https://github.com/LD4P/sinopia_profile_editor/issues/182)
- The list of available lookups in "Add Value / URI" dropdown does not update automatically when a new authority is available to Sinopia. [Issue 162](https://github.com/LD4P/sinopia/issues/162)
- Not all Share-VDE datasets are available as lookups (Cornell, Stanford, UCSD currently available)
- While it's possible to add a default value and/or default URI in a property template with type = resource, Sinopia ignores those, as a single default value for a nested Resource Template does not make sense.