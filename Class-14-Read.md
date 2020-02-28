# Access Control (ACL)
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-14/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-14/DISCUSSION.md)

Access Control is a concept that access to resources are provide selectively by a group setting that a user is placed in.

Access Control can be provided a user token and when the user uses a resource they can provide the token to verify their access rights.

### App Flow and Access Control
There can be different roles that users are assigned to, ie **admin**, **editor**, **user**,...

Both the back end and the front end will handle these roles

#### Back End (API Layer)
- Manage the log in sysle with front end
- Maintain DB
- authenticate user
- Basic auth
- bearer auth

#### Front End (client layer)
- login
- store login tokens as cookies
- manage state of login
- control access to components on front end

Another variations of Access Control is role-based access control (**RBAC**).

