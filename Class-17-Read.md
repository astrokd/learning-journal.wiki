# TCP Servers
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-17/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-17/DISCUSSION.md)

## Event Queues

EventEmitter's are a way of handling async events.  

## OSI Model

The OSI model is a conceptual model for describing how networks work.  the model still works to help describe network processes but not every network uses all seven layer, HTTP skips presentation and session and is on the transport layer.

| # | Layer | Protocol Data Unit | Function | Examples |
| --- | ---- | ----- | ----- | ----- |
| 7 | Application | Data | Height Level APIs | HTTP, IMAP, POP, SSH |
| 6 | Presentation | Data | Data translating, including encryption, character encoding, and compression | Strings encoded with null terminated strings vs Strings defined by an Integer Length |
| 5 | Session | Data | Manages a session though passing data back and fourth | NetBios and Remote Procedure Protocol (RPC) |
| 4 | **Transport** | Segment / Datagram | Reliable transmission of data between points on a network | TCP and UDP |
| 3 | Network | Packet | Managing the network through addressing, routing, and traffic control | IP and ICMP
| 2 | Data Link | Frame | Reliable transmission of frames between to physical layer nodes | Ethernet and IEEE 802.11 wireless LAN |
| 1 | Physical | bit | transmission and reception of raw data streams over a physical medium | USB, Bluetooth, Ethernet physical layer, SMB, Telephone network modem |

## Internet Protocol Suite

Used to describe network communication and data exchange, often referred to a **TCP/IP**.

| Layer | Function | Examples |
| ---- | ---- | ---- |
| Application | Provides high level data exchange for use in user application development |  HTTP, SMTP, FTP, DHCP |
| Transport | Provides process to process data exchange | TCP, UDP, µTP|
| Internet | Maintains computer addressing and identification and manages packet routing | IPv4, IPv6, ICMP |
| Link layer | Used to move packets between two different hosts | MAC, ARP, DSL, Ethernet |

**TCP** Transmission Control Protocol
Creates a two way communication between two hosts.

#### TCP Header

```
Byte 0: Source port
Byte 3: Destination port
Byte 4: Sequence number
Byte 8: Acknowledgement number
Byte 12: Data Offset, NS flag, and 3 undefined bits
Byte 13: CWR, ECE, URG, ACK, PSH, RST, SYN, and FYN flags
Byte 14: Window size
Byte 16: Checksum
Byte 18: Urgent pointer
Byte 20: Options
```

#### Connection Establishment
* SYN = sequence number
* ACK = acknowledgment number

1. Client sends SYN packet,
2. Server sends SYN-ACK,
3. Client responds with ACK

#### Connection Termination

* FIN = finish segment

1. Client sends FIN,
2. Server sends ACK,
3. Server sends FIN,
3. Client responds with ACK

Or the Client Server roles can be reversed

[Video: TCP Handshakes Explained](https://www.youtube.com/watch?v=xMtP5ZB3wSk)

[node-js-tcp-server-client-promisify](https://techbrij.com/node-js-tcp-server-client-promisify)
