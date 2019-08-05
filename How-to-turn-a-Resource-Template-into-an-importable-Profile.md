From the Resource Templates tab in Sinopia, you can download any Resource Template. This is useful if you want to see exactly how a Resource Template was constructed, or you want to use the Template as a basis for creating your own template. But you'll soon find that you're limited in what you can do with this Resource Template, because the Sinopia Editor and the Sinopia Profile Editor only allow you to import or upload **Profiles** (not Resource Templates).

The solution? Use this [Sinopia Profile Wrapper tool](http://tat2.io/basex2/static/ld4p/wrapper.html) to wrap turn Resource Template file into an importable Profile.

***

Or, if you like to do things manually: in a text editor paste the following text at the top of your Resource Template JSON file. Note that the Profile ID, Title, Description, Author and Date will not be saved anywhere when you import your Profile into the Linked Data Editor, so they are not significant for that purpose.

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