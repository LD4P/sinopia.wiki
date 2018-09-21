Sinopia BIBFRAME Editor Model-View-Controller Refactoring

## Summary
This working document outlines a refactoring narrative of the Library of Congress
BIBFRAME editor([BFE][BFE]) to meet the requirements of the Linked Data
for Production (LD4P) Sinopia Project. Following Stanford University Library
operational and technological expertise, the refactoring of the BFE environment
uses equivalent Javascript tools and processes to the [Ruby][RUBY] programming
environment and more importantly the Model-View-Controller (MVC) software
design pattern that is used with great success in the [Ruby-on-Rails][RAILS]
ecosystem. This MVP refactoring enables other successfully operations practices
like unit and behavioral tests, continuous integration, and for enabling coherent 
cloud management through [Terraform][TERRA] development, staging, and deployments on 
Amazon Web Services and other cloud providers. 

> Our intention and operational practice should provide increasing confidence for the
> functional and user interface expectations of the expert catalogers and metadata 
> professionals using the Sinopia Linked Data Editing environment. 

Another important source for Sinopia requirements external to the project, are
suggestions found in the [Node.js Best Practices][NBP] github repository.

## Sinopia Workflow
[[/images/workflow-linked-data.png|Linked Data Workflow]]
[[/images/UserinputanddataflowInstance.png|Create Instance Workflow]]
[[/images/UserinputanddataflowClone.png|Clone and Derive Workflow]]
[[/images/UserinputanddataflowEdit.png|Edit Workflow]]


## MVC Patterns and Supporting Technology

## Models 
In the MVC pattern, **Models** are used to define the data structures and the
operations like updating or deleting the data. In [Rails][RAILS], models are
defined in software classes in [ActiveRecord][AR] an Object-Relational Model
(ORM) while in Sinopia, various RDF vocabularies like [BIBFRAME][BF] provide the
data models with a backend graph storage of the data. For the first release of
Sinopia, a middleware API that could use SPARQL for create-update-read-delete 
operations on a both imported and native RDF Work, Instance, Item and local authorities
in a triplestore, likely Amazon's [Neptune](https://aws.amazon.com/neptune/).

Generally, changes in the **Models** are updated in the user interface represented
as **Views**. Validation of user interface entered data could be handled through the 
[React][REACT] framework for components built using React or more custom Object schema
description language for Javascript called [Joi][JOI].

Models in the Sinopia Editor may interface with one more storage technologies. The exact
structure of the Models to support each storage technology still unsettled but a possible
source code could be `src/models/local`, `src/models/db`, and `src/models/quadstore`. 

### Model Storage 

#### Local 
The local storage shared Model code will be based on current the [BFE][BFE] `src/bfstore.js` to 
`src/models/local/storage.js` Javascript module. [Jest][JEST] testing may result further 
decomposition of the `storage.js` into smaller Javascript Modules.   
 
#### Relational Database
Sinopia Editor requires a relational database for the User and Profile models. For local development,
a `sqlite` database can be used but in production, will likely use [Postgres][POSTGS]. 

#### Quad-store
The quad-store, based on AWS Neptune, will provide the SPARQL-based for RDF data in the Sinopia
Editor.  

### Profile Models
The Profile models is required in the [Support & Use Profiles][SM01] Sinopia Milestone.


### User Model
The user model . 

#### Sinopia Requirements related to Model

- [ ] [#6 What Levels of Authentication][S06]

#### Sinopia Requirements related to Models


- [ ] [#61 Import Metadata into Editor][S61]
- [ ] [#62 Validate entered info at time of entry at field-level; if invalid, get message about why it's invalid][S62]
- [ ] [#66 Use your proposed entity right away as a provisional entity][S66]
- [ ] [#68 Allow SameAs][S68]
- [ ] [#69 Has a plug-in framework or modular design][S69]
- [ ] [#72 Do not litter in triplestore][S72] What actionable 
   metrics must Sinopia Editor Models do to fulfill this requirement?
- [ ] [#74 Works with "non-Latin" characters][S74]
- [ ] [#75 Actually store the RDF created][S75]
- [ ] [#78 Data store must scale][S78] actionable
    metric mentioned in the ticket is "10 Million collections and 1 billion triples".
- [ ] [#79 Support CR*D for resources][S79]
- [ ] [#80 How to support Update][S80]
- [ ] [#82 Replication plan for data][S82]
- [ ] [#90 Find entities described in the sandbox and refer to those entities][S90]
 - [ ] [#58 Work Lookups for Linking / Referencing][S58]
 - [ ] [#59 Offer multiple ways to look up a Work and Instance and Item (author, title, ISBN…)][S59]
- [ ] [#98 Discogs Use Case][S98]


## Views
**Views** in the MVC pattern, are the user interface elements that define the
application's display to the end user. When the application's data changes in
the **Model**, the user interface changes to reflect those changes. In
[Rails][RAILS], [ActiveRecord][AR] data is presented to the end user through the
use of templates constructed in embedded [Ruby][RUBY] (erb). For the SINOPIA
refactoring of [BFE][BFE], HTML currently embedded in the source code will be
extracted into templates with new **Views** built in the [React][REACT] user
interface library. User actions presented through the **Views** that manipulate
the data represented in the **Models** flow through the conditional logic
defined in the **Controllers**.

### Entity Views

Sinopia Requirements not in a Milestone:

- [ ] [#40 Edit existing form(s)][S40]
- [ ] [#41 Ability to CRUD Forms][S41]
- [ ] [#42 Forms exist today (or can be quickly created) that are ready for use][S42]
- [ ] [#43 Save metadata as draft][S43]
- [ ] [#44 Collapsable editor sections][S44]
- [ ] [#45 Ability to Import Metadata into Editor from already cataloged resources & use as base for new resource][S45]
- [ ] [#46 Support entering of diacritics][S46]
- [ ] [#47 Keyboard-based navigation (in addition to mouse)][S47]
- [ ] [#48 Support non-Roman scripts][S48]
- [ ] [#50 view more than one set of statements at a time in separate windows][S50]

### Users and Profile Management in React

[React][REACT], an open-source javascript-based user interface library sponsored
by Facebook, offers a level of state management for complex user interface interactions
that position Sinopia's Linked Data Editor for future development and support for mobile 
and native applications including integration with other library systems in subsequent 
Sinopia development cycles. Siniopia has specific requirements like [#30 user management of 
profiles](https://github.com/LD4P/sinopia/issues/30) that [BFE][BFE] does not support 
that must be new software development.

### Sinopia Requirements Related to User Views

- [ ] [#46 Support entering of diacritics][S46]
- [ ] [#49 Flexible editor workflow][S49]
- [ ] [#73 Notify user data has changed during their editor session][S73] 

#### Profiles as a View Template
To generate the HTML form elements and supporting client-side Javascript, the
current [BFE][BFE] Editor uses a JSON-based a domain-specific language (DSL) 
[Profiles](https://www.loc.gov/bibframe/docs/bibframe-profiles.html) that are 
generated from a different [project](https://github.com/lcnetdev/profile-edit). The Sinopia Editor adds new Profile management React views and controller logic. The core use of the
BIBFRAME Profiles will continue with the current BFE design of generating HTML 
views for BIBFRAME RDF for this work cycle. 

Conceptually BIBFRAME Profiles could be refactored as React Components. The Sinopia community 
would then be able to leverage the [React][REACT] ecosystem for training, developer knowledge,
and deep user interface expertise. [React][REACT]-based Profiles would support a wide-range of
cataloger-driven user interfaces for personal and institutional workflows. 

#### Sinopia Milestones and Requirements Related to Profile Views

From [Support & Use Profiles][SM01] Sinopia Milestone, the following 
requirements on Profiles. 

- [ ] [#10 Ability to load profiles into editor][S10]
- [ ] [#9: Profiles support basic metadata][S09]
- [ ] [#8 Have repo or other space to store & share profiles][S09]
- [ ] [#7 Get sample BIBFRAME Profiles for dev usage ][S07]

Other
 
- [ ] [#46 Support entering of diacritics][S46]
- [ ] [#68 Allow SameAs][S68]
- [ ] [#69 Has a plug-in framework or modular design][S69]
- [ ] [#74 Works with "non-Latin" characters][S74]
- [ ] [#89 Create and share profiles (aka forms or templates) for cataloging][S89]

#### Sinopia Milestones and Requirements Related to a Home/Index View
The [Communication][SM06] Milestone for additional links on the Sinopia's
new home or landing page.

- [ ] [#18 Add links to PCC docs, LD4P docs on Sandbox homepage][S18]


#### Sinopia Requirements related to Views 

- [ ] [#59 Offer multiple ways to look up a Work and Instance and Item (author, title, ISBN…)][S59]
- [ ] [#62 Validate entered info at time of entry at field-level; if invalid, get message about why it's invalid][S62]
- [ ] [#68 Allow SameAs][S68]
- [ ] [#69 Has a plug-in framework or modular design][S69]
- [ ] [#74 Works with "non-Latin" characters][S74]
- [ ] [#79 Support CR*D for resources][S79]
- [ ] [#91 Filter metadata according to metadata creator or compliance with PCC guidelines][S91]

[[/images/SearchSinopia.png|Search]]
[[/images/Allresults.png|Results]]
[[/images/Allresultshover.png|Results with Hover]]
[[/images/Clone.png|Clone]]
[[/images/Cloneexpanded.png|Clone with expanded edit fields]]
[[/images/Profilepanel2.png|Profile Panel Expanded]]
[[/images/Previewhumanview.png|Preview]]
[[/images/Saveedit.png|Save Confirmation]]

## Controllers
As the final third in MVC pattern, **Controllers** connect the data in the **Models**
with the presentation in the user interface defined in the **Views**.  Controllers in
[Rails][RAILS] by convention, direct program flow through subclasses in ActiveController.
The current monolithic `src/bfe.js` contains code that will decompose to controllers
specifically related ib the current [BFE][BFE]. In addition, the routing logic and core 
controller logic will use functionality found in the Javascript [Express][EXPRS] minimalist
web and the [Loopback][LOOPBK] API frameworks.

### Entity Search/Lookup Controller
An important controller for BIBFRAME is the Entity Lookup Controller that ties together the
Entity Views, including the various basic and advanced search, as well as using the 
QA Lookup Helper.

### Entity Controllers
For the [Data Exposure][SM04] Sinopia Milestone, the Entity Search will need to meet these 
requirements:

- [ ] [#15 See sandbox metadata in a discovery environment][S15]
- [ ] [#14 Clarify Data Export Use Cases][S14]

The Sinopia Editor Controllers will use the API interface being defined at

*  [Search for Available Data][SED]#search-for-available-data--search-query--browse

Sinopia requirements not in a Milestone:

- [ ] [#40 Edit existing form(s)][S40]
- [ ] [#41 Ability to CRUD Forms][S41]
- [ ] [#42 Forms exist today (or can be quickly created) that are ready for use][S42]
- [ ] [#43 Save metadata as draft][S43]
- [ ] [#45 Ability to Import Metadata into Editor from already cataloged resources & use as base for new resource][S45]
- [ ] [#46 Support entering of diacritics][S46]


### Home Page Controller


### Profile Controller
One or more Javascript Profile Controllers are necessary to meet the Sinopia 
[Support & User Profiles][SM01] Milestone. 

#### Sinopia Milestones and Requirements Related to Profile Controller

From [Support & Use Profiles][SM01] Sinopia Milestone, the following 
requirements on Profiles. 

- [ ] [#10 Ability to load profiles into editor][S10]
- [ ] [#9: Profiles support basic metadata][S09]
- [ ] [#8 Have repo or other space to store & share profiles][S09]
- [ ] [#7 Get sample BIBFRAME Profiles for dev usage ][S07]

Other Requirements not currently in Milestones
- [ ] [#30 User provides List of Values for Profile Field][S30]

Strech requirements; ie good candidates for next Sinopia Workcycle.

- [ ] [#31 Filter external lookup][S31] 

### User Controller
Multiple Sinopia Requirements relate to User management.

#### Sinopia Requirements Related to User Controller

- [ ] [#6 What Levels of Authentication][S06]

#### Sinopia Requirements Related to Controllers

- [ ] [#58 Work Lookups for Linking / Referencing][S58]
- [ ] [#59 Offer multiple ways to look up a Work and Instance and Item (author, title, ISBN…)][S59]
- [ ] [#65 Entity Creation Support Locally if Look-up Fails][S65]
- [ ] [#66 Use your proposed entity right away as a provisional entity][S66]
- [ ] [#68 Allow SameAs][S68]
- [ ] [#69 Has a plug-in framework or modular design][S69]
- [ ] [#74 Works with "non-Latin" characters][S74]
- [ ] [#79 Support CR*D for resources][S79]
- [ ] [#80 How to support Update][S80]

## Middleware and Helpers
Using the equivalent of [Rails][RAILS] `/app/helpers` project structure pattern, the Sinopia 
Editor will need shared functional that should be accessible across the Models, Views, and 
Controllers code base.

### History Helper 
The History Helper Javascript modules would be necessary for [Sandbox Analytics][SM05] Sinopia
Milestone with these requirements.

- [ ] [#16 Editor usage analytics][S16]

### Questioning Authority Lookup Helper 
The Helpers for QA Javascript modules will implement Sinopia's [External Data Expectations][SED]
API along with accompanying [Jest][JEST] testing and will support the Following Search Lookup
Interactions:

#### [Search for available data][SED]#search-for-available-data--search-query--browse

This interaction has the following lookup requirements:  

- [ ] [Sinopia Lookup Client][SED]
- [ ] [Select to View][SED]
- [ ] [Select to Edit][SED]
- [ ] [Select to Clone][SED]

#### [Link to “External” URI via Type-ahead from Single Form Field to Single Field][SED]#link-to-external-uri-via-type-ahead-from-single-form-field-to-multiple-fields


The [External Entity Lookups][SM03] Milestone requires at least these requirements.

- [ ] [#13 Have link to creation page for external vocabs][S13]
- [ ] [#12 QA lookups in editor][S12]

Related requirements in the [Search & find metadata in sandbox][SM02] Milestone:

- [ ] [#11 Sandbox editor has existing metadata lookup][S11]

Other requirements not clustered in Milestones or Epics:

- [ ] [#58 Work Lookups for Linking / Referencing][S58]
- [ ] [#59 Offer multiple ways to look up a Work and Instance and Item (author, title, ISBN…)][S59]
- [ ] [#74 Works with "non-Latin" characters][S74]

### Library of Congress Local Lookup Helper

## [BFE][BFE] References in Commit [#d645c26][BFE_REF_COMMIT]

*  Library of Congress Lookup that will not be handled by QA. 
   https://github.com/LD4P/bfe/blob/master/src/bfe.js#L64-L125

### Sinopia Requirements related to Middleware and Helpers

- [ ] [#67 Bare bones provenance][S67]

## Environment Automation and Deployment
As [BFE][BFE] already supports the Javascript [Grunt][GRUNT] task management and can be 
used in a similar fashion as Stanford uses [Rake](https://github.com/ruby/rake) in their 
infrastructure. 

[Additional Requirements](https://github.com/sul-dlss/DevOpsDocs/blob/master/sample_checklist.md) 
specifically related to deployment of Sinopia to Stanford's production practices. 

### Package Management using NPM
[Grunt][GRUNT] tasks and [npm][NPM] can also function in a similar role as Ruby's Bundler library 
or using functions directly 

### Grunt Tasks
The default Grunt task can be run by just typing in `$ grunt` in a Mac/Linux terminal. The default
task runs the following processes on the code base to process for running on the client. 

#### Grunt Plugins in default task
1.  **concat**
    This plugin pulls Javascript from the `src/` directory and builds a production Javascript file for 
    client use at `builds/bfe.js` and pulls CSS Stylesheets into a single build at `builds/bfe.css`. 

    These directories are located in the 
    [Gruntfile.js](https://github.com/LD4P/bfe/blob/master/Gruntfile.js) file.

1.  **uglify**
    This plugin creates a minified Javascript file from the `builds/bfe.js` into a 
    `builds/bfe.min.js`. 

1.  **cssmin**
    Using the verbose CSS Stylesheet located in `builds/bfe.css` file, this step creates a minified 
    version located at `builds/bfe.min.css`. 

1.  **eslint** 
    Runs Javascript linter code analyizer on the existing Javascript source code and includes specific
    liners for the [node.js][NODE] and jest specific syntax.      


## Testing and Continuous Integration
At Stanford and the general Blacklight development community, uses [RSpec][RSPEC] behaviour-based
tests source code logic, structure, and program flow, including error states in all of their 
[Rails][RAILS] based projects. Unfortunately, [BFE][BFE] lacks any type of testing, Sinopia
will use a similar behavioral testing library for Javascript called [Jest][JEST], that is 
structured in a similar fashion to [RSpec][RSPEC] tests of Ruby and Rails code.     

Checking Javascript code for syntax errors, bugs, stylistic, and other problems, Sinopia
will use [EsLint][ESLINT], a linter utility similar to [Rubocop](https://github.com/rubocop-hq/rubocop)
analyzer which will run the Grunt `default` and `test` tasks. 

```javascript
$ grunt test
```

### Testing Profiles
To provide a baseline for testing profiles in Sinopia, we will pick from the following 
[Profiles](https://github.com/lcnetdev/verso/tree/master/data/profiles) that are part 
of the [Verso][VERSO] project.

- [ ] [#30 user provides list of values for profile field][s30]
- [ ] [#41 Ability to CRUD Forms][S41] 

### Travis CI 

## AWS Deployment Using Terraform

### Sinopia Requirements related to Terraform

- [ ] [#20 SLA for data itself?][S20]
- [ ] [#82 Replication plan for data][S82]
- [ ] [#83 Clarify $$ for supports sandbox infrastructure][S83]

## Javascript-based Tools
*   [Node.js][NODE] Runtime javascript environment that the
    editor runs.
*   [npm][NPM] - Node Package Manager for Javascript, similar
    to Ruby gems ecosystem, that allow developers and operations to install and  
    node.js and  
*   [Express][EXPRS] is a minimal web framework for routing support.
*   [ESlint][ELINT] a javascript code analyzer that flags syntax errors, bugs,
    stylistic, and other problematic code blocks.   
*   [Grunt][GRUNT] a Javascript task manager, used to run tests, generated client
    Javascript, HTML, and CSS.
*   [Jest][JEST] A Javascript Behavioral testing library, 
    [React testing support](https://git.io/react-testing-library).
*   [Joi][JOI] Object Schema Validation for Javascript Objects.
*   [Loopback][LOOPBK] a [node.js][NODE] API Framework, used in LOC's [Verso][VERSO], has 
    useful connectors for Models and Controllers.
*   [Mobx][MOBX]
*   [React][REACT]
*   [Redux][REDUX]
*   [Webpack][WEBPCK] 
*   [Yarn][YRN]

## Resources

1.  [BIBFRAME Framework Initiative][BF] at https://www.loc.gov/bibframe/
1.  [ECMAFeatures.org](http://es6-features.org/) for es6 features
1.  [JavaScript’s a mess – and that’s a good thing](http://2ality.com/2018/02/js-backward-compatibility.html)
1.  [MVC architecture](https://developer.mozilla.org/en-US/docs/Web/Apps/Fundamentals/Modern_web_app_architecture/MVC_architecture) article on Mozilla Developer Network.
1.  [Advanced Node.js Project Structure](https://blog.codeship.com/advanced-node-js-project-structure-tutorial/) by András Tóth
1.  [Best practices for Express app structure](https://www.terlici.com/2014/08/25/best-practices-express-structure.html) by Stefan.

[AR]: https://guides.rubyonrails.org/active_record_basics.html
[BF]: https://www.loc.gov/bibframe/
[BFE_REF_COMMIT]: https://github.com/LD4P/bfe/commit/d645c26dc7a22b94e8af7695839421c448b164b3
[BFE]: https://github.com/lcnetdev/bfe
[ELINT]: https://eslint.org/
[EXPRS]: https://expressjs.com/
[GRUNT]: https://gruntjs.com/
[JEST]: https://jestjs.io/
[JOI]: https://github.com/hapijs/joi
[LOOPBK]: https://loopback.io/
[MOBX]: https://mobx.js.org/ 
[NODE]: https://nodejs.org/en/
[NBP]: https://github.com/i0natan/nodebestpractices
[NPM]: https://www.npmjs.com/
[POSTGS]: https://www.postgresql.org/
[RACK]: https://github.com/ruby/rake
[RAILS]: https://rubyonrails.org/
[REACT]: https://reactjs.org/
[RSPEC]: http://rspec.info/
[RUBY]: https://www.ruby-lang.org/en/
[VERSO]: https://github.com/lcnetdev/verso
[TERRA]: https://www.terraform.io/
[WEBPCK]: https://webpack.js.org/
[YRN]: https://yarnpkg.com/en/

[NBP_1.1]: https://github.com/i0natan/nodebestpractices#-11-structure-your-solution-by-components
[NBP_1.2]: https://github.com/i0natan/nodebestpractices#-12-layer-your-components-keep-express-within-its-boundaries
[NBP_1.3]: https://github.com/i0natan/nodebestpractices#-13-wrap-common-utilities-as-npm-packages

[SED]: https://github.com/LD4P/sinopia/blob/master/external-data.md
[S01]: https://github.com/LD4P/sinopia/issues/01
[S02]: https://github.com/LD4P/sinopia/issues/2
[S03]: https://github.com/LD4P/sinopia/issues/3
[S04]: https://github.com/LD4P/sinopia/issues/4
[S05]: https://github.com/LD4P/sinopia/issues/5
[S06]: https://github.com/LD4P/sinopia/issues/6
[S07]: https://github.com/LD4P/sinopia/issues/7
[S08]: https://github.com/LD4P/sinopia/issues/8
[S09]: https://github.com/LD4P/sinopia/issues/9
[S10]: https://github.com/LD4P/sinopia/issues/10
[S11]: https://github.com/LD4P/sinopia/issues/11
[S12]: https://github.com/LD4P/sinopia/issues/12
[S13]: https://github.com/LD4P/sinopia/issues/13
[S14]: https://github.com/LD4P/sinopia/issues/14
[S15]: https://github.com/LD4P/sinopia/issues/15
[S16]: https://github.com/LD4P/sinopia/issues/16
[S17]: https://github.com/LD4P/sinopia/issues/17
[S18]: https://github.com/LD4P/sinopia/issues/18
[S19]: https://github.com/LD4P/sinopia/issues/19
[S20]: https://github.com/LD4P/sinopia/issues/20
[S21]: https://github.com/LD4P/sinopia/issues/21
[S22]: https://github.com/LD4P/sinopia/issues/22
[S23]: https://github.com/LD4P/sinopia/issues/23
[S24]: https://github.com/LD4P/sinopia/issues/24
[S25]: https://github.com/LD4P/sinopia/issues/25
[S26]: https://github.com/LD4P/sinopia/issues/26
[S27]: https://github.com/LD4P/sinopia/issues/27
[S28]: https://github.com/LD4P/sinopia/issues/28
[S29]: https://github.com/LD4P/sinopia/issues/29
[S30]: https://github.com/LD4P/sinopia/issues/30
[S31]: https://github.com/LD4P/sinopia/issues/31
[S32]: https://github.com/LD4P/sinopia/issues/32
[S33]: https://github.com/LD4P/sinopia/issues/33
[S34]: https://github.com/LD4P/sinopia/issues/34
[S35]: https://github.com/LD4P/sinopia/issues/35
[S36]: https://github.com/LD4P/sinopia/issues/36
[S37]: https://github.com/LD4P/sinopia/issues/37
[S38]: https://github.com/LD4P/sinopia/issues/38
[S39]: https://github.com/LD4P/sinopia/issues/39
[S40]: https://github.com/LD4P/sinopia/issues/40
[S41]: https://github.com/LD4P/sinopia/issues/41
[S42]: https://github.com/LD4P/sinopia/issues/42
[S43]: https://github.com/LD4P/sinopia/issues/43
[S44]: https://github.com/LD4P/sinopia/issues/44
[S45]: https://github.com/LD4P/sinopia/issues/45
[S46]: https://github.com/LD4P/sinopia/issues/46
[S47]: https://github.com/LD4P/sinopia/issues/47
[S48]: https://github.com/LD4P/sinopia/issues/48
[S49]: https://github.com/LD4P/sinopia/issues/49
[S50]: https://github.com/LD4P/sinopia/issues/50
[S51]: https://github.com/LD4P/sinopia/issues/51
[S52]: https://github.com/LD4P/sinopia/issues/52
[S53]: https://github.com/LD4P/sinopia/issues/53
[S54]: https://github.com/LD4P/sinopia/issues/54
[S55]: https://github.com/LD4P/sinopia/issues/55
[S56]: https://github.com/LD4P/sinopia/issues/56
[S57]: https://github.com/LD4P/sinopia/issues/57
[S58]: https://github.com/LD4P/sinopia/issues/58
[S59]: https://github.com/LD4P/sinopia/issues/59
[S60]: https://github.com/LD4P/sinopia/issues/60
[S61]: https://github.com/LD4P/sinopia/issues/61
[S62]: https://github.com/LD4P/sinopia/issues/62
[S63]: https://github.com/LD4P/sinopia/issues/63
[S64]: https://github.com/LD4P/sinopia/issues/64
[S65]: https://github.com/LD4P/sinopia/issues/65
[S66]: https://github.com/LD4P/sinopia/issues/66
[S67]: https://github.com/LD4P/sinopia/issues/67
[S68]: https://github.com/LD4P/sinopia/issues/68
[S69]: https://github.com/LD4P/sinopia/issues/69
[S70]: https://github.com/LD4P/sinopia/issues/70
[S71]: https://github.com/LD4P/sinopia/issues/71
[S72]: https://github.com/LD4P/sinopia/issues/72
[S73]: https://github.com/LD4P/sinopia/issues/73
[S74]: https://github.com/LD4P/sinopia/issues/74
[S75]: https://github.com/LD4P/sinopia/issues/75
[S76]: https://github.com/LD4P/sinopia/issues/76
[S77]: https://github.com/LD4P/sinopia/issues/77
[S78]: https://github.com/LD4P/sinopia/issues/78
[S79]: https://github.com/LD4P/sinopia/issues/79
[S80]: https://github.com/LD4P/sinopia/issues/80
[S81]: https://github.com/LD4P/sinopia/issues/81
[S82]: https://github.com/LD4P/sinopia/issues/82
[S83]: https://github.com/LD4P/sinopia/issues/83
[S84]: https://github.com/LD4P/sinopia/issues/84
[S85]: https://github.com/LD4P/sinopia/issues/85
[S86]: https://github.com/LD4P/sinopia/issues/86
[S87]: https://github.com/LD4P/sinopia/issues/87
[S88]: https://github.com/LD4P/sinopia/issues/88
[S89]: https://github.com/LD4P/sinopia/issues/89
[S90]: https://github.com/LD4P/sinopia/issues/90
[S91]: https://github.com/LD4P/sinopia/issues/91
[S92]: https://github.com/LD4P/sinopia/issues/92
[S93]: https://github.com/LD4P/sinopia/issues/93
[S94]: https://github.com/LD4P/sinopia/issues/94
[S95]: https://github.com/LD4P/sinopia/issues/95
[S96]: https://github.com/LD4P/sinopia/issues/96
[S97]: https://github.com/LD4P/sinopia/issues/97
[S98]: https://github.com/LD4P/sinopia/issues/98

[SM01]: https://github.com/LD4P/sinopia/milestone/1
[SM02]: https://github.com/LD4P/sinopia/milestone/2
[SM03]: https://github.com/LD4P/sinopia/milestone/3
[SM04]: https://github.com/LD4P/sinopia/milestone/4
[SM05]: https://github.com/LD4P/sinopia/milestone/5
[SM06]: https://github.com/LD4P/sinopia/milestone/6




