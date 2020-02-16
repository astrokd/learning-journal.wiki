[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-06/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-06/DISCUSSION.md)

# Readings: HTTP and REST
[ietf.org HTTP](https://tools.ietf.org/html/rfc7231)

HTTP stands for Hyper Text Transfer Protocol.  

HTTP/1.1 request format fist line contains Method, URL, HTTP Version, then Headers.

Headers are a key:value pair and each are on their own line.

### Typical HTTP Methods
**HTTP Method**|**Request Has Body**|**Response Has Body**|**Safe**|**Idempotent**|**Cacheable**|**Function**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
GET|No|Yes|Yes|Yes|Yes|Retrieve a resource
POST|Yes|Yes|No|No|Yes|Create a resource
PUT|Yes|Yes|No|Yes|No|Update a resource
DELETE|No|Yes|No|Yes|No|Delete a resource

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


**Additional Resources**
- Videos
  - [http and rest](https://www.youtube.com/watch?v=Q-BpqyOT3a8)
- Bookmark / Skim
  - http basics
  - what is ReST
  - swagger documentation
  - swagger editor
  - http reference
  - rest reference