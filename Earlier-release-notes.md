# Release 0.3.10 (08-August-2019)
a quick point release to check the indexing pipeline

# Release 0.3.9 (02-August-2019)
## Cataloging
- Buttons properly aligned depending on context
- Language handling improvement for input literal
- Leaving a literal input with text now saves the value, without having to hit "Enter"

## Load RDF
- Can load known Trellis URI into Editor to bring up corresponding description

## Search
- Search feature in progress; results now have pagination

# Release 0.3.8 (30-July-2019)
_feature list includes 0.3.3 through 0.3.7 point release features_

## Importing and Selecting Resource Templates
- Author and Remark shown for each Resource Template in the list
- List is sortable by Template Name, ID, or Author
- List is sorted by default by Template Name, and newly added Templates are automatically sorted
- Column text wraps
- Resource Template JSON is downloadable (Note: You're downloading JSON for a Resource Template, not a Profile, so you can't load that same JSON back in to the Editor or the Profile Editor, both of which require Profiles. If you need to load a Resource Template you can try [https://github.com/LD4P/sinopia/wiki/How-to-turn-a-Resource-Template-into-an-importable-Profile](https://github.com/LD4P/sinopia/wiki/How-to-turn-a-Resource-Template-into-an-importable-Profile))
- When you load a revised version of an existing Resource Template, changes to Template Name, Author or Remark are reflected immediately in the list

## Cataloging
- Minted URI and confirmation message appear when you Save & Publish
- This minted URI is deferenceable (paste in a browser and see your created statements)
- Repeats of repeatable items are removable
- Lookup fields allow you to enter a URI or literal instead of selecting a value from the lookup
- Fields that expect a URI warn you if you enter a literal
- URIs entered into fields are clickable
- Editor validates whether mandatory fields are filled in within nested Resource Templates

## New Feature: Load RDF
- Given a set of triples (including a triple specifying what Resource Template to load the triples into), Sinopia loads your triples, creating a new resource description. (To get a model of triples to load, choose a Resource Template, fill in some fields, click Preview. Paste these triples into the Load RDF tab, supplying a URI inside the empty subject position <>. The subject URL is not significant. Enter the same subject URI in the Base URI field.)

## Profile Creation
- New option to specify Sinopia as a source for lookups (Note that the Sinopia search is in progress)

## Other
- Sinopia Editor version number now visible upper left of Editor window
- Issue templates for bug reports and feature requests and updated Help menu with direct links to those templates

# Release 0.3.3 (20-June-2019)
_feature list includes 0.3.1 and 0.3.2 point release features_

__Achieves first part of milestone 4: Creating, previewing and saving RDF__
- RDF is generated from resource template + cataloger description
- User can preview RDF while cataloging
- User can save resource descriptions
- User can choose which group to save resource descriptions to
- When saving, user is prompted to fill in required fields
- Sinopia mints a URI for the resource when user saves description
- Fixed bugs resulting in blank screen

# Release 0.3.0 (30-May-2019)
__Achieves milestone 3: User Login and “Profile Opening Night”__

## User log in
- User can create new account
- User can retrieve forgotten password or reset password
- Only logged-in users are allowed to access the Linked Data Editor
- User is prompted to log in if trying to access the Linked Data Editor

## Adding and Updating Profiles
- Logged-in user can upload new profile to a list of "available resource templates" that others can then use to catalog
- Logged-in user can overwrite existing resource templates with new version of same
- User is asked to confirm overwrite when trying to upload resource templates that already exist

## Cataloging with Profiles
- User can choose a resource template from a list of available resource templates, open the "form", and try entering data.
- All types of "fields" and field options are working:
    - type = literal
    - type = lookup
    - type = resource
    - repeatable (true or false)
    - tooltips (hyperlink or text)
    - default values for literals and lookups
    - mandatory (true or false; if true, field marked with asterisk)

## Casalini/Share-VDE data
- Profile creator can specify a Share-VDE dataset as option for lookup in Profile Editor
- In Linked Data Editor, user can search for and select entities/values from Share-VDE data, as specified in profile

# Release 0.2.1 (14-March 2019)
- Resource Template tab validates and loads Resource Templates into Editor Tab
- Cognito Authenication for Import Resource Template
- Editor UI updated to use blocks and outlines

# Release 0.2.0 (19-Feb-2019)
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