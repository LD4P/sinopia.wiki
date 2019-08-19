See also [QA Troubleshooting](https://github.com/LD4P/qa_server/wiki/Authority-Lookup-Support-Plan-for-Sinopia#doing-your-own-qa-troubleshooting)

## Error messages when trying to open a Resource Template in the Linked Data Editor
| Message | To fix|
|---|---|
|There was a problem retrieving [template ID]: Repeated property templates with same property URI ([propertyURI) are not allowed.|Edit template to remove repeated instances of property URI. **[Why Sinopia doesn't allow repeated propertyURIs in a single Resource Template](https://github.com/LD4P/sinopia/wiki/Why-Sinopia-doesn't-allow-repeated-propertyURIs-in-a-single-Resource-Template)**|

## Error Messages when trying to import a Profile into the Linked Data Editor or Profile Editor
*The following apply Profiles that use Profile Schema version 0.0.9 (i.e., Profiles produced with the Sinopia Profile Editor)*

| Message | To fix|
|---|---|
|TypeError: profile is not an Object. (evaluating 'ID in profile') _in Linked Data Editor_<br/>or<br/>The profile you provided was not in an acceptable format: TypeError: undefined is not an object (evaluating 't.Profile.resourceTemplates') _in Profile Editor_|You may be trying to upload a Resource Template, as opposed to a Profile. To fix, see [How to turn your Resource Template into an importable Profile](https://github.com/LD4P/sinopia/wiki/How-to-turn-a-Resource-Template-into-an-importable-Profile).
|ERROR - CANNOT USE PROFILE/RESOURCE TEMPLATE: problem validating template: Error: [ { keyword: 'pattern', dataPath: '.Profile.resourceTemplates[0].id', schemaPath: '#/properties/id/pattern', params: { pattern: '^\\S+$' }, message: 'should match pattern "^\\S+$"', schema: '^\\S+$', parentSchema: { type: 'string', title: 'Resource Template Identifier', description: 'Identifier associated with a resource template. Eventually, a URI.', minLength: 3, pattern: '^\\S+$', example: [Object] }, data: 'my template' } ]|Remove spaces from the `Resource ID` field. The Linked Data Editor does not allow spaces because the Sinopia Server uses the Resource ID to create directories and does not allow spaces, even though it is possible to create and export such a template from the Profile Editor.|
|ERROR - CANNOT USE PROFILE/RESOURCE TEMPLATE: problem validating template: Error: [ { keyword: 'minLength', dataPath: '.Profile.id', schemaPath: '#/properties/Profile/properties/id/minLength', params: { limit: 3 }, message: 'should NOT be shorter than 3 characters', schema: 3, parentSchema: { type: 'string', title: 'Identifier', description: 'Unique identifier associated with the profile. Eventually, a Profile URI.', minLength: 3, example: [Object] }, data: 'as' } ]|Make sure your `Profile ID` is longer than 2 characters.|
|ERROR - CANNOT USE PROFILE/RESOURCE TEMPLATE: problem validating template: Error: [ { keyword: 'minLength', dataPath: '.Profile.author', schemaPath: '#/properties/Profile/properties/author/minLength', params: { limit: 2 }, message: 'should NOT be shorter than 2 characters', schema: 2, parentSchema: { type: 'string', title: 'Author', description: 'Contact information associated with the profile.', minLength: 2, example: [Object] }, data: 'm' } ]|Make sure your `Profile Author` is longer than 2 characters|
|ERROR - CANNOT USE PROFILE/RESOURCE TEMPLATE: problem validating template: Error: [ { keyword: 'minLength', dataPath: '.Profile.resourceTemplates[0].id', schemaPath: '#/properties/id/minLength', params: { limit: 3 }, message: 'should NOT be shorter than 3 characters', schema: 3, parentSchema: { type: 'string', title: 'Resource Template Identifier', description: 'Identifier associated with a resource template. Eventually, a URI.', minLength: 3, pattern: '^\\S+$', example: [Object] }, data: 'as' } ]|Make sure your `Resource ID` is longer than 2 characters|
|ERROR - CANNOT USE PROFILE/RESOURCE TEMPLATE: problem validating template: Error: [ { keyword: 'minLength', dataPath: '.Profile.resourceTemplates[0].resourceLabel', schemaPath: '#/properties/resourceLabel/minLength', params: { limit: 3 }, message: 'should NOT be shorter than 3 characters', schema: 3, parentSchema: { type: 'string', title: 'Resource Label', description: 'Preferred, human readable label associated with the resource template.', minLength: 3, example: [Object] }, data: 'as' } ]|Make sure your `Resource Label` is longer than 2 characters|
|ERROR - CANNOT USE PROFILE/RESOURCE TEMPLATE: problem validating template: Error: [ { keyword: 'minLength', dataPath: '.Profile.resourceTemplates[0].author', schemaPath: '#/properties/author/minLength', params: { limit: 2 }, message: 'should NOT be shorter than 2 characters', schema: 2, parentSchema: { type: 'string', title: 'Author', description: 'Contact information associated with the resource template.', minLength: 2, example: [Object] }, data: 'm' } ]|Make sure your `Resource Template Author` is longer than 2 characters|
|ERROR - CANNOT USE PROFILE/RESOURCE TEMPLATE: problem validating template: Error: [ { keyword: 'minLength', dataPath: '.Profile.resourceTemplates[0].propertyTemplates[0].propertyLabel', schemaPath: '#/properties/propertyLabel/minLength', params: { limit: 3 }, message: 'should NOT be shorter than 3 characters', schema: 3, parentSchema: { type: 'string', title: 'Property Label', description: 'Preferred, human readable label associated with the property.', minLength: 3, example: [Object] }, data: 'aa' } ]|Make sure your `Property Label` is longer than 2 characters|

*if your Profile does not declare a schema*

| Message | To fix|
|---|---|
|No schema url found in template. Using https://ld4p.github.io/sinopia/schemas/0.0.2/profile.json|This is not an error, just an informational message letting you know that your Profile did not specify a schema, so the Linked Data Editor is using Schema 0.0.2|


## Profile Editor Error Messages upon Export ##

| Message | To fix|
|---------|--------|
|Parts of the form are invalid!|Make sure your Profile has at least one Resource Template, and that Resource Templates have at least one Property Template. Make sure required fields, marked with an asterisk (*), are filled out. Make sure the values in `Resource URI` and `Property URI` fields follow the pattern http://stanford.edu or http://www.stanford.edu (or same with https)|