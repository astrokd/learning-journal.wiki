[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-06/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-06/DISCUSSION.md)

# Readings: HTTP and REST
[ietf.org HTTP](https://tools.ietf.org/html/rfc7231)

HTTP stands for Hyper Text Transfer Protocol.  

HTP/1.1 request format is Method, URL, HTTP Version, then Headers.

Headers are a key:value pair

### Typical HTTP Methods
**HTTP Method**|**Request Has Body**|**Response Has Body**|**Safe**|**Idempotent**|**Cacheable**|**Function**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
GET|No|Yes|Yes|Yes|Yes|Retrieve a resource
POST|Yes|Yes|No|No|Yes|Create a resource
PUT|Yes|Yes|No|Yes|No|Update a resource
DELETE|No|Yes|No|Yes|No|Delete a resource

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