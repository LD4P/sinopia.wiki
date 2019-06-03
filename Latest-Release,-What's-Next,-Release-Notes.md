# Release 0.3.0 (30-May-2019)
__Achieves milestone 3: User Login and “Profile Opening Night”__

### User log in
- User can create new account
- User can retrieve forgotten password or reset password
- Only logged-in users are allowed to access the Linked Data Editor
- User is prompted to log in if trying to access the Linked Data Editor

### Adding and Updating Profiles
- Logged-in user can upload new profile to a list of "available resource templates" that others can then use to catalog
- Logged-in user can overwrite existing resource templates with new version of same
- User is asked to confirm overwrite when trying to upload resource templates that already exist

### Cataloging with Profiles
- User can choose a resource template from a list of available resource templates, open the "form", and try entering data.
- All types of "fields" and field options are working:
    - type = literal
    - type = lookup
    - type = resource
    - repeatable (true or false)
    - tooltips (hyperlink or text)
    - default values for literals and lookups
    - mandatory (true or false; if true, field marked with asterisk)

### Casalini/Share-VDE data
- Profile creator can specify a Share-VDE dataset as option for lookup in Profile Editor
- In Linked Data Editor, user can search for and select entities/values from Share-VDE data, as specified in profile

# What's Next?
Milestone 4 (https://github.com/LD4P/sinopia/issues/167)
