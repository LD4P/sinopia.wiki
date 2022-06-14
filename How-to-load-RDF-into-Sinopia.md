This page covers Sinopia's Load RDF feature, which can be used to load any resource--you can load a template itself this way, or the data that goes in a template.

* Given a set of RDF data (including a statement specifying what Resource Template to load the triples into), Sinopia loads your data, creating a new resource description. (To get a model of triples to load, choose a Resource Template, fill in some fields, click Preview. Paste these triples into the Load RDF tab.)
* Load RDF accepts JSON-LD, Turtle, TriG, N-Triples, N-Quads, and Notation3 (N3).
* If you don't specify a destination Resource Template in your data (by using the http://sinopia.io/vocabulary/hasResourceTemplate property), Sinopia prompts you to select a destination Resource Template from a list of available templates
* Any loaded data that does not match the chosen Resource Template is displayed in a "remainder" box
* Be sure to click Save after your data is loaded.