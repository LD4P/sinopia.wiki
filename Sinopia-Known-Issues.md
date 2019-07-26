*last updated 7/26/19; the Sinopia project board for Work Cycle 1 (through Milestone 4) is [here](https://github.com/orgs/LD4P/projects/3), see also [QA current issues](https://github.com/LD4P/qa_server/projects/1*)

## Linked Data Editor ##
- Browser refresh is required to see *new* Resource Templates that have been uploaded by another user (or in another session) after you started your session (NOTE: this is not an issue to be fixed; this is the expected behavior given the architecture of the application)
- When a *revised* Resource Template is uploaded, the revised version does not show up in other existing browser sessions, even after a browser refresh. WORKAROUND: **hard** refresh your browser (hold down shift key and click the refresh icon in your browser) to see the latest list of available templates. ([Issue 545](https://github.com/LD4P/sinopia_editor/issues/545))
- All Linked Data Editor actions require login. The desired behavior is to be forced to log in only when doing actions that require login (importing resource templates, saving data). ([Issue 495](https://github.com/LD4P/sinopia_editor/issues/495))
- Sign out button doesn't always sign you out. ([Issue 556](https://github.com/LD4P/sinopia_editor/issues/556))
- If you type a value in a literal field and don't hit Enter (and the field is not required), when you hit Save, it will appear that your value was saved, but it won't be. ([Issue 1072](https://github.com/LD4P/sinopia_editor/issues/1072))
## Profile Editor ##
*last updated 7/26/19*
- Using Firefox Extended Support Release browser, the menu to choose a vocabulary from "Select/Change Resource" and "Select/Change Property" buttons is blank ([Issue 229](https://github.com/LD4P/sinopia_profile_editor/issues/229))
- Clicking the back button in your browser erases your entries. ([Issue 158](https://github.com/LD4P/sinopia_profile_editor/issues/158))
- We are not adding or updating the list of available vocabularies for "Select Resource" and "Select Property". Workaround: profile creator can manually enter any class or property URI and label into the necessary fields. ([Issue 182](https://github.com/LD4P/sinopia_profile_editor/issues/182))
- The list of available lookups in "Add Value / URI" dropdown does not update automatically when a new authority is available to Sinopia. ([Issue 162](https://github.com/LD4P/sinopia/issues/162))
- Not all Share-VDE datasets are available as lookups (Cornell, Stanford, UCSD currently available)
- While it's possible to add a default value and/or default URI in a property template with type = resource, Sinopia ignores those, as a single default value for a nested Resource Template does not make sense.