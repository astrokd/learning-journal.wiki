[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-06/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-06/DISCUSSION.md)

# Readings: HTTP and REST
[ietf.org HTTP](https://tools.ietf.org/html/rfc7231)

> Each Hypertext Transfer Protocol (HTTP) message is either a request
   or a response.  A server listens on a connection for a request,
   parses each message received, interprets the message semantics in
   relation to the identified request target, and responds to that
   request with one or more response messages.  A client constructs
   request messages to communicate specific intentions, examines
   received responses to see if the intentions were carried out, and
   determines how to interpret the results. 

### HTTP Requests
HTTP/1.1 request format fist line contains **Method, URL, HTTP Version**, then Headers.

Headers are a key:value pair and each are on their own line.

### Typical HTTP Methods
**HTTP Method**|**Request Has Body**|**Response Has Body**|**Safe**|**Idempotent**|**Cacheable**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
GET|No|Yes|Yes|Yes|Yes
POST|Yes|Yes|No|No|Yes
PUT|Yes|Yes|No|Yes|No
DELETE|No|Yes|No|Yes|No

*Example HTTP Request*
```http
POST /api/note HTTP/1.1
Host: api.example.com
Origin: www.example.com
Authorization: Bearer bHVsIHRoaXMgaXMgYSBmYWtlIHNlY3JldCB0b2tlbg==
Accept: application/json
Content-Type: application/json; charset=UTF-8
Content-Length: 58

{"title":"kata","content":"get 100 points on hacker rank"}
```

### HTTP Response
HTTP Responses are like Request, first line has **HTTP Version, Status Code, and Status Message**.  

*Example HTTP Response*
```http
HTTP/1.1 200 OK
Date: Tue, 22 Aug 2017 06:34:16 GMT
Content-Type: application/json; charset=UTF-8
Content-Encoding: UTF-8
Content-Length: 82
Last-Modified: Mon, 21 Aug 2017 12:10:38 GMT
Server: Apache/1.3.3.7 (Unix) (Red-Hat/Linux)
ETag: "3f80f-1b6-3e1cb03b"
Connection: close

{"id":"1234123412341324","title":"kata","content":"get 100 points on hacker rank"}
```

### REST
REST stands for REpresentational State transfer, 

REST lets you perform CRUD operations over HTTP. By addressing a RESTful Endpoint with a proper method.

**REST Method**|**CRUD Operation**
:-----:|:-----:
GET|READ
POST|CREATE
PUT|UPDATE
PATCH|UPDATE
DESTROY|DELETE

RESTful endpoints return data in the JSON format.

> The standard for documenting REST APIs is with a "live" documentation system: Open API (formerly "Swagger")

**Additional Resources**
- Videos
  - [http and rest](https://www.youtube.com/watch?v=Q-BpqyOT3a8)
- Bookmark / Skim
  - [http basics](https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)
  - [what is ReST](https://restfulapi.net/)
  - [swagger documentation](https://swagger.io/docs/)
  - [swagger editor](https://editor.swagger.io/)
  - [http reference](https://code-maze.com/the-http-reference/) - status codes
  - [rest reference](https://www.restapitutorial.com/lessons/httpmethods.html) - verbs