## Proposal Overview



## Relevant Requirements:

- Ability to track users (email, institution, activities): *this should probably be moved out of auth requirements*
- Administrators can: 
    - add users to roles (which are basically sets of permissions and CRUD access to groups of resources)
    - approve accounts for requested users
    - create new user accounts
    - see administrator dashboard
    - see & export user analytics
- Any authenticated user can:
    - See certain pages: *we need to clarify what these are*
    - Perform CRUD (i.e. hit save on Editor or Profile Editor & send request[s] to Server)
- Public / anonymous can:
    - Access & submit data for an account request (i.e. new user registration request)
    - See landing page + other public pages without submit: *we need to clarify what these are*

## Questions:
- OAuth2? Something else?
- Can assign IAm roles via Cognito, but nothing gets handed off; it is just an opaque token. Trellis doesn't seem to care about these tokens - it would need to resolve them to understand who the user is and what role is supported.
- Groups defined for user pools have defined precedence in AWS. When you make request for Auth token, doesn't support multi-role / multi-group simultaneously; front end needs to know ahead of time that a user has the ability to request multiple roles. 