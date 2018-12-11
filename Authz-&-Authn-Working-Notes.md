Requirements:
- Need ability to track users (email, institution, activities)
- Need ability for administrators to add users to sets of permissions / groups of resources

Questions:
- OAuth2? Something else?
- Can assign IAm roles via Cognito, but nothing gets handed off; it is just an opaque token. Trellis doesn't seem to care about these tokens - it would need to resolve them to understand who the user is and what role is supported.
- Groups defined for user pools have defined precedence in AWS. When you make request for Auth token, doesn't support multi-role / multi-group simultaneously; front end needs to know ahead of time that a user has the ability to request multiple roles. 

Front end requirements:
- Registration page. Easy.
- Administrator approval page for new users. Uncertain.
- Authenticate then view available pages in front end. Uncertain.

Server requirements:

Concepts:

- New user registers & requests an account
- User authenticates, selects role, & can see pages
- User authenticates & performs CRUD against server
- Admin approves requested users role(s)
- Admin add a user to role(s)
- 