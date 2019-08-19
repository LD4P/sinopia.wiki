## What's the problem?
If you create a Resource Template with two different fields with the same property URI, then you end up with two statements like <Work> <hasThing> <thing1> and <Work> <hasThing> <thing2>, one statement from each field. When you save that as RDF and then try later to open that RDF in a Sinopia Resource Template, Sinopia has no way of knowing which statement came from which field.

## Examples
*from the [Library of Congress BIBFRAME Editor](http://www.bibframe.org)*
#### Example 1
In the Monograph Work template, under Creator of Work / Person, there are two different fields both using the property `http://www.loc.gov/mads/rdf/v1#email`: personal email address and corporate email address.
![](https://github.com/LD4P/sinopia/blob/master/assets/img/address%20data%20entry.png)
After filling in the email address fields and previewing the resulting RDF,  both values are combined into one statement; there is no way to tell which is the Address of the Person and which is the Address of the Corporate Body.
![](https://github.com/LD4P/sinopia/blob/master/assets/img/address%20RDF.png)

#### Example 2
In the BluRay Instance template, the property `http://id.loc.gov/ontologies/bibframe/note` is used for both the 
`Notes about the instance` field and the `Optional subtitles` field. After adding a different note to each field:
![](https://github.com/LD4P/sinopia/blob/master/assets/img/BluRayNote.png)
when you save the RDF description and then re-open it to view it in the same template, both note values are shown in the same field.
![](https://github.com/LD4P/sinopia/blob/master/assets/img/blueray%20duplicate%20notes.png)