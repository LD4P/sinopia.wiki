To set up a template, you fill in [template metdata](https://github.com/LD4P/sinopia/wiki/Template-Metadata) and configure Property Templates. You'll need one Property Template for every field you want in the form that will be created from this template.

After you open a blank template by clicking the **New template** button the Resource Templates tab, your blank template has one Property Template. A template must have at least one Property Template configured. In other words, a cataloging form in Sinopia will have at least one field.

![](https://github.com/LD4P/sinopia/blob/master/assets/img/PropertyTemplateBlank.png)

To add additional Property Templates to your Template (which you're going to have to do if you want your form to have more than one field!), click **+Add another**.

Below are instructions for configuring each Property Template. 

# Property
* Enter the property URI. The property URI you enter here will end up as the property of the RDF statement created by this field when the template is used for cataloging. So if you enter `http://id.loc.gov/ontologies/bibframe/copyrightDate` here, and the cataloger fills in this field with `2000`, the resulting RDF statement will be `<> http://id.loc.gov/ontologies/bibframe/copyrightDate "2000" .` where <> is the URI Sinopia will mint for the "thing" that is cataloged.
* Sinopia does enforce that the value you enter here is a URI, but Sinopia doesn't enforce that it has to be a valid property for the Class you entered in the template metadata. You can use any property from any ontology. (In fact, Sinopia does not check that it's actually a property at all, just that it's a URI.)
* Property URI is required.
* Important limitation! You cannot have create more than one field in a template with the same property URI. A cataloger can **repeat** a field you set up--this is explained below, but you can only set up one field with a particular property. (See [this page](https://github.com/LD4P/sinopia/wiki/Why-Sinopia-doesn't-allow-repeated-propertyURIs-in-a-single-Resource-Template) if you want to know more.) Sinopia does not enforce this limitation when you save your template, but the cataloger will get this error message when trying to use a template with more than one field with the same property URI:

![](https://github.com/LD4P/sinopia/blob/master/assets/img/propertyURIerror.png)

# Label
* Enter the field name that will appear when this template is used for cataloging.
* Label is required.

# Remark
* Enter help text for this field.
* Remark is not required.
* Fields that have a remark will be displayed with an "i" icon next to the fieldname. The cataloger can click the "i" icon to see the Remark text. For example, the Name field here was configured with Remark = Enter name as last name, first name.

![](https://github.com/LD4P/sinopia/blob/master/assets/img/Remark.png)

# Remark URL
* If you want to provide a link to a webpage that will give guidance about filling in this field, use Remark URI **instead of** Remark.
* Remark URI is not required.
* Fields that have a Remark URI will be displayed with an "external link" icon next to the fieldname. The cataloger can click the "external link" icon to visit the Remark URI in their browser.

![](https://github.com/LD4P/sinopia/blob/master/assets/img/RemarkURI.png)

# Property attributes
Every property has three attributes:
* required / optional
* repeatable / not repeatable
* ordered / not ordered

The default for a field is:
* optional
* not repeatable
* not ordered

So if you leave Property attributes alone, the resulting field will be optional (the cataloger will not be required to fill in the field before saving), not repeatable (the cataloger will be able to add only one value to this field), and not ordered (if the field is repeatable, the order of the values is not retained and is not significant).

Looking at each attribute in detail:
## Required / optional
* If you want Sinopia to enforce that a field be filled in during cataloging, select the "required" attribute from the dropdown.
* The field will be displayed with an asterisk, and Sinopia will check that the field is filled in when the cataloger tries to save. In this example, the Name field is required, and if the cataloger tries to Save without filling it in, Sinopia gives an error message.

![](https://github.com/LD4P/sinopia/blob/master/assets/img/Required.png)

## Repeatable / not repeatable
* If you want a cataloger to be able to enter more than one value in a field, select the "repeatable" attribute from the dropdown.

## Ordered / not ordered
* For repeatable fields, if you want Sinopia to retain the order of the repeated values, select the "ordered" attribute from the dropdown.
* When the repeated values are saved, Sinopia will use the RDF "first" and "rest" syntax to order the entered values.
* Although this attribute is nonsensical for a non-repeatable field, it is possible to configure a field as both "non-repeatable" and "ordered" without getting an error.
* Note that there is currently not an easy way for te cataloger to **re**-order entered values.

# Property type
* Sinopia supports several field types, and here's where you specify what type of field you want. In other words, what kind of object is expected by this property. The types are literal, nested resource, URI, and lookup.
* Property type is required.

Looking at each property type in detail:
## Literal
* Select "literal" if you expect the cataloger to enter a literal value.

## Nested resource
* Select "nested resource" if the object of your field will be "context node". In other words, the object is a node that is itself the subject of some statements. For example, a Work has a Contributor, and the Contributor has a Role. If the Work has more than one Contributor, a flat list of fields can’t express which Role goes with which Contributor. This type of situation is handled by creating a Contribution template containing a Contributor and the Contributor's Role, and then embedding one template in another so that you end up with a set of fields that stays together and works as a unit.
* You'll select which template to nest farther down in the template configuration.
* Note that you can nest a template that has another template nested within it. So you could nest template B in template A, while template B itself nests template C.

## URI or Lookup
* Select "uri or Lookup" for either of two situations: (1) the object of your field should be a URI entered by the cataloger; or (2) the field should be displayed as a lookup for the cataloger to select a URI and label from an external source of URIs (via the Questioning Authority service) or from a search of resources already cataloged in Sinopia.

The rest of the template configuration involves specifying attributes for the type of property you selected. Note that Sinopia doesn't enforce that you specify the appropriate attributes for your property type. You could fill in URI attributes on a literal property, but you will end up with unexpected results.

## Literal attributes
* The only attribute that is relevant for property type "literal" is "Defaults". To give your field a default value, enter it here. When used for cataloging, this field will already be filled in with the default value, which the cataloger can then leave as is or change.

## URI attributes
* If you chose property type "uri or lookup" and you are expecting a URI in this field, then the only attribute that is relevant is "Defaults". To give your field a default value, enter it here. When used for cataloging, this field will already be filled in with the default value, which the cataloger can then leave as is or change.

## Lookup attributes
* If you chose property type "uri or lookup" and you want this field to be displayed as a lookup to an external source of URIs, or a lookup to Sinopia resources, you need to specify what the lookup source is. You do this in "Authorities".
* Sinopia uses the Questioning Authority lookup service. To read more, and see a list of supported authorities, see [this page](https://github.com/LD4P/qa_server/wiki/Authority-Lookup-Support-Plan-for-Sinopia).
* From the dropdown, select the authority you want to use.
* A field can be a lookup to multiple authorities. To select an additional authority, click the dropdown again and select another authority.
* You can also specify a default URI and label for a lookup field. This results in a field with a value already entered, but which also lets the cataloger do a lookup, like this:
![](https://github.com/LD4P/sinopia/blob/master/assets/img/lookupdefault.png)

## Nested resource attributes
* If you chose property type "nested resource", here's where you choose the other template to nest.
* You can nest more than one template here. Example: A Person can have a Home Address and a Work Address. One way to model this is to have a template for class:Person that nests another template for class:Address, and make the Address template repeatable. But if you want each address to be typed with a specific subclass of Address, instead you might make one template for class:WorkAddress and one for class:HomeAddress and then nest them both in the Person template. As always, there's more than one way to do things, and some things you might want to do aren't (yet) possible in Sinopia. (In that case, please open an issue!)
* Caution: In a single nested resource field, you cannot nest two templates with the same class. If you do, you'll get an error like this:
![](https://github.com/LD4P/sinopia/blob/master/assets/img/errornestedtemplates.png)
* In "Resource template ids", search for and select the template you want to nest. This means the template you want to nest has to exist before you can nest it.
* Note: While it's possible to add a default value and/or default URI in a property template with type nested resource, Sinopia ignores those, as a single default value for a nested template does not make sense.
* Another note: While it's possible to select the "required" attribute for a nested resource, it is unclear what this would mean in practice (what is actually required?) and Sinopia ignores this (an asterisk appears seeming to indicate the nested resource is required, but Sinopia does not do any kind of checking).

Short story: there's lots of flexibilty in how you configure things, but Sinopia does not check that you've selected the right attributes for your field type. So if you get unexpected results, check your template again. (There are several open issues in the [Sinopia backlog](https://github.com/orgs/LD4P/projects/5) relating to showing only the relevant property attributes.)

Next: [Copying a template to use as a starting point](https://github.com/LD4P/sinopia/wiki/Copying-a-template-to-use-as-a-starting-point)