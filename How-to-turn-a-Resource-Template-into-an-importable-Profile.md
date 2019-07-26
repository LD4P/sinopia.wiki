Paste the following text at the top of your Resource Template JSON file. Note that the Profile ID, Title, Description, Author and Date will not be saved anywhere when you import your Profile into the Linked Data Editor, so they are not significant for that purpose.

```
{
  "Profile": {
    "resourceTemplates": [
```

And the following at the end of your Resource Template JSON file

```
],
    "id": "thisisatestanditdoesntmatter",
    "title": "profiletitle",
    "description": "description",
    "author": "someone",
    "schema": "https://ld4p.github.io/sinopia/schemas/0.0.9/profile.json",
    "date": "2019-07-19"
  }
}
```