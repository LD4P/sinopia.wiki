# Features
*scroll to [known issues](https://github.com/LD4P/sinopia/wiki/Sinopia-version-0.2.0-release-notes#known-issues-that-will-be-fixed-in-future-release)*
- Load profile into Editor to see the form
- Enter data into literal field
- Search for and select values in authoritative sources as specified in Profile
- Add multiple values to literal and lookup fields where allowed (n/a for type = resource)
- UX improvements for repeatable literal and lookup fields
- UX prevents user from adding multiple values where not allowed, in literal and lookup fields
- For properties where object is another "form", see a button to open that "form" NOTE: this will generate a blank button until future release when Profiles are stored in Sinopia server
- For property type Resource, get visual confirmation that you indeed entered something in the modal form (NOTE: this doesn't work properly yet for type=Resource and repeatable=true)
- See help text as hyperlink or tooltip per Profile
- Use tab key to advance through fields (in addition to mousing)
- Enter diacritics and non-Roman script (tested using Mac language keyboards)
- Optionally indicate language of entered literal in Linked Data Editor

*Familiar with the LC Profile Editor? Here are the changes made for the Sinopia Profile Editor:*
![](https://github.com/LD4P/sinopia/blob/master/assets/img/ProfileEditorChanges.png)

# Known issues
*(some may be fixed in future releases)*
## Profile Editor
- Clicking the back button in your browser erases your entries. https://github.com/LD4P/sinopia_profile_editor/issues/158
- We are not adding or updating the list of available vocabularies for "Select Resource" and "Select Property". Workaround: profile creator can manually enter any class or property URI and label into the necessary fields. https://github.com/LD4P/sinopia_profile_editor/issues/182
- The list of available lookups in "Add Value / URI" dropdown does not update automatically when a new authority is available in QA. To have new authorities from QA added to the dropdown menu, open an issue. https://github.com/LD4P/sinopia/issues/162
## Linked Data Editor
- Value entered in literal field is mistakenly duplicated across all literal fields. https://github.com/LD4P/sinopia_editor/issues/391
- Viewing default values and being able to change them in the Linked Data Editor is buggy. https://github.com/LD4P/sinopia_editor/issues/390
- You can specify more than one QA source for a lookup field in the Profile Editor, but in the Linked Data Editor, only one source is searched. https://github.com/LD4P/sinopia_editor/issues/348
- Property type=Resource, repeatable=true, not yet supported in Linked Data Editor (cannot open the form multiple times, adding data each time, and seeing visual confirmation of each repetition)
- Property type=Resource, repeatable=false does not give visual indication that Resource is not repeatable
- Linked Data Editor does not warn user if required fields are empty
- Preview RDF button exists but is not fully operational