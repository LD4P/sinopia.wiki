The following attempts to explain how a template works from the perspective of: What RDF do you, as the template creator, eventually want to be the result of someone using your template in cataloging?

A template gives Sinopia instructions for creating a form. (This form, in turn, holds instructions for a cataloger or metadata creator: it tells which fields to fill out, which are required, which sources to use for URIs, suggested default values, and help text about fields.)

Every field on the form, when filled in, will create an RDF statement, where the subject of the statement is the URI that Sinopia will assign when you save the data entered in the form.

For example, if your template says something like:

```This template is for an instance of class <Thing>.
The data entered in Field 1 will be the object of property <hasName>.
The data entered in Field 2 will be the object of property <hasAddress>.
The data entered in Field 3 will be the object of property <hasPhone>.
```

Then the form might look like this:
Thing
Name___
Address___
Phone___

And when filled in like this:
Screenshot of it saved.
and saved, will result in these statements, where <newURI> is the URI assigned by Sinopia to this instance (little i) of Class <Thing>:
<newURI> <hasName> ”Marta” .
<newURI> <has Address> ”Main Street” .
<newURI> <hasPhone>  ”555-1212” .

