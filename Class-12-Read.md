# OAuth
- [https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-12/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-12/DISCUSSION.md)
- [Class 12 OAuth lecture notes](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-12/LECTURE_NOTES.md)



## OAUTH2.0

OAUTH is an open standard for access delegation allowing users to grant permissions to applications.

It works by requesting the user agree to allow application begin an access process through a remote service.  

Once complete a token is provided to authenticate access.

An example of this is logging on a site with another login from a second site (google, github, Facebook ) 

## How does OAuth work

1. User clicks an <a> tag that links to an Auth server of a OAuth provider, the link contains information in a query string that is needed by the OAuth server, typically it includes:
  - `response_type = code`
  - `client_id = <client id provided by OAuth provider>`
  - `redirect_uri=<your redirect uri, like a route on your express server>` 
  - `scope=<list of scopes>` 
  - `state=<anything you want>`

2. The one Then the OAuth server responses with a Access Token

3. 


